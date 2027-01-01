# bloodcat (`bnc`)

**v1.0** — a **netcat-style** CLI in [Blood](https://github.com/anomalyco/blood): relay bytes between **stdin/stdout** and **TCP, UDP, or UNIX** sockets. Built for local debugging, ad-hoc pipes, and scripting with familiar `nc`-style flags.

## Quick start

```bash
blood build hello.main -o bnc
./bnc -h
```

## Features

| Category | What you get |
|----------|----------------|
| **Transports** | TCP (default), UDP (`-u`), UNIX stream (`-U` / `-lU`) |
| **Roles** | Outbound connect, inbound listen (`-l`), accept many sessions (`-l -k`) |
| **Relay** | Concurrent stdin ↔ socket pumps (`race`); ending one side tears down the other |
| **DNS** | Resolve hostnames; **`-n`** uses literal IPs only |
| **Scan** | **`-z`** / **`-zv`**: TCP connect probe, no application I/O |
| **Timeouts** | **`-w`** connect deadline; **`-i`** idle session; **`-q`** linger after stdin EOF |
| **Binding** | **`-s`** bind or source address; **`-p`** fixed local port (client) |
| **Wire format** | **`-C`**: send LF as CRLF, show peer CRLF as LF |
| **Proxy** | **`-X`**: HTTP **`CONNECT`** tunnel, then plain TCP relay |
| **Listen UX** | **`-D`** or non-tty stdin: no stdin relay on listen; **`-v`/`-x`** on stderr |
| **Errors** | Connection and DNS failures on stderr (`hello:` prefix in logs) |

Verbose / hex output never pollutes stdout—only relayed payload goes there.

## Usage

```text
bnc [OPTIONS] [HOST] PORT
bnc [OPTIONS] -U PATH                 # UNIX client
bnc -lU PATH                         # UNIX listen (also: -l -U PATH)
```

### Modes

| Mode | Example | Behavior |
|------|---------|----------|
| **TCP client** | `./bnc 127.0.0.1 8080` | Connect, relay until EOF or peer close |
| **TCP listen** | `./bnc -l 8080` | Bind `0.0.0.0`, accept **one** client, relay |
| **TCP keep listen** | `./bnc -l -k 8080` | After each session, **accept** again |
| **UDP client** | `./bnc -u 1.1.1.1 53` | Connected UDP relay |
| **UDP listen** | `./bnc -u -l 5353` | First datagram sets the reply peer |
| **UDP keep listen** | `./bnc -u -l -k 5353` | New “session” after idle/close; peer re-learned per datagram |
| **UNIX client** | `./bnc -U /var/run/docker.sock` | Stream on domain socket |
| **UNIX listen** | `./bnc -lU /tmp/sock` or `./bnc -l -U /tmp/sock` | Bind path, accept, relay |
| **Proxy client** | `./bnc -X proxy:8080 www.example.com 80` | CONNECT, then relay |

### Options

| Flag | Long | Description |
|------|------|-------------|
| `-l` | `--listen` | Listen instead of connect |
| `-k` | `--keep-open` | After each session, listen again (**requires `-l`**) |
| `-u` | `--udp` | UDP instead of TCP |
| `-n` | `--numeric` | No DNS — `HOST` must be an IP |
| `-z` | `--scan` | Zero-I/O TCP probe (success = port accepts connect); not with `-l` |
| `-s ADDR` | `--bind`, `--source` | Listen bind address or client source IP |
| `-p PORT` | `--source-port` | Client local port (**with `-s`** optional) |
| `-w SEC` | `--connect-timeout` | TCP connect timeout (seconds); works with `-s`/`-p` |
| `-q SEC` | `--delay` | After stdin EOF, wait up to SEC seconds before close (`0` ok) |
| `-i SEC` | `--idle-timeout` | Close after SEC seconds with **no** traffic |
| `-C` | `--crlf` | Send `\n` as `\r\n`; display `\r\n` from peer as `\n` |
| `-U` | `--unix` | UNIX socket path (listen with `-l`) |
| `-X HOST[:PORT]` | `--proxy` | HTTP CONNECT proxy (default proxy port **8080**) |
| `-D` | `--no-stdin` | On listen: never read stdin (also **auto** if fd 0 is not a tty) |
| `-h` | `--help` | Short usage on **stdout** |
| `-v` | `--verbose` | Steps and byte counts on **stderr** |
| `-x` | `--hex` | Hexdump relayed bytes on **stderr** |

Short flags cluster when the token is longer than two characters, e.g. `-lvx`, `-lDk`, `-nz`, `-vx`.

## Examples

### TCP

```bash
# Two terminals — chat through a relay
./bnc -l -k 8080
nc 127.0.0.1 8080

# One-shot pipe into a service
printf 'GET / HTTP/1.0\r\n\r\n' | ./bnc 127.0.0.1 8080

# Loopback listen only
./bnc -s 127.0.0.1 -l -k 3000

# Connect with deadline and fixed source
./bnc -w 5 -s 10.0.0.2 -p 40000 remote.example.com 443

# Port open? (exit 0 if connect succeeds)
./bnc -nz 192.168.1.1 22
./bnc -zv example.com 80    # one line on stderr when open

# Give the peer time after you close stdin
printf 'request' | ./bnc -q 2 127.0.0.1 8080

# Drop idle chat sessions
./bnc -l -k -i 300 8080

# Line endings for text protocols
./bnc -C 127.0.0.1 25
```

### UDP

```bash
# Listener: have nc send first so bnc learns your address
./bnc -u -l -k 5353
nc -u 127.0.0.1 5353

# Connected UDP client (e.g. DNS-sized payloads)
printf '\x00\x01' | ./bnc -u -v 1.1.1.1 53

# Idle limit on a UDP listener (interactive stdin)
./bnc -u -l -k -i 60 9000
```

### UNIX & proxy

```bash
# Hit a local socket API
./bnc -U /var/run/docker.sock

# Temporary debug listener
./bnc -lU /tmp/myapp.sock -k

# Corporate HTTP proxy → cleartext HTTP
./bnc -X proxy.corp:8080 internal.service 80

# Debug path (verbose + hex on stderr)
./bnc -vx -X 127.0.0.1:8888 example.com 80
```

### Scripts and CI (no `sleep infinity`)

On **listen**, if stdin is not a terminal (or you pass **`-D`**), `bnc` **does not** read stdin; it waits on **`accept`** (TCP/unix) or the socket (UDP). **Do not** pipe `sleep infinity` into `bnc`—jobs never finish.

**TCP daemon-style:**

```bash
PORT=8080
./bnc -l -k "$PORT" </dev/null &
LP=$!
sleep 0.2
printf 'ping\n' | nc -w2 127.0.0.1 "$PORT"
kill "$LP"
wait "$LP" 2>/dev/null
```

**UDP with `-l -k -i` and no peer:** if stdin is skipped, one **`-i`** period with no traffic **exits** instead of spinning (avoids endless idle logs). Use a real TTY on stdin when you want **`-k`** to wait indefinitely for the first datagram.

```bash
# Bound UDP, no stdin, exits after -i if nobody talks:
./bnc -u -l -k -D -i 5 41236 </dev/null
```

## Build & test

Requires Blood on `PATH` (`blood guide` for install).

```bash
blood build hello.main -o bnc
blood check
blood test    # 26 unit tests (CLI parse, relay helpers)
blood lint
```

Capabilities: `.Net`, `.Stdio`, `.Env`, `.Scheduler` (thread pool for relay `race`).

See `AGENTS.md` for package conventions.

## Layout

| File | Role |
|------|------|
| `package.blood` | Name, version `1.0.0`, entry `hello.main`, caps |
| `main.blood` | CLI, relay, tests |
| `bnc` | Built binary (`blood build hello.main -o bnc`) |

## Out of scope (v1)

- **TLS** client (`tls.io` / `openssl s_client` for now).
- TLS termination on listen.

## License

MIT — see [LICENSE](LICENSE).