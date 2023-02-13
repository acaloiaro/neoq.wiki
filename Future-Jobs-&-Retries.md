# Future jobs

Future jobs are any job with a `RunAfter` later than right now. Future jobs are implemented as a priority queue backed by a database table.

New items are added to the future jobs queue during the following scenarios:
- System startup
- When new jobs are added with a future RunAfter date
- When errors occur when handling normally scheduled jobs

The purpose of the priority queue is twofold
1. To ensure that top priority is given to jobs with the nearest due time
2. So that the system can dedicate a finite set of goroutines to handling future jobs with millisecond precision without hammering the database

## Adding jobs

Jobs may get added to the future jobs queue through multiple paths

### A job is `Enqueued()` with a `RunAfter` > now

- The job is added to the worker's FutureJob priority queue
- The job is inserted into the jobs table

### During system startup

- All jobs with `RunAfter` > now are added to `FutureJobs`

### A worker's Handler.Handle() raises an error

- Exponential backoff is calculated
- Job is updated with `RunAfter` set to the backoff, and `error` set
- Job is added to the FutureJob priority queue

## Listening for jobs

A set of `N` goroutines are dedicated to peeking into the queue to check whether the top item is eligible to be scheduled.

Inside of a database transaction...

1. The item is popped off the queue
2. The goroutine issues a `NOTIFY()` with the ID of the job
3. The transaction is committed
4. If any errors occur, the item is pushed back on the queue with top priority