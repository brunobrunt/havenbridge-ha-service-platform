# Stage 5 — Ollama Integration

## 1. Objective

Integrate self-hosted n8n with a locally hosted large language model using Ollama on the syrus Linux server.

The objective is to generate AI-assisted HavenBridge incident reports without requiring an external cloud-based LLM API.

## 2. Architecture

```text
n8n Docker Container
172.18.0.2
        |
        v
Socat TCP Proxy
172.18.0.1:11435
        |
        v
Ollama API
127.0.0.1:11434
        |
        v
Qwen 2.5:3b
```

## 3. Component Responsibilities

| Component | Responsibility |
|---|---|
| syrus | Ubuntu Linux infrastructure host |
| Docker | Container runtime |
| n8n | Workflow orchestration |
| Socat | TCP connection forwarding |
| systemd | Service lifecycle management |
| Ollama | Local AI model serving and inference |
| Qwen | Large language model for incident report generation |

## 4. Verified Software Versions

Verification date: November 29, 2026.

| Component | Version |
|---|---|
| Ollama | 0.40.2 |
| n8n | 2.46.7 |

The n8n container uses the following pinned image:

```text
docker.n8n.io/n8nio/n8n:2.46.7
```

## 5. Installed AI Models

The following models were verified using `ollama list`:

| Model | Model ID | Size |
|---|---|---|
| qwen2.5:3b | 357c53fb659c | 1.9 GB |
| qwen3:4b | 359d7dd4bcda | 2.5 GB |
| havenbridge-qwen3:4b | 321603bdbbd1 | 2.5 GB |
| havenbridge-final-test:4b | ad86d3a9d0a0 | 2.5 GB |

The current AI incident reporting baseline uses `qwen2.5:3b`.

This model was selected following earlier experimentation with Qwen3, which encountered slow responses, reasoning overhead and report-generation inconsistencies.

Model selection remains subject to further performance and output-quality evaluation.

## 6. Docker Network Configuration

| Resource | Value |
|---|---|
| Network | n8n-lab_default |
| Subnet | 172.18.0.0/16 |
| Gateway | 172.18.0.1 |
| n8n container IP | 172.18.0.2 |
| n8n host endpoint | 127.0.0.1:5678 |
| Ollama endpoint | 127.0.0.1:11434 |
| Proxy endpoint | 172.18.0.1:11435 |

The n8n container cannot directly access the host's localhost-bound Ollama endpoint through its own loopback interface.

A dedicated TCP proxy was introduced to provide connectivity between the container and the host-based Ollama service.

## 7. Socat Proxy Configuration

The proxy is managed by the following systemd unit:

```text
/etc/systemd/system/havenbridge-ollama-proxy.service
```

The verified configuration is:

```ini
[Unit]
Description=HavenBridge n8n-to-Ollama TCP Proxy
Documentation=man:socat(1)
Wants=docker.service
After=docker.service network-online.target
RequiresMountsFor=/usr/bin

[Service]
Type=simple
ExecStartPre=/usr/bin/test -x /usr/bin/socat
ExecStartPre=/usr/bin/bash -c 'for i in {1..30}; do /usr/sbin/ip -4 -o addr show | /usr/bin/grep -q "172.18.0.1/16" && exit 0; sleep 2; done; exit 1'
ExecStart=/usr/bin/socat -d -d TCP-LISTEN:11435,bind=172.18.0.1,reuseaddr,fork TCP:127.0.0.1:11434
Restart=on-failure
RestartSec=5
NoNewPrivileges=true

[Install]
WantedBy=multi-user.target
```

## 8. ELI10 — systemd Configuration

| Directive | Explanation |
|---|---|
| Wants | Requests that another service be started |
| After | Defines service startup ordering |
| RequiresMountsFor | Establishes dependencies on required filesystem mounts |
| Type=simple | Runs the service as a foreground process |
| ExecStartPre | Performs checks before starting the service |
| ExecStart | Defines the main service command |
| Restart=on-failure | Restarts the service following qualifying failures |
| RestartSec=5 | Waits five seconds before restarting |
| NoNewPrivileges=true | Prevents the process from gaining additional privileges through execution |
| WantedBy | Defines the target used when enabling the service |

The first startup check verifies that Socat exists and is executable.

The second startup check waits for the expected Docker bridge IP address to become available, with a bounded waiting period.

## 9. ELI10 — Socat Configuration

| Option | Explanation |
|---|---|
| -d -d | Enables additional diagnostic logging |
| TCP-LISTEN:11435 | Listens for incoming TCP connections on port 11435 |
| bind=172.18.0.1 | Binds the listener to the specified local IP address |
| reuseaddr | Allows supported reuse of the local socket address |
| fork | Handles incoming connections using child processes |
| TCP:127.0.0.1:11434 | Forwards connections to the local Ollama API |

Socat acts as a network bridge between the n8n container and Ollama.

It forwards TCP connections but does not provide application-level authentication or authorization.

## 10. Proxy Availability Incident

During earlier testing, Ollama remained operational following a host restart, but the dedicated proxy service was inactive and disabled.

This prevented the n8n container from accessing the local Ollama API.

The proxy was subsequently enabled and started using:

```bash
sudo systemctl enable --now havenbridge-ollama-proxy.service
```

This command changes service state and boot-time configuration.

Connectivity was restored and subsequently verified.

A controlled reboot test following this change remains outstanding.

## 11. Read-Only Infrastructure Verification

The following commands were used to collect current operational evidence.

### Ollama and installed models

```bash
ollama --version
ollama list
```

### Service health

```bash
systemctl is-active snap.ollama.listener.service
systemctl is-enabled snap.ollama.listener.service

systemctl is-active havenbridge-ollama-proxy.service
systemctl is-enabled havenbridge-ollama-proxy.service
```

### Proxy configuration

```bash
systemctl cat havenbridge-ollama-proxy.service
```

### Listening ports

```bash
ss -lnt | grep -E ':(5678|11434|11435)[[:space:]]'
```

### Container health

```bash
docker ps --filter name=n8n-lab \
  --format 'table {{.Names}}\t{{.Image}}\t{{.Status}}\t{{.Ports}}'
```

### Docker networking

```bash
docker network inspect n8n-lab_default \
  --format '{{json .IPAM.Config}}'

docker inspect n8n-lab \
  --format '{{range .NetworkSettings.Networks}}{{.IPAddress}}{{end}}'
```

## 12. API Connectivity Tests

### Test 1 — Direct Ollama API

```bash
curl --fail --silent --show-error \
  --max-time 10 \
  http://127.0.0.1:11434/api/version
```

Verified response:

```json
{"version":"0.40.2"}
```

Result: PASS.

### Test 2 — Ollama Proxy API

```bash
curl --fail --silent --show-error \
  --max-time 10 \
  http://172.18.0.1:11435/api/version
```

Verified response:

```json
{"version":"0.40.2"}
```

Result: PASS.

### Test 3 — n8n Container to Ollama

```bash
docker exec n8n-lab node -e '
  fetch("http://172.18.0.1:11435/api/version", {
    signal: AbortSignal.timeout(10000)
  })
    .then(response => {
      if (!response.ok) {
        throw new Error("HTTP " + response.status);
      }
      return response.json();
    })
    .then(data => console.log(JSON.stringify(data)))
    .catch(error => {
      console.error(error.message);
      process.exit(1);
    });
'
```

Verified response:

```json
{"version":"0.40.2"}
```

Result: PASS.

All three connectivity tests passed on November 29, 2026.

## 13. Verified Operational Results

| Verification | Result |
|---|---|
| Ollama service | Active |
| Ollama startup configuration | Enabled |
| Proxy service | Active |
| Proxy startup configuration | Enabled |
| n8n container | Running for three days at verification time |
| Docker network | Expected subnet and gateway verified |
| Container IP | Expected address verified |
| Direct Ollama API | PASS |
| Proxy API | PASS |
| Container-to-Ollama API | PASS |

The verified listening addresses were:

```text
127.0.0.1:5678
127.0.0.1:11434
172.18.0.1:11435
```

## 14. ELI10 — Linux and Networking Commands

| Command or option | Explanation |
|---|---|
| ollama list | Lists locally installed AI models |
| systemctl is-active | Checks current service availability |
| systemctl is-enabled | Checks service enablement |
| systemctl cat | Displays service configuration and overrides |
| ss -lnt | Displays listening TCP sockets using numeric addresses |
| docker ps | Lists running containers |
| docker inspect | Displays container metadata |
| docker network inspect | Displays Docker network configuration |
| docker exec | Executes a command inside a running container |
| curl --fail | Returns an error for qualifying HTTP error responses |
| curl --silent | Suppresses progress output |
| curl --show-error | Displays errors even in silent mode |
| curl --max-time | Limits the total request duration |
| node -e | Executes JavaScript from the command line |
| fetch | Sends an HTTP request |
| AbortSignal.timeout | Establishes a request timeout in milliseconds |

## 15. Troubleshooting Methodology

If n8n cannot connect to Ollama, investigate each layer independently:

1. Verify the Ollama service.
2. Verify the direct Ollama API.
3. Verify the Socat proxy service.
4. Verify the proxy listening address.
5. Verify Docker networking.
6. Verify the proxy API.
7. Test connectivity from inside the n8n container.
8. Review the n8n Ollama credential configuration.
9. Test model inference separately.

This layered troubleshooting approach helps distinguish service, networking, proxy, application configuration and model-generation problems.

## 16. Security Controls

The following controls were observed in the current configuration:

- n8n HTTP access is bound to localhost.
- Ollama is bound to localhost.
- The Socat proxy is bound to the Docker bridge IP address.
- The proxy does not listen on all host interfaces.
- The systemd service includes NoNewPrivileges.
- Local model inference does not require sending incident prompts to an external LLM API.

Binding to a specific address reduces exposure but does not independently establish network isolation.

Firewall rules and access from other containers or routed networks require separate verification.

## 17. Known Limitations and Outstanding Tests

The following items remain outstanding:

- Controlled reboot and automatic service recovery validation.
- Proxy firewall and network access-control verification.
- Review of service execution privileges.
- Evaluation of explicit Ollama service dependencies.
- Application-level authentication requirements.
- Model inference performance benchmarking.
- AI report accuracy and hallucination testing.
- Resource utilization during concurrent inference requests.

Successful API version retrieval confirms connectivity but does not independently validate model inference or report accuracy.

## 18. Lessons Learned

Container localhost and host localhost are different network contexts.

Service availability and service enablement are separate operational checks.

A healthy backend service does not guarantee that a dependent application can reach it.

Testing each network layer independently simplifies troubleshooting.

Local AI inference reduces reliance on external LLM services but still requires infrastructure security, monitoring and lifecycle management.

## 19. Stage 5 Conclusion

The local Ollama integration is operational at the API connectivity level.

The Ollama service, Socat proxy, Docker network and n8n container connectivity were verified successfully.

The current incident reporting baseline uses Qwen 2.5:3b for local AI report generation.

Additional security hardening, reboot validation and inference performance testing remain outstanding.

No automated Kubernetes remediation was performed.

**Next:** Stage 6 — AI Report Generation.

---

## Supplementary Historical Evidence

The historical screenshot records a connection-refused
failure between n8n and Ollama.

Subsequent infrastructure checks confirmed connectivity
through the dedicated TCP proxy on syrus.

The screenshot represents historical failure evidence,
not the current service state.

### Screenshot Evidence

![Historical Ollama connection failure](assets/stage-05/ollama-connection-refused.png)

*Historical Ollama connection failure.*
