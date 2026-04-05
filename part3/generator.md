# Generator와 yield

`request-flow.md`의 `query()` 함수는 AsyncGenerator로 구현되어 있습니다. Generator와 `yield` 문법이 익숙하지 않다면 이 챕터를 먼저 읽습니다.

---

## 일반 함수와의 차이

일반 함수는 값을 한 번만 반환합니다.

```typescript
function getNumbers() {
    return [1, 2, 3]; // 배열을 한꺼번에 반환
}
```

Generator 함수는 `yield`로 값을 하나씩 내보내면서 중간에 멈췄다가 다시 시작할 수 있습니다.

```typescript
function* getNumbers() {
    yield 1; // 여기서 멈추고 1을 내보냄
    yield 2; // 다음 호출 시 여기서 멈추고 2를 내보냄
    yield 3; // 다음 호출 시 여기서 멈추고 3을 내보냄
}
```

함수 이름 앞에 `*`를 붙이면 Generator 함수입니다.

호출하면 Generator 객체가 반환됩니다. `.next()`로 값을 하나씩 꺼냅니다.

```typescript
const gen = getNumbers();

gen.next(); // { value: 1, done: false }
gen.next(); // { value: 2, done: false }
gen.next(); // { value: 3, done: false }
gen.next(); // { value: undefined, done: true } ← 끝
```

`done: true`가 되면 Generator가 끝난 것입니다. 매번 `.next()`를 직접 호출하는 대신 `for...of`로 소비하면 같은 동작을 자동으로 처리합니다.

```typescript
for (const value of getNumbers()) {
    console.log(value); // 1, 2, 3 순서로
}
```

---

## yield를 만나면 함수가 멈춘다

`yield`를 만나면 함수 실행이 그 자리에서 중단되고, 소비하는 쪽으로 제어가 넘어갑니다. 소비하는 쪽이 "다음 값 줘"를 요청하면 그때 다시 실행됩니다.

```typescript
function* gen() {
    console.log('A');
    yield 1;
    console.log('B');
    yield 2;
    console.log('C');
}

for (const value of gen()) {
    console.log('받음:', value);
}
```

출력 순서:

```
A
받음: 1
B
받음: 2
C
```

`yield 1`을 만나면 `console.log('B')`는 실행되지 않습니다. 소비 측이 `받음: 1`을 처리하고 다음을 요청하면, 그때 `console.log('B')`부터 재개됩니다.

---

## yield는 동적이다

`yield`는 조건문이나 반복문 안에 넣을 수 있습니다. 몇 번 실행될지는 실행 전에는 알 수 없습니다.

```typescript
function* process(events: Event[]) {
    for (const event of events) {
        if (event.type === 'text') {
            yield event; // 텍스트면 내보냄
        }
        if (event.type === 'error') {
            // yield 없음 — 조용히 넘어감
        }
    }
}
```

소비 측은 몇 개가 나올지 몰라도 됩니다. `for...of`가 끝날 때까지 받으면 됩니다.

---

## async generator — 비동기 버전

`async function*`으로 선언하면 `await`와 `yield`를 함께 쓸 수 있습니다.

```typescript
async function* streamChunks() {
    for await (const chunk of apiStream) {
        await processChunk(chunk); // 비동기 처리
        yield chunk; // 처리 완료된 청크 내보냄
    }
}

for await (const chunk of streamChunks()) {
    display(chunk);
}
```

`for await`로 소비합니다. 청크가 올 때마다 즉시 처리하고, 전체가 완성될 때까지 기다리지 않습니다.

---

## async/await와의 차이

```typescript
// async/await — 완성된 결과 하나를 기다림
async function fetchAll() {
    return await api.call(); // 전체 응답 완성까지 대기
}
const result = await fetchAll(); // 다 끝난 뒤에야 받음

// async generator — 결과가 나올 때마다 하나씩 받음
async function* streamAll() {
    for await (const chunk of api.stream()) {
        yield chunk; // 올 때마다 내보냄
    }
}
for await (const chunk of streamAll()) {
    display(chunk); // 올 때마다 처리
}
```

공통점은 둘 다 비동기 작업을 기다린다는 것입니다. 차이는 응답이 하나냐, 여러 개냐입니다.

---

## yield\* — 다른 Generator에 위임

`yield*`는 다른 Generator의 값을 그대로 위임해서 내보냅니다.

```typescript
function* inner() {
    yield 'a';
    yield 'b';
}

function* outer() {
    yield 1;
    yield* inner(); // inner의 값을 대신 내보냄
    yield 2;
}

for (const v of outer()) {
    console.log(v);
}
// 1, a, b, 2
```

`yield inner()`로 쓰면 Generator 객체 자체를 반환합니다. `yield*`로 써야 안의 값들을 꺼내서 올려줍니다.

재귀 호출에서 유용합니다.

```typescript
async function* query() {
    // ...
    if (needsMoreWork) {
        yield* query(); // 재귀 — 하위 호출의 yield 값을 그대로 올려줌
    }
}
```

---

## 소비 방법

**`for await`** — 가장 일반적입니다. 값이 나올 때마다 처리합니다.

```typescript
for await (const value of gen()) {
    handle(value);
}
```

**`.next()` 직접 호출** — 값을 하나씩 수동으로 가져옵니다.

```typescript
const g = gen();
const first = await g.next(); // { value: ..., done: false }
const second = await g.next(); // { value: ..., done: false }
const end = await g.next(); // { value: undefined, done: true }
```

`done: true`이면 Generator가 끝난 것입니다. 특정 값만 꺼내거나 중간에 멈추고 싶을 때 씁니다.

**`Array.from()`** — 전부 배열로 모읍니다.

```typescript
const all = await Array.from(gen());
```

모든 값이 나올 때까지 기다렸다가 배열로 받습니다. 실시간 처리가 필요 없을 때만 씁니다.

---

## Claude Code에서 쓰이는 방식

`query()` 함수가 AsyncGenerator인 이유는 세 가지 동작을 하나의 인터페이스로 통일하기 위해서입니다.

- API 스트림에서 토큰이 오면 `yield`로 즉시 UI에 넘깁니다.
- 도구 실행이 필요하면 실행하고 그 결과도 `yield`로 넘깁니다.
- LLM 재호출이 필요하면 `yield*`로 재귀 위임합니다.

```typescript
// src/services/api/claude.ts (단순화)

async function* query() {
    for await (const event of stream) {
        if (event.type === 'content_block_delta' && event.delta.type === 'text_delta') {
            yield { type: 'text', text: event.delta.text };
            // → 소비 측에서 즉시 화면에 출력
        }

        if (event.type === 'content_block_start' && event.content_block.type === 'tool_use') {
            const result = await executeTool(event.content_block);
            yield { type: 'tool_result', result };
            // → 소비 측에서 도구 실행 결과 표시

            // 도구 결과를 히스토리에 추가하고 LLM 재호출
            messages.push(/* tool_result */);
            yield* query(); // 재귀 — 이후 yield 값을 그대로 올려줌
        }

        // thinking 블록은 yield 없음 — 소비 측에 전달하지 않거나 별도 처리
    }
}
```

소비 측(`submitMessage`)은 `for await` 하나로 이 모든 이벤트를 받습니다.

```typescript
// src/QueryEngine.ts (단순화)

async function submitMessage(userInput: string) {
    messages.push({ role: 'user', content: userInput });

    // query() Generator 호출
    for await (const event of query()) {
        if (event.type === 'text') {
            ui.appendText(event.text); // 토큰 즉시 출력
        }
        if (event.type === 'tool_result') {
            ui.showToolResult(event.result); // 도구 결과 표시
        }
    }
    // query()가 끝나면 여기 도달 — LLM이 더 이상 도구를 쓰지 않은 것
}
```

`submitMessage()`는 `query()` 안에서 도구를 몇 번 쓰는지, LLM을 몇 번 재호출하는지 알 필요가 없습니다. `for await`가 끝나면 작업이 완료된 것입니다.
