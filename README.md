# ternq

A durable message queue: a small broker, and the Tern client for it. Named queues, consumer
groups, at-least-once delivery, delayed messages, dead letters, replication with failover.

```sh
tern add ternq                                     # the client, and the server's source
tern build deps/ternq/server/main.tn -o ternq      # the server: one binary
./ternq --port 7070 --data ./qdata
```

(Before Tern 0.0.11: `tern add ternq https://github.com/Ternlang-tn/ternq.git`.)

```python
import ternq

fn main():
    c = ternq.connect("127.0.0.1", 7070)
    if not c.ok:
        print("no broker on port 7070")
        return
    c.publish("jobs", "resize 42.png")             # returns once it's on disk
    s = c.subscribe("jobs", "workers", 64)         # group "workers", 64 unacked at most
    m = ternq.empty_msg()
    while s.next(&m):                              # waits for the next message
        print(m.body)
        c.ack(m)                                   # or c.nack(m): redeliver now
```

- Every group gets every message; the consumers in a group share them.
- **Delivery is at least once.** A message that isn't acked is delivered again, so a handler
  has to cope with an occasional repeat. After 5 tries it goes to the queue `NAME.dlq`.
- The server listens on 127.0.0.1 unless told otherwise. To serve other machines, give it a
  token: `./ternq --host 0.0.0.0 --token "$SECRET"`, and connect with
  `ternq.connect_auth(["host:7070"], secret)`. There's no TLS yet: keep it on a private network.
- The server runs on macOS and Linux.

The guide is at https://ternlang.dev/docs/packages/ternq.html. The client's whole API is the comment at the top of [ternq.tn](ternq.tn) (`tern guide ternq`
prints it). The server's options are at the top of [server/main.tn](server/main.tn); how it
works, durability and failover are in [server/README.md](server/README.md).

`tern add` lists what a package's code can reach, and counts every file in it. The client only
uses the network; the C, file and OS access it reports is the server's, which is compiled only
when you build it.

This package was called `queue` before 0.2.0: change `import queue` to `import ternq`, and
`queue.` to `ternq.`.

## Tests and benchmarks

They're in the [Tern repository](https://github.com/Ternlang-tn/tern), which uses ternq to test
the language too: `tests/run/queue_*`, and `bench/queue` (against the same design in Rust and Go,
and a check that kills brokers with `kill -9`).

## License

MIT or Apache-2.0
