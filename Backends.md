# Backends 

Backends are the core of neoq. Anything that implements the [neoq.Neoq](https://github.com/acaloiaro/neoq/blob/18b811fb93c7f6b553c99d022fbae0f1ae2aa73e/neoq.go#L62) interface is a "backend". 

Neoq provides three native backends -- `memory`, `postgres`, and `redis` -- but users may implement `neoq.Neoq` to create their own backends for preferred queue technology. Contributors to the neoq project are encouraged to open an issue or pull request to add any queue technologies that they would like supported.

## What makes a backend?

Each backend provides the same _core_ functionality. 

**Core Functionality**
- Jobs may be added to arbitrary queues to be processed by handlers 
- Job handler errors are retried with exponential backoff 
- Periodic jobs can be registered to run as [frequently as every second](https://pkg.go.dev/github.com/robfig/cron?#hdr-CRON_Expression_Format)

