# setup-kividb

Start a [KiviDB](https://kividb.io) server in your GitHub Actions workflow, so your tests can run against it the same way they run against Redis or Valkey.

KiviDB speaks the Redis protocol, so your existing Redis or Valkey client connects to it unchanged.

```yaml
steps:
  - uses: actions/checkout@v4
  - uses: kividbio/setup-kividb@v1
  - run: your-test-command   # connect to localhost:6379
```

## Inputs

| Input | Default | Description |
|---|---|---|
| `version` | `1.3.0` | KiviDB version, or `latest`. |
| `variant` | (empty) | `full` adds Lua scripting (EVAL/EVALSHA) and every module; also `lua` or `tls`. Apps using Lua, such as BullMQ or Redlock, need `full`. |
| `port` | `6379` | Host port. Clients connect to `localhost:<port>`. |
| `args` | (empty) | Extra arguments for the server, e.g. `--maxmemory 256mb`. |
| `container-name` | `kividb` | Name of the Docker container. |
| `timeout` | `60` | Seconds to wait for the server to answer PING. |

## Outputs

| Output | Description |
|---|---|
| `image` | The image that was started, e.g. `kividb/kividb:v1.3.0`. |
| `port` | The host port. |

## Examples

Run your tests against Redis, Valkey and KiviDB side by side:

```yaml
jobs:
  test:
    runs-on: ubuntu-latest
    strategy:
      matrix:
        server: [redis, valkey, kividb]
    services:
      redis:
        image: ${{ matrix.server == 'redis' && 'redis:8' || matrix.server == 'valkey' && 'valkey/valkey:9' || '' }}
        ports: ["6379:6379"]
    steps:
      - uses: actions/checkout@v4
      - if: matrix.server == 'kividb'
        uses: kividbio/setup-kividb@v1
      - run: your-test-command
```

With Lua scripting, on another port:

```yaml
  - uses: kividbio/setup-kividb@v1
    with:
      variant: full
      port: 6380
```

## Requirements

A Linux runner with Docker, such as `ubuntu-latest`.

## License

MIT
