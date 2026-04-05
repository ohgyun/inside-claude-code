# Analytics & Telemetry

`src/services/analytics/`

---

## 핵심 문제

이벤트 로깅은 쉽습니다. 문제는 **실수로 민감한 데이터를 로그에 남기는 것**입니다.

```typescript
// 이런 실수가 일어납니다
logEvent('file_edited', {
  file_path: '/Users/alice/secret-project/auth.ts',  // PII!
  content: 'const password = ...',                   // 코드 유출!
})

// 이렇게만 해야 합니다
logEvent('file_edited', {
  file_extension: 'ts',
  line_count: 42,
  has_error: false,
})
```

Claude Code는 이 실수를 **타입 시스템으로 컴파일 타임에 차단**합니다.

---

## PII 방지: 타입 기반 강제

```typescript
// src/services/analytics/index.ts

// 이 타입으로 선언된 필드에 파일 경로/코드를 넣으면 컴파일 에러 발생
// "never" 타입: 이 타입의 값은 존재할 수 없음
export type AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS = never
export type AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED = never

type LogEventMetadata = {
  [key: string]:
    | string
    | number
    | boolean
    | AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS
    | AnalyticsMetadata_I_VERIFIED_THIS_IS_PII_TAGGED
}
```

```typescript
// 컴파일 성공: 안전한 메타데이터
logEvent('tool_used', {
  tool_name: 'BashTool',
  duration_ms: 1234,
  success: true,
})

// 컴파일 에러: 파일 경로 직접 전달 불가
logEvent('file_read', {
  file_path: filePath,  // Type error! string은 불가
})

// 파일 경로를 써야 한다면: 명시적 캐스팅 + 코드 리뷰
logEvent('file_read', {
  file_path: filePath as unknown as AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS,
  // 이 캐스팅을 하려면 코드 리뷰어가 "정말 이게 안전한가?" 확인해야 함
})
```

타입 이름 자체(`I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`)가 코드 리뷰 체크리스트 역할을 합니다. 긴 이름이 고의적인 설계입니다.

---

## 이벤트 큐 패턴

분석 시스템이 초기화되기 전에도 이벤트를 잃지 않습니다.

```typescript
let sink: AnalyticsSink | null = null
const eventQueue: QueuedEvent[] = []

// 싱크가 준비되기 전: 큐에 쌓기
export function logEvent(eventName: string, metadata: LogEventMetadata): void {
  if (sink === null) {
    eventQueue.push({ eventName, metadata, timestamp: new Date() })
    return
  }
  sink.logEvent(eventName, metadata)
}

// 싱크 초기화 완료 시: 큐에 쌓인 이벤트 모두 전송
export function initializeAnalyticsSink(newSink: AnalyticsSink): void {
  sink = newSink
  for (const event of eventQueue) {
    sink.logEvent(event.eventName, event.metadata)
  }
  eventQueue.length = 0
}
```

---

## 배치 처리

모든 이벤트를 즉시 전송하면 네트워크 요청이 너무 많아집니다.

```typescript
type BatchConfig = {
  scheduledDelayMillis: number  // 기본: 5000ms
  maxExportBatchSize: number    // 기본: 100개
  maxQueueSize: number          // 기본: 2048개
}

class BatchedEventLogger {
  private queue: QueuedEvent[] = []

  logEvent(eventName: string, metadata: LogEventMetadata) {
    if (this.queue.length >= this.config.maxQueueSize) {
      this.queue.shift()  // 초과 시 오래된 것 버림
    }
    this.queue.push({ eventName, metadata, timestamp: new Date() })

    if (!this.timer) {
      this.timer = setTimeout(() => this.flush(), this.config.scheduledDelayMillis)
    }
  }

  private async flush() {
    const batch = this.queue.splice(0, this.config.maxExportBatchSize)
    try {
      await this.sendBatch(batch)
    } catch {
      // 전송 실패는 조용히 무시 (분석 실패가 앱에 영향 주면 안 됨)
    }
  }
}
```

---

## 샘플링

고빈도 이벤트를 모두 수집하면 비용이 폭발합니다.

```typescript
// GrowthBook(A/B 테스트 도구)에서 원격으로 샘플링 설정
function getEventSamplingConfig(): EventSamplingConfig {
  return getDynamicConfig('event_sampling_config', {
    'tool_used': { sample_rate: 1.0 },       // 도구 사용은 100%
    'text_streamed': { sample_rate: 0.01 },  // 스트리밍은 1%만
    'keystroke': { sample_rate: 0.001 },     // 키 입력은 0.1%만
  })
}

export function logEvent(eventName: string, metadata: LogEventMetadata): void {
  const config = getEventSamplingConfig()
  const sampleRate = config[eventName]?.sample_rate ?? 1.0
  if (Math.random() >= sampleRate) return  // 샘플링으로 제외

  sink?.logEvent(eventName, metadata)
}
```

---

## 기능 플래그 (GrowthBook)

이벤트 샘플링뿐 아니라 기능 자체를 원격으로 켜고 끌 수 있습니다.

```typescript
// 기능 플래그 확인
if (checkFeatureGate('enable_multi_agent', false)) {
  enableMultiAgent()
}

// 동적 설정값
const maxWorkers = getDynamicConfig('max_parallel_workers', 3)
```

`ultrathink` 기능도 이 방식으로 점진적으로 롤아웃됩니다. 빌드 타임 플래그로 코드를 포함/제거하고, GrowthBook으로 사용자 비율을 조정합니다.

---

## 핵심 교훈 요약

| 원칙 | 설명 |
|---|---|
| **타입으로 PII 차단** | `never` 타입 + 명시적 캐스팅으로 실수를 컴파일 타임에 잡음 |
| **큐 먼저, 전송 나중** | 싱크 준비 전 이벤트도 잃지 않음 |
| **배치 전송** | 5초마다 100개씩 전송, 네트워크 부하 최소화 |
| **샘플링** | 빈도 높은 이벤트는 1%만 수집해도 충분 |
| **실패해도 조용히** | 분석 실패가 앱 크래시로 이어지면 안 됨 |

**핵심**: 분석은 사용자를 돕기 위한 것입니다. 타입 시스템을 활용하면 "실수로" PII를 수집하는 것을 막을 수 있습니다. 타입 이름 자체(`AnalyticsMetadata_I_VERIFIED_THIS_IS_NOT_CODE_OR_FILEPATHS`)를 코드 리뷰 체크리스트로 활용하는 설계가 인상적입니다.
