# mqtt_influxDB_converter

Subscribes to MQTT topics, decodes the JSON payloads and writes the values into
an InfluxDB v2 bucket. Which topics, fields and tags is configured in
`config.toml` — adding a sensor needs no code. Runs as a long-lived systemd
service on a Linux host.

## Requirements

- Linux host with systemd
- Python >= 3.12 (see `.python-version`)
- [uv](https://docs.astral.sh/uv/) for dependency management
- A reachable InfluxDB v2 instance and an MQTT broker

## Repository layout

| Path                              | Purpose |
|-----------------------------------| --- |
| `mqtt_influx_bridge/`             | The application (`mqtt-influx-bridge` command) |
| `tests/`                          | pytest suite; needs no broker or database |
| `config.toml.example`             | Annotated configuration template, copied to `config.toml` |
| `influx.env.example`              | Template for the InfluxDB credentials, deployed to `/etc/automation/influx.env` |
| `mqtt_influxDB_converter.service` | systemd unit |
| `example_messages/`               | Real payloads, for reference when writing `[[sensor]]` blocks |
| `docs/ARCHITECTURE.md`            | Design and the reasoning behind it |
| `pyproject.toml` / `uv.lock`      | Project metadata and locked dependencies |

## Configuration

Two sources, kept apart so secrets are never committed:

- **`config.toml`** — non-secret settings. Not tracked by git; start from
  `config.toml.example`, whose comments explain every key:
  - `log_level` (optional, default `INFO`) and `log_dir` (optional, see [Logging](#logging))
  - `[mqtt]` — `host`, `port`
  - `[influx]` (optional) — `batch_size`, `flush_interval_ms`
  - `[[sensor]]` — one block per topic filter: `topic` (wildcards allowed),
    `measurement`, `fields` (Influx field → JSON key, dotted for nested),
    `cast`, `tags`, `tags_from_topic`
- **Environment** — the InfluxDB credentials:

  | Variable | Description | Example |
  | --- | --- | --- |
  | `INFLUX_URL` | Base URL of the InfluxDB instance | `http://192.168.1.10:8086` |
  | `INFLUX_TOKEN` | API token with write access to the bucket | `abc123...` |
  | `INFLUX_ORG` | InfluxDB organisation | `homelab` |
  | `INFLUX_BUCKET` | Target bucket | `telemetry` |

The config is validated at startup; any problem is logged as `config: …` and
the process exits with code 1.

### Command line

```
mqtt-influx-bridge [--config PATH] [--dry-run] [--debug]
```

| Option | Effect |
| --- | --- |
| `--config PATH` | Config file, default `config.toml` in the current directory |
| `--dry-run` | Print readings to stdout instead of writing to InfluxDB |
| `--debug` | Log at `DEBUG`, overriding `log_level` |

### Logging

Logs always go to stdout, so under systemd they land in the journal. If
`log_dir` is set, they also go to `<log_dir>/mqtt_influx_bridge.log`, rotated at
midnight with the last 30 kept. Once an hour the message/reading/error counts
of that hour are logged; on shutdown the totals.

## Deployment

The paths below are the ones hard-coded in `mqtt_influxDB_converter.service`.
If you deploy somewhere else, edit `WorkingDirectory`, `ExecStart`,
`EnvironmentFile` and `ReadWritePaths` to match.

### 1. Get the code onto the host

```bash
git clone <repo-url> /root/mqtt_influxDB_converter
cd /root/mqtt_influxDB_converter
```

### 2. Create the virtual environment

The unit runs `mqtt-influx-bridge` from the project-local `.venv`:

```bash
uv sync
/root/mqtt_influxDB_converter/.venv/bin/mqtt-influx-bridge --help
```

### 3. Write the configuration

```bash
cp config.toml.example config.toml
$EDITOR config.toml
```

To log to a file as well, set `log_dir = "/root/logs"` — the unit runs with
`ProtectSystem=strict`, and that is the one writable path.

### 4. Provide the InfluxDB credentials

```bash
install -d -m 0750 /etc/automation
install -m 0600 influx.env.example /etc/automation/influx.env
$EDITOR /etc/automation/influx.env
```

Format is systemd `EnvironmentFile` syntax: one `KEY=value` per line, no
`export`, no quoting unless the value really contains the quotes.

### 5. Create the log directory

Needed even without `log_dir`: systemd refuses to start a unit whose
`ReadWritePaths` entry does not exist.

```bash
install -d -m 0755 /root/logs
```

### 6. Try it, then install and start the unit

A dry run shows whether the config is valid and messages arrive (Ctrl-C to stop).
Outside systemd nothing loads the credentials, so source the env file first —
in a subshell, so the token does not stay in your shell:

```bash
(set -a; . /etc/automation/influx.env; .venv/bin/mqtt-influx-bridge --dry-run)
```

```bash
cp mqtt_influxDB_converter.service /etc/systemd/system/
systemctl daemon-reload
systemctl enable --now mqtt_influxDB_converter.service
```

### 7. Check that it is running

```bash
systemctl status mqtt_influxDB_converter.service
journalctl -u mqtt_influxDB_converter.service -f
```

## The systemd unit explained

```ini
[Unit]
After=network-online.target
Wants=network-online.target
```

Startup is delayed until the network is actually up, since the service needs
both the broker and InfluxDB.

```ini
[Service]
User=root
Group=root
WorkingDirectory=/root/mqtt_influxDB_converter
ExecStart=/root/mqtt_influxDB_converter/.venv/bin/mqtt-influx-bridge --config /root/mqtt_influxDB_converter/config.toml
EnvironmentFile=/etc/automation/influx.env
```

The venv's console script is invoked directly, so no shell or activation step
is involved. `EnvironmentFile` injects the InfluxDB variables into the process
environment. On `systemctl stop` the service gets SIGTERM, flushes pending
points to InfluxDB and exits cleanly.

Hardening:

| Directive | Effect |
| --- | --- |
| `NoNewPrivileges=true` | The process cannot gain privileges via setuid/setgid |
| `ProtectSystem=strict` | The whole filesystem is read-only except `ReadWritePaths` |
| `ReadWritePaths=/root/logs/` | The one writable path — the log destination |
| `PrivateTmp=true` | Private `/tmp` and `/var/tmp` |

Restart behaviour:

| Directive | Effect |
| --- | --- |
| `Restart=always` | Restarted on any exit, clean or not |
| `RestartSec=5` | Five seconds between restart attempts |

## Updating a deployment

```bash
cd /root/mqtt_influxDB_converter
git pull
uv sync                                  # only needed if dependencies changed
systemctl restart mqtt_influxDB_converter.service
```

If the unit file itself changed, copy it over and `systemctl daemon-reload`
before restarting. Compare `config.toml` against `config.toml.example` for new
options.

## Uninstalling

```bash
systemctl disable --now mqtt_influxDB_converter.service
rm /etc/systemd/system/mqtt_influxDB_converter.service
systemctl daemon-reload
rm -rf /root/mqtt_influxDB_converter
rm /etc/automation/influx.env            # removes the credentials
```

## Troubleshooting

| Symptom | Likely cause |
| --- | --- |
| `status=203/EXEC` | `.venv` missing or `ExecStart` path wrong — run `uv sync` in `WorkingDirectory` |
| `status=226/NAMESPACE` | A `ReadWritePaths` directory does not exist — create `/root/logs` |
| `Failed to load environment files` | `/etc/automation/influx.env` missing or unreadable by root |
| `config: …` in the journal, restart loop every 5 s | Invalid `config.toml` or missing `INFLUX_*` variable — the message names the key |
| `dropped message on <topic>: …` | A payload did not match its `[[sensor]]` block; the message is skipped, the service keeps running |
| Config or token changes have no effect | The process reads them at startup only — restart the service |

## Local development

```bash
uv sync
cp config.toml.example config.toml       # then point [mqtt] at your broker
uv run mqtt-influx-bridge --dry-run --debug
```

`--dry-run` still validates the credentials, so export the `INFLUX_*`
variables first (any non-empty values do for a dry run):

```bash
cp influx.env.example influx.env         # git-ignored; edit as needed
set -a && . ./influx.env && set +a
```

Run the tests:

```bash
uv run pytest
```

## License

MIT — see [LICENSE](LICENSE).
