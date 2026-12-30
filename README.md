# arm092/scheduler

Cron and interval scheduling for Ghi with time zones, overlap prevention and optional Redis leases.

## Install

```sh
mojave add arm092/scheduler https://github.com/arm092/ghi-scheduler.git v0.1.1
```

## Usage

Uses five-field cron (minute, hour, day of month, month, weekday).
The default time zone is UTC. Interval jobs require whole seconds. Concurrent
ticks of the same job are skipped while it runs. Different jobs can run in
parallel. The failure callback handles thrown Ghi exceptions and must not throw.
Call stop from outside jobs to wait for running callbacks. Schedules live in memory.

## Example

```ghi
import arm092.scheduler.Scheduler
import time "go:time"

s := new Scheduler(func(reason string) { println(reason) }, "UTC")
id := s.schedule("0 9 * * 1-5", func() { println("weekday") })
s.every(30 * time.Second, func() { println("tick") })
s.start()
defer s.stop()
// Keep the application running while schedules are active.
s.remove(id)
```

## Redis coordination

```ghi
import arm092.scheduler.Lease

lease := new Lease(redisURL, "billing.daily", 10 * time.Minute)
defer lease.close()
s.distributed("0 9 * * *", lease, func() { println("billing") })
s.start()
defer s.stop()
```

Use the same key and Redis service on every replica. A busy lease skips
the invocation. Release checks ownership. Choose a lifetime longer than
the longest job. A crashed process releases its lease by expiry. This prevents
overlap while the lease is held. It does not deduplicate successive executions
or guarantee exactly-once delivery. Use GHI_REDIS for integration tests.

## Development

Use Ghi 1.0.0 and Mojave. Run `mojave install`, `ghi lint .` and
`ghi test -v .` in the package directory. Integration tests with missing
service settings are skipped.

Requires Mojave 1.0.0 and a compiler embedding Mojave 1.0.0 for named libraries.
