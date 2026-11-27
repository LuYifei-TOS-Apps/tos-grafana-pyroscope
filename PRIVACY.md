# Grafana Pyroscope on TOS privacy policy

The NAS administrator controls profile ingestion, queries and storage. Profiles can contain function names, call stacks, timing and resource-usage samples, and attributes added by instrumented applications. Avoid adding credentials or personal identifiers as profile labels.

The default API uses NAS loopback, stores profile data in local Docker volumes and disables anonymous usage statistics. Any configured proxy, Grafana instance or profiling client may retain data based on its own settings.

The NAS administrator decides who can access stored profiles and how long to retain them. Installation and updates may contact the TOS platform, GitHub Releases and Docker Hub.
