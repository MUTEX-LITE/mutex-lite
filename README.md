# mutex-lite

[![CI](https://github.com/MUTEX-LITE/mutex-lite/actions/workflows/build_and_test.yaml/badge.svg)](https://github.com/MUTEX-LITE/mutex-lite/actions)
[![npm](https://img.shields.io/github/package-json/v/MUTEX-LITE/mutex-lite?label=npm&color=brightgreen)](https://www.npmjs.com/package/mutex-lite)
[![license](https://img.shields.io/badge/license-MIT-green.svg)](LICENSE)

**Homepage:** [mutex-lite.github.io/mutex-lite](https://mutex-lite.github.io/mutex-lite/)

Lightweight **mutex** and **semaphore** primitives for asynchronous JavaScript and TypeScript.

JavaScript is single-threaded, but overlapping `async` work can still race: a second call can start while the first is still awaiting I/O, a worker message, or a timer. mutex-lite serializes those critical sections so shared state and sequential protocols stay consistent.

## Features

- Exclusive mutex locks and counting semaphores
- Promise and `async`/`await` APIs
- Priority-aware wait queues
- Timeouts and non-blocking try-acquire
- Typed TypeScript surface — no extra `@types` package
- Runs anywhere ES5, `Promise`, and `Array.isArray` are available

## Install

```bash
npm install mutex-lite
```

```bash
yarn add mutex-lite
```

Native ESM imports work on Node.js 12.16+ and 13.7+. Node 13.0–13.1 cannot import this package correctly; use 12.x, 13.7+, or Node 14+.

On very old browsers, polyfill `Promise` (for example with [core-js](https://github.com/zloirock/core-js)).

## Import

**CommonJS**

```javascript
const { Mutex, Semaphore, withTimeout, tryAcquire } = require('mutex-lite');
```

**ES modules**

```javascript
import { Mutex, Semaphore, withTimeout, tryAcquire } from 'mutex-lite';
```

**TypeScript**

```typescript
import {
    Mutex,
    MutexInterface,
    Semaphore,
    SemaphoreInterface,
    withTimeout,
    tryAcquire,
    E_CANCELED,
    E_TIMEOUT,
    E_ALREADY_LOCKED,
} from 'mutex-lite';
```

## Quick start

```typescript
import { Mutex } from 'mutex-lite';

const mutex = new Mutex();

async function updateSharedState() {
    await mutex.runExclusive(async () => {
        // Only one caller runs this block at a time.
    });
}
```

```typescript
import { Semaphore } from 'mutex-lite';

const pool = new Semaphore(4);

async function fetchPage(url: string) {
    return pool.runExclusive(async () => {
        return fetch(url).then((res) => res.text());
    });
}
```

## Mutex

A mutex allows only one holder at a time.

### Exclusive callback

```typescript
const result = await mutex.runExclusive(async () => {
    return doWork();
});
```

`runExclusive` waits for the lock, runs the callback, then releases automatically — including when the callback throws or the returned promise rejects.

### Manual acquire / release

```typescript
const release = await mutex.acquire();
try {
    await doWork();
} finally {
    release();
}
```

`acquire` resolves with an idempotent `release` function. **Always call it.** Leaving the lock held will stall every later waiter.

You can also call `mutex.release()` directly. Prefer the releaser from `acquire` so you do not unlock a critical section owned elsewhere.

### Status, wait, cancel

```typescript
mutex.isLocked();
await mutex.waitForUnlock();
mutex.cancel();
```

- `isLocked()` — whether a holder currently owns the mutex
- `waitForUnlock()` — resolves when the mutex *could* be acquired; it does not take the lock, and the lock may be taken again before your next statement
- `cancel()` — rejects every pending waiter with `E_CANCELED` (or a custom error passed to the constructor). The current holder is not forced to release

```typescript
const mutex = new Mutex(new Error('lock cancelled'));
```

Pass a `priority` to `acquire`, `runExclusive`, and `waitForUnlock`. Higher numbers run first. The default is `0`.

## Semaphore

A semaphore is initialized with an integer capacity and can be acquired more than once. Each acquire decrements the value; each release increments it. When the value reaches zero, further acquires wait.

Typical uses: cap parallel HTTP requests, share a fixed worker pool, or bound memory-heavy jobs.

```typescript
const semaphore = new Semaphore(3);

const [value, release] = await semaphore.acquire();
try {
    // `value` is the semaphore count after this acquire.
} finally {
    release();
}
```

```typescript
await semaphore.runExclusive(async (value) => {
    // Exclusive slot; `value` is the count after acquire.
});
```

Both `acquire` and `runExclusive` accept:

| Argument   | Meaning                                      | Default |
| ---------- | -------------------------------------------- | ------- |
| `weight`   | Units to take; waits until `value >= weight` | `1`     |
| `priority` | Higher numbers are scheduled first           | `0`     |

Unscoped `semaphore.release(weight?)` increments by `weight` (default `1`). The releaser returned by `acquire` already knows the weight that was taken — if you release with `semaphore.release()` yourself, pass the same weight.

```typescript
semaphore.getValue();
semaphore.setValue(5);
semaphore.isLocked(); // true when value <= 0
semaphore.cancel();
await semaphore.waitForUnlock(weight?, priority?);
```

`setValue` may wake waiters when the new value is high enough. `waitForUnlock` resolves when an acquire with the given weight and priority could succeed; it does not take a slot.

Cancel pending waiters the same way as a mutex:

```typescript
const semaphore = new Semaphore(2, new Error('lock cancelled'));
semaphore.cancel();
```

## Timeouts

Wrap a mutex or semaphore so `acquire` and `runExclusive` reject after a deadline:

```typescript
import { withTimeout, E_TIMEOUT } from 'mutex-lite';

const timed = withTimeout(new Mutex(), 100);

try {
    await timed.runExclusive(async () => {
        await doWork();
    });
} catch (err) {
    if (err === E_TIMEOUT) {
        // Deadline passed; the callback was not run.
    }
}
```

The wrapped object keeps the same methods. Pass a custom error as the third argument:

```typescript
withTimeout(new Semaphore(5), 100, new Error('pool busy'));
```

## Try without waiting

Fail immediately when the lock is not free:

```typescript
import { tryAcquire, E_ALREADY_LOCKED } from 'mutex-lite';

try {
    await tryAcquire(mutex).runExclusive(() => {
        // Runs only if the mutex was free.
    });
} catch (err) {
    if (err === E_ALREADY_LOCKED) {
        // Someone else holds the lock.
    }
}
```

```typescript
tryAcquire(mutex, new Error('busy')).runExclusive(() => {
    // ...
});
```

## API reference

Method signatures, parameters, and error constants are documented in [API.md](./API.md) and on the [homepage](https://mutex-lite.github.io/mutex-lite/api.html).

## License

[MIT](LICENSE) © [Helen Folsom](mailto:helenfolsom94@proton.me)

Issues and questions: [github.com/MUTEX-LITE/mutex-lite](https://github.com/MUTEX-LITE/mutex-lite)
