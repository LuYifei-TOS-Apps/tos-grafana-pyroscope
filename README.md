# Grafana Pyroscope on TOS

Grafana Pyroscope stores continuous application profiles and exposes an API for querying them. The package runs the upstream 2.4.4 image in standalone mode on x86-64 and ARM64 as UID and GID 10001.

On the NAS, use `http://127.0.0.1:19523` with profiling clients that can reach NAS loopback. Check readiness at `/ready`. The included self-profiling can be queried through the API. A separate Grafana instance can be configured to visualize data.

The package stores data in local Docker volumes and disables the upstream anonymous usage statistics. When connecting clients beyond the NAS, configure a trusted route with authentication and TLS for profile traffic.

[Pyroscope setup](https://grafana.com/docs/pyroscope/latest/get-started/) · [Privacy policy](PRIVACY.md)
