# Monitoring notes

## Architecture
Spring Boot Actuator exposes health and metrics. Micrometer formats them for Prometheus at `/actuator/prometheus`. Prometheus (Docker) scrapes the application every 5 seconds through `host.docker.internal:8080` and stores the time series. Grafana (Docker) queries Prometheus at `http://prometheus:9090` and displays the dashboard.

## Selected metrics
- `jvm_memory_used_bytes`: memory used by the JVM, per memory area.
- `process_cpu_usage`: CPU usage of the application process.
- `sum(rate(http_server_requests_seconds_count[1m]))`: HTTP requests per second.
- `jvm_threads_live_threads`: number of live threads.

## Issue resolved
`docker run hello-world` failed with "failed to connect to the docker API ... dockerDesktopLinuxEngine". The Docker command was installed but the engine was not running. Fix: start Docker Desktop and wait for "Engine running", then retry.

Another point handled in advance: Spring Security protects every route by default, so Prometheus would have received 401 on `/actuator/prometheus`. I added `.requestMatchers("/actuator/health", "/actuator/prometheus").permitAll()` before the other rules in `SecurityConfig`.

## Dashboard
![Prometheus target UP](screenshots/prometheus-targets.png)
![Grafana dashboard](screenshots/grafana-dashboard.png)