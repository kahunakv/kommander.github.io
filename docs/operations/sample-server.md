# ASP.NET Core Sample Server

`Kommander.Server` is a ready-made ASP.NET Core host in the Kommander repository. Use it to run a Kommander cluster before you write any host code of your own. Start three instances on your machine, and you can watch leader election and replication. You can also watch a failover.

The server is also a reference. When you build your own host, compare your wiring with `Kommander.Server/Program.cs`. It is a sample. It doesn't have an application API, and it writes only demo entries.

The host does six steps.

1. It creates a `RaftManager`.
2. It uses static discovery.
3. It creates the selected durable WAL (write-ahead log) adapter.
4. It uses `GrpcCommunication`.
5. It maps the REST and gRPC Raft routes.
6. It starts a background replication service. At 20-second intervals, this service writes demo `Greeting` entries. It then writes checkpoints.

## Run Three Nodes

You need the .NET 10 SDK. Run the commands from the `Kommander.Server` directory of the [Kommander repository](https://github.com/kahunakv/kommander), one node in each terminal. Start all three within 60 seconds. A node stops with a `TimeoutException` if the cluster does not form within `JoinTimeout`.

```shell
dotnet run -- --host localhost \
  --raft-nodename node1 --raft-nodeid 1 --raft-port 8101 --https-ports 8101 \
  --https-certificate ../certs/development-certificate.pfx \
  --allow-insecure-certificate-validation \
  --initial-cluster localhost:8102 localhost:8103 \
  --rocksdb-wal-path /tmp/kommander-sample/node1 --rocksdb-wal-revision v1
```

```shell
dotnet run -- --host localhost \
  --raft-nodename node2 --raft-nodeid 2 --raft-port 8102 --https-ports 8102 \
  --https-certificate ../certs/development-certificate.pfx \
  --allow-insecure-certificate-validation \
  --initial-cluster localhost:8101 localhost:8103 \
  --rocksdb-wal-path /tmp/kommander-sample/node2 --rocksdb-wal-revision v1
```

```shell
dotnet run -- --host localhost \
  --raft-nodename node3 --raft-nodeid 3 --raft-port 8103 --https-ports 8103 \
  --https-certificate ../certs/development-certificate.pfx \
  --allow-insecure-certificate-validation \
  --initial-cluster localhost:8101 localhost:8102 \
  --rocksdb-wal-path /tmp/kommander-sample/node3 --rocksdb-wal-revision v1
```

Until the peers are up, each node logs connection errors. The `Development` launch profile also logs at debug level. This means that the output is busy. Once the cluster forms, look for lines like these.

```text
2 #1 Replicated log with id: 1 71ms
2: Log received: 1 Committed Greeting (50 bytes)
#2 Replicated checkpoint log with id: 481
```

A node prints `Log received` for each entry that it applies. To watch a failover, stop one node. The other two elect new leaders for its partitions and keep writing. Start the node again with the same command, and it catches up.

A node writes only to the partitions that it leads. This means that the writes move with leadership during a failover.

:::warning Development only
This command is safe only on your own machine. `--host localhost` binds the listener to loopback. This is necessary because the default `--node-auth-mode` of `Disabled` doesn't authenticate peers. `--allow-insecure-certificate-validation` turns off the check of peer certificates, and the repository publishes the private key of the development certificate. For a real deployment, see [Security And Authentication](../guides/security-and-authentication.md).
:::

## Command-Line Options

The server always uses `GrpcCommunication` with its default scheme of `https://`, and no option changes that. A cluster of these servers therefore needs `--https-certificate`, and `--raft-port` must name one of the `--https-ports`.

The table lists the important command-line options.

| Option | Description |
| --- | --- |
| `--host`, `-h` | The host for the incoming ASP.NET Core connections. Default: `*`, all interfaces. With `--node-auth-mode Disabled`, the server doesn't start on an address that is not loopback, unless you pass `--allow-unauthenticated-cluster`. |
| `--node-auth-mode` | How nodes authenticate each other. Default: `Disabled`. The other values are `SharedSecret` and `MutualTls`. |
| `--allow-unauthenticated-cluster` | Permits `Disabled` on an address that is not loopback. All Raft endpoints are then open to unauthenticated requests from the network. Development only. |
| `--allow-insecure-certificate-validation` | Turns off the check of peer TLS certificates. Development only. |
| `--initial-cluster` | The endpoints of the other nodes for static discovery. The server requires at least two. |
| `--initial-cluster-partitions` | The initial count of user partitions. Default: `16`. |
| `--raft-nodename` | The stable node name. Default: the machine name. Set it when several nodes share a machine. |
| `--raft-nodeid` | The integer node id. Default: `0`, which derives the id from the node name. |
| `--raft-host` | The host advertised for the Raft traffic. Default: `localhost`. |
| `--raft-port` | The port advertised for the Raft traffic. Default: `2070`. No listener uses this default. Set it to a port that the node binds. |
| `--http-ports`, `-p` | The HTTP ports to bind. Default: `8004`. With a certificate, the server binds no HTTP port unless you pass `--allow-plaintext-listener`. |
| `--allow-plaintext-listener` | Binds the HTTP ports even when a certificate is set. It is not allowed in `MutualTls` mode. |
| `--https-ports` | The HTTPS ports to bind. Default: `8005`. The server binds them only with a certificate. |
| `--https-certificate` | The path of the HTTPS certificate. Relative paths start at the working directory, which `dotnet run` sets to the project directory. |
| `--https-certificate-password` | The password of the HTTPS certificate. Default: empty. |
| `--wal-adapter` | The WAL backend to construct. Supported values: `rocksdb` and `sqlite`. Default: `rocksdb`. |
| `--rocksdb-wal-path` | The RocksDB WAL directory. It applies with `--wal-adapter rocksdb`. Give each node a separate path. RocksDB locks the directory. |
| `--rocksdb-wal-revision` | The revision component of the RocksDB WAL path. Use it with `--rocksdb-wal-path`. |
| `--sqlite-wal-path` | The SQLite WAL directory. It applies with `--wal-adapter sqlite`. |
| `--sqlite-wal-revision` | The revision component of the SQLite WAL path. Use it with `--sqlite-wal-path`. |

The server is compatible with an older configuration of the sample server. The path options of the selected adapter can be empty while the path options of the other adapter have values. The server then uses the other path and prints a warning. Set the path flag and the revision flag that match `--wal-adapter`. The configuration then says exactly where the server stores the WAL.
