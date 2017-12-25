### Three main mechanism:

1. When master and slave are well-connected, master send a stream of commands.
2. When link breaks, slave reconnects and proceeds with partial resynchronization: obtain part of stream of commands
3. When partial resynchronization is impossible, slave ask for full resynchronization. Master send snapshot to slave, then send stream of commands.

### Important facts

* Asynchronous replication
* Replication is non-blocking on the master side.
* A master can have multiple slaves.
* Slave are able to accept connections from other slaves.

### Allow writes only with N attached replicas

* slaves ping the master every second, acknowledging the amount of replication stream processed.
* masters will remember the last time it received a ping from every slave.
* The user can configure a minimum number of slaves that have a lag not greater than a maximum number of seconds.

```
min-slaves-to-write <number of slaves>
min-slaves-max-lag <number of seconds>
```

### How deal with expiration

1. Slave don't expire keys, master send **DEL** after key expire


