# bloodcat

Small Blood-language TCP relay in the spirit of netcat: one client connection, bidirectional copy between the socket and stdin/stdout.

## Usage

```text
hello [-l] [HOST] PORT

  client:  hello 127.0.0.1 8080
  listen:  hello -l 8080
```

**Client mode** — connect to `HOST:PORT`, then relay until EOF or the peer closes.

**Listen mode** (`-l` / `--listen`) — bind on all interfaces on `PORT`, accept one connection, then relay. Extra host arguments are rejected.

## Build

Requires the Blood toolchain (`blood` on your `PATH`).

```bash
blood build              # produces ./hello (package entry)
blood build -o bnc       # optional output name
```

## Develop

```bash
blood check    # typecheck / sync
blood test     # run tests in main.blood
```

See `AGENTS.md` for package conventions.

## Layout

| File | Role |
|------|------|
| `package.blood` | Package metadata and capabilities |
| `main.blood` | Relay logic, CLI parsing, tests |
| `bnc` | Prebuilt macOS ARM64 binary (optional) |

## License

No license file yet — add one before redistributing binaries or code.