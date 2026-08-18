# mutex-lite API

Synchronization primitives for asynchronous JavaScript and TypeScript.

- Homepage: [mutex-lite.github.io/mutex-lite](https://mutex-lite.github.io/mutex-lite/)
- Package: [`mutex-lite`](https://www.npmjs.com/package/mutex-lite)
- Source: [github.com/MUTEX-LITE/mutex-lite](https://github.com/MUTEX-LITE/mutex-lite)
- License: [MIT](LICENSE)

## Install

```bash
npm install mutex-lite
```

## Imports

```javascript
const { Mutex, Semaphore, withTimeout, tryAcquire } = require('mutex-lite');
```

```javascript
import { Mutex, Semaphore, withTimeout, tryAcquire } from 'mutex-lite';
```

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

---

## `Mutex`

Exclusive lock. At most one holder at a time.

```typescript
const mutex = new Mutex(cancelError?: Error);
```

| Parameter     | Type    | Description                                              |
| ------------- | ------- | -------------------------------------------------------- |
| `cancelError` | `Error` | Rejected from cancelled waiters. Default: `E_CANCELED`. |

### `acquire(priority?: number): Promise<MutexInterface.Releaser>`

Waits until the mutex is free, then takes it.

- `priority` — higher numbers run first (default `0`)
- Resolves with an idempotent `release` function. Call it when the critical section finishes.

```typescript
const release = await mutex.acquire();
try {
    // critical section
} finally {
    release();
}
```

```typescript
mutex.acquire().then((release) => {
    try {
        // critical section
    } finally {
        release();
    }
});
```

### `runExclusive<T>(callback: () => Promise<T> | T, priority?: number): Promise<T>`

Acquires the mutex, runs `callback`, then releases — including on throw or rejection.

- `priority` — higher numbers run first (default `0`)
- Resolves to the callback return value (or the fulfillment of its promise)

```typescript
const result = await mutex.runExclusive(async () => {
    return someValue;
});
```

### `release(): void`

Releases the mutex if it is currently locked.

```typescript
mutex.release();
```

Prefer the releaser returned by `acquire` so you do not unlock a different holder’s section.

### `waitForUnlock(priority?: number): Promise<void>`

Resolves when the mutex *could* be acquired. Does not take the lock. After any async gap, another caller may have taken it.

- `priority` — treated like `acquire` for queue order (default `0`)

```typescript
await mutex.waitForUnlock();
```

### `isLocked(): boolean`

`true` while a holder owns the mutex.

```typescript
if (mutex.isLocked()) {
    // locked
}
```

### `cancel(): void`

Rejects every pending waiter with the constructor error (`E_CANCELED` by default). The current holder is not interrupted; the mutex may still be locked after `cancel()`.

```typescript
mutex.cancel();
```

---

## `Semaphore`

Counting semaphore. Initialize with a capacity; each acquire decrements, each release increments. Waiters block when the value is too low.

```typescript
const semaphore = new Semaphore(initialValue: number, cancelError?: Error);
```

| Parameter      | Type     | Description                                              |
| -------------- | -------- | -------------------------------------------------------- |
| `initialValue` | `number` | Starting count (may later become negative via `setValue`) |
| `cancelError`  | `Error`  | Rejected from cancelled waiters. Default: `E_CANCELED`. |

### `acquire(weight?: number, priority?: number): Promise<[number, SemaphoreInterface.Releaser]>`

Waits until `value >= weight`, then decrements by `weight`.

| Parameter  | Default | Description                         |
| ---------- | ------- | ----------------------------------- |
| `weight`   | `1`     | Units to take; must be positive     |
| `priority` | `0`     | Higher numbers are scheduled first  |

Resolves to `[value, release]`:

- `value` — count after this acquire
- `release` — idempotent function that returns the taken weight

```typescript
const [value, release] = await semaphore.acquire();
try {
    // critical section
} finally {
    release();
}
```

### `runExclusive<T>(callback: (value: number) => Promise<T> | T, weight?: number, priority?: number): Promise<T>`

Acquires (with `weight` / `priority`), runs `callback(value)`, then releases — including on throw or rejection.

```typescript
const result = await semaphore.runExclusive(async (value) => {
    return someValue;
});
```

### `release(weight?: number): void`

Increments the semaphore by `weight` (default `1`).

```typescript
semaphore.release();
semaphore.release(2);
```

The releaser from `acquire` already restores the correct weight. If you call `semaphore.release()` yourself, pass the same weight that was acquired.

### `waitForUnlock(weight?: number, priority?: number): Promise<void>`

Resolves when an `acquire` with the same `weight` and `priority` could succeed. Does not take a slot.

```typescript
await semaphore.waitForUnlock();
await semaphore.waitForUnlock(2, 10);
```

### `isLocked(): boolean`

`true` when the current value is `<= 0`.

```typescript
if (semaphore.isLocked()) {
    // no free slots
}
```

### `getValue(): number`

Returns the current count.

```typescript
const value = semaphore.getValue();
```

### `setValue(value: number): void`

Sets the count. A sufficiently large value wakes matching waiters.

```typescript
semaphore.setValue(5);
```

### `cancel(): void`

Rejects every pending waiter with the constructor error. Current holders are not forced to release.

```typescript
semaphore.cancel();
```

---

## `withTimeout(sync, timeoutMs, timeoutError?)`

Decorates a mutex or semaphore. `acquire` and `runExclusive` reject if the lock is not obtained within `timeoutMs` milliseconds.

```typescript
import { withTimeout, E_TIMEOUT } from 'mutex-lite';

const mutex = withTimeout(new Mutex(), 100);
const semaphore = withTimeout(new Semaphore(5), 100, new Error('timed out'));
```

| Parameter      | Description                                      |
| -------------- | ------------------------------------------------ |
| `sync`         | `Mutex` or `Semaphore` instance                  |
| `timeoutMs`    | Deadline in milliseconds                         |
| `timeoutError` | Rejection value. Default: `E_TIMEOUT`.           |

The decorated object keeps the original methods. On timeout, `runExclusive` does not invoke the callback.

```typescript
try {
    await mutex.runExclusive(() => {
        // ...
    });
} catch (err) {
    if (err === E_TIMEOUT) {
        // deadline exceeded
    }
}
```

---

## `tryAcquire(sync, alreadyLockedError?)`

Decorates a mutex or semaphore so `acquire` and `runExclusive` fail immediately when the lock is not free (equivalent to a `0` ms timeout).

```typescript
import { tryAcquire, E_ALREADY_LOCKED } from 'mutex-lite';

const immediate = tryAcquire(mutex);
const custom = tryAcquire(semaphore, new Error('busy'));
```

| Parameter             | Description                                          |
| --------------------- | ---------------------------------------------------- |
| `sync`                | `Mutex` or `Semaphore` instance                      |
| `alreadyLockedError`  | Rejection value. Default: `E_ALREADY_LOCKED`.        |

```typescript
try {
    await tryAcquire(mutex).runExclusive(() => {
        // runs only if the mutex was free
    });
} catch (err) {
    if (err === E_ALREADY_LOCKED) {
        // already held
    }
}
```

---

## Errors

Shared sentinel errors. Compare with `===`.

| Export             | When it is thrown                                      |
| ------------------ | ------------------------------------------------------ |
| `E_CANCELED`       | A pending waiter was cancelled via `cancel()`          |
| `E_TIMEOUT`        | `withTimeout` deadline elapsed                         |
| `E_ALREADY_LOCKED` | `tryAcquire` ran while the resource was unavailable    |

Override any of these by passing a custom `Error` to the `Mutex` / `Semaphore` constructor, `withTimeout`, or `tryAcquire`.

---

## Types

| Export                | Role                                      |
| --------------------- | ----------------------------------------- |
| `MutexInterface`      | Mutex instance shape                      |
| `SemaphoreInterface`  | Semaphore instance shape                  |
| `MutexInterface.Releaser` | `() => void`                          |
| `SemaphoreInterface.Releaser` | `() => void`                      |

---

MIT © [Helen Folsom](mailto:helenfolsom94@proton.me)
