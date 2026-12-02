# Sahamati Net Agent (SNA) — Linux Setup Guide

| | |
|---|---|
| **Applies to** | SNA v1.5.1, Linux binary distribution |
| **Audience** | Regulated-entity operations / infrastructure teams |
| **Environments** | Development (DEV), User Acceptance Testing (UAT) and Production (PROD) |

---

## 1. Overview

Sahamati Net Agent (SNA) is a single, self-contained Linux executable. It has no runtime
dependencies (no Java, Python, Docker or system libraries required).

SNA reads its configuration and credentials from files **at startup**. These files are not part
of the executable, so the same binary is used for DEV, UAT and PROD; only the configuration and
credentials differ.

---

## 2. What you receive from Sahamati

| Item | Description |
|---|---|
| `sna-v1.5.1-linux-<arch>.tar.gz` | Release package (`<arch>` is `amd64` or `arm64`) |
| SHA-256 checksum | Shared separately, to verify the package |
| `config/config.dev.yaml` | Configuration for the DEV environment |
| `config/config.uat.yaml` | Configuration for the UAT environment |
| `config/config.prod.yaml` | Configuration for the PROD environment |
| `credentials.json.example` | Template for your entity credentials |

Package contents after extraction:

```
sna                          ← SNA executable
config/config.dev.yaml       ← DEV configuration
config/config.uat.yaml       ← UAT configuration
config/config.prod.yaml      ← PROD configuration
credentials.json.example     ← credentials template
```

> **Credentials are not supplied in the package.** Use the Entity ID and Entity Secret issued to
> your organisation during Sahamati onboarding. DEV, UAT and PROD each use separate credentials.

---

## 3. Prerequisites

| Requirement | Detail |
|---|---|
| Operating system | Any 64-bit Linux distribution |
| CPU architecture | `x86_64` → use the `amd64` package; `aarch64` → use the `arm64` package. Check with `uname -m`. |
| Disk | Persistent disk for the datastore directory (see §9) |
| Inbound port | `4044/tcp` (configurable via `PORT`) |
| Outbound access | HTTPS (443) to the Sahamati hosts listed in your configuration file (see §6.2) |
| User account | A dedicated non-root service account is recommended |

---

## 4. Directory layout

SNA resolves **all file paths relative to the directory it is started from** (its working
directory). The recommended location is `/opt/sna`:

```
/opt/sna/
├── sna                   ← executable
├── credentials.json      ← your entity credentials (you create this)
├── config/
│   └── config.yaml       ← active configuration (copied from the dev, uat or prod file)
├── certs/                ← only if TLS or JWS signing is enabled (see §6.3)
└── datastore/            ← created by SNA on first start
```

> **Important:** SNA always reads `config/config.yaml` from its working directory. Always start
> it from `/opt/sna`, or set `WorkingDirectory=/opt/sna` when running it as a service (§8).

---

## 5. Installation

### 5.1 Verify the package

```bash
sha256sum sna-v1.5.1-linux-amd64.tar.gz
```

The output must match the checksum provided by Sahamati. Do not proceed if it differs.

### 5.2 Create the service account and extract

```bash
sudo useradd -r -s /sbin/nologin sahamati
sudo mkdir -p /opt/sna
sudo tar -xzf sna-v1.5.1-linux-amd64.tar.gz -C /opt/sna
sudo chmod +x /opt/sna/sna
```

---

## 6. Configuration

### 6.1 Select the environment

Copy the configuration file for this server to `config/config.yaml`:

**DEV server**

```bash
sudo cp /opt/sna/config/config.dev.yaml /opt/sna/config/config.yaml
```

**UAT server**

```bash
sudo cp /opt/sna/config/config.uat.yaml /opt/sna/config/config.yaml
```

**PROD server**

```bash
sudo cp /opt/sna/config/config.prod.yaml /opt/sna/config/config.yaml
```

Only `config/config.yaml` is read by SNA. The environment files are kept for reference.

> Use one environment per server. Never combine the configuration of one environment with the
> credentials of another (for example, UAT configuration with PROD credentials).

### 6.2 Environment differences

The supplied files differ in the Sahamati endpoints they connect to. Do not change these values;
they are set by Sahamati for each environment.

| Key (under `config:`) | Purpose | DEV | UAT | PROD |
|---|---|---|---|---|
| `sla.sla_api_url` | SLA metrics push | `https://api.dev.sahamati.org.in/sla-inputs/aa/v1/push` | As in `config.uat.yaml` | As in `config.prod.yaml` |
| `sla.token_generation_base_url` | Entity token generation | `https://api.dev.sahamati.org.in/iam/v1` | As in `config.uat.yaml` | As in `config.prod.yaml` |
| `billing.billing_api_url` | Billing metrics push | `https://data.dev.sahamati.org.in/metrics/billing/v1/push` | As in `config.uat.yaml` | As in `config.prod.yaml` |
| `telemetry.telemetry_api_url` | Telemetry push | `https://api.dev.sahamati.org.in/sla-inputs/aa/v1/push` | As in `config.uat.yaml` | As in `config.prod.yaml` |
| Credentials | Entity ID / Secret | DEV credentials | UAT credentials | PROD credentials |

Allow outbound HTTPS from the server to every host in the four URLs above.

### 6.3 Settings you may change

| Key (under `config:`) | Default | When to change |
|---|---|---|
| `PORT` | `"4044"` | If port 4044 is unavailable on your server |
| `LOG_LEVEL` | `"INFO"` | `DEBUG` for troubleshooting only; `INFO` for normal operation |
| `store.db.datastore_path` | `"./datastore"` | To place the datastore on a dedicated disk (absolute path allowed) |
| `entityConfig.credentials` | `"credentials.json"` | To store the credentials file elsewhere (absolute path allowed) |
| `debugConfig.token` | — | **Set a long random value of your own** before first start |
| `tls.https_enabled` | `false` | Set to `true` to serve HTTPS directly from SNA |
| `tls.cert_file` / `tls.key_file` | `./certs/server.crt` / `./certs/server.key` | Paths to your TLS certificate and private key when HTTPS is enabled |
| `sla.jws_private_key_path` | `certs/sla_jws_private.pem` | Only used when `sla.jws_signing_enabled` is `true`, as advised by Sahamati |

Do not change any other key unless advised by Sahamati.

### 6.4 Credentials file

Create `credentials.json` from the template:

```bash
cd /opt/sna
sudo cp credentials.json.example credentials.json
sudo vi credentials.json
```

```json
{
  "entityId": "<your Entity ID for this environment>",
  "entitySecret": "<your Entity Secret for this environment>",
  "token": ""
}
```

| Field | Required | Notes |
|---|---|---|
| `entityId` | Yes | Issued by Sahamati |
| `entitySecret` | Yes | Issued by Sahamati. Keep confidential. |
| `token` | No | Leave empty. SNA generates the token from the secret at startup. |

SNA will **not start** if this file is missing, is not valid JSON, or has an empty `entityId` or
`entitySecret`.

### 6.5 Permissions

```bash
sudo chown -R sahamati:sahamati /opt/sna
sudo chmod 600 /opt/sna/credentials.json
sudo chmod 700 /opt/sna/certs 2>/dev/null || true
```

Never commit `credentials.json` to version control or share it over email or chat.

---

## 7. First start (manual check)

Run SNA in the foreground once to confirm the setup:

```bash
cd /opt/sna
sudo -u sahamati SVCVER=v1.5.1 ./sna
```

From a second terminal:

```bash
curl http://localhost:4044/sna/v1/ping
curl http://localhost:4044/sna/v1/version
```

Use `https://` if TLS is enabled. The version endpoint should report `v1.5.1`.

Stop SNA with `Ctrl+C` once both checks succeed, then set it up as a service (§8).

> Port `9090` is an internal diagnostics port bound to `127.0.0.1` only. It is not reachable from
> other hosts and does not need a firewall rule.

---

## 8. Run as a systemd service

Create `/etc/systemd/system/sna.service`:

```ini
[Unit]
Description=Sahamati Net Agent
After=network-online.target
Wants=network-online.target

[Service]
User=sahamati
Group=sahamati
WorkingDirectory=/opt/sna
Environment=SVCVER=v1.5.1
ExecStart=/opt/sna/sna
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Enable and start:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now sna
sudo systemctl status sna
```

View logs:

```bash
journalctl -u sna -f
```

---

## 9. Operations

### 9.1 Datastore

`datastore/` holds metrics that are waiting to be sent to Sahamati.

- Keep it on **persistent** storage. Do not use `tmpfs` or a disk that is wiped on reboot.
- Include it in your regular backups.
- Do not delete or edit files in it while SNA is running.

### 9.2 Stopping and restarting

```bash
sudo systemctl restart sna
```

Plan stops and restarts for a **low-traffic period**. Requests still being processed at the
moment SNA stops may not be reported.

### 9.3 Configuration changes

The following keys are applied automatically while SNA is running, within the configured
`config_reload.poll_interval` (default 30 minutes):

- `LOG_LEVEL`
- `processConfig.log_transactions`, `processConfig.developer_config.capture_txn`
- `sla.disable_sla_push`, `sla.log_sla`
- `billing.disable_billing_push`, `billing.log_billing`
- `telemetry.disable_telemetry_push`, `telemetry.log_telemetry`

All other keys (including `PORT`, URLs and paths) require a restart.

### 9.4 Upgrading to a new version

1. Verify the new package checksum (§5.1).
2. Stop SNA: `sudo systemctl stop sna`
3. Replace **only** `/opt/sna/sna` with the new executable and run `chmod +x`.
4. Apply any configuration changes listed in the release notes.
5. Update `SVCVER` in `sna.service`, then `sudo systemctl daemon-reload`.
6. Start SNA: `sudo systemctl start sna` and repeat the checks in §7.

Keep `config/`, `credentials.json`, `certs/` and `datastore/` unchanged.

---

## 10. Troubleshooting

| Symptom / log message | Cause | Action |
|---|---|---|
| `credentials file not found at ...` | SNA started from the wrong directory, or file missing | Start from `/opt/sna` / check `WorkingDirectory`; check the file name |
| `parse credentials JSON` | Invalid JSON in `credentials.json` | Validate the file (e.g. `jq . credentials.json`) |
| `entityId is missing or empty` / `entitySecret is missing or empty` | Field empty in `credentials.json` | Fill in the value issued by Sahamati |
| `TLS validation failed` | HTTPS enabled but certificate or key missing/invalid | Check `tls.cert_file` and `tls.key_file` |
| SNA exits immediately with a config error | `config/config.yaml` missing or invalid | Confirm §6.1 was done; check YAML indentation |
| `exec format error` when starting | Wrong architecture package | Check `uname -m` and use the matching package (§3) |
| `permission denied` when starting | Executable bit missing | `chmod +x /opt/sna/sna` |
| `address already in use` | Port 4044 used by another process | Free the port or change `PORT` (§6.3) |
| Token or push errors in the logs | Outbound HTTPS blocked, or wrong credentials for the environment | Check firewall/proxy for the hosts in §6.2; confirm the DEV/UAT/PROD credentials match the config in use |

When contacting Sahamati support, share the SNA version, environment (DEV/UAT/PROD) and the relevant
log lines. **Do not share `credentials.json` or the Entity Secret.**

---

## 11. Setup checklist

- [ ] Package checksum verified
- [ ] Correct architecture package (`uname -m`)
- [ ] Extracted to `/opt/sna`, executable bit set
- [ ] Correct environment config (DEV / UAT / PROD) copied to `config/config.yaml`
- [ ] `debugConfig.token` changed from the default
- [ ] `credentials.json` created with this environment's Entity ID and Secret; permissions `600`
- [ ] Datastore on persistent storage
- [ ] Outbound HTTPS to Sahamati hosts allowed
- [ ] `/sna/v1/ping` and `/sna/v1/version` respond
- [ ] systemd service enabled and running
