# Nginx

Quadlet-managed nginx reverse proxy role with structured HTTP and stream site rendering.


## Entry Points

- `main`
  - configures nginx and applies the desired service state
- `configure`
  - creates nginx infrastructure and renders the base config and Quadlet unit without starting the service
- `service`
  - applies pending config changes and the desired systemd service state
- `http_site`
  - renders HTTP sites and related snippets
- `stream_site`
  - renders stream proxy definitions and related snippets


## Core Behavior

- mounts `nginx.conf` plus managed config subdirectories into `/etc/nginx`
- mounts the static-site tree `nginx_sites_dir` read-only at `nginx_sites_container_dir` (default `/usr/local/share/html`); this is the role's only static-site content mount
- creates the shared site directory but does not populate it
- can consume certbot-managed certificates directly from the mounted Let's Encrypt tree
- can serve the certbot HTTP-01 webroot from the global HTTP redirect server
- runs the container as the configured UID/GID and adds `NET_BIND_SERVICE` so
  nginx can still bind `80` and `443`
- owns the host cache directory with the configured container UID/GID so Nginx can write its temporary files
- reloads nginx for config-only changes and restarts it only when the Quadlet unit changes or `nginx_state` requests it


## Backend Addressing

Use fixed IP addresses for proxy backends on networks attached to nginx.
Apply this to site `upstream` values, location `proxy_pass` and `grpc_pass` values, and stream backend targets.
nginx-defined upstream group names and loopback destinations remain valid.
This lets nginx start before a backend process is listening without resolving its container name at configuration load.
The role renders backend addresses but does not allocate them; reserve each address outside the network's dynamic IP range.
If an address changes, update the nginx target and redeploy the config.


## Important Variables

- `nginx_base_dir`
- `nginx_sites_dir`
- `nginx_sites_container_dir`
- `nginx_image_repo`
- `nginx_image_ref`
- `nginx_memory`
- `nginx_service_name`
- `nginx_state`
- `nginx_enabled`
- `nginx_quadlet_unit_dir`
- `nginx_container_uid`
- `nginx_container_gid`
- `nginx_networks`
- `nginx_network_aliases`
- `nginx_http_sites`
- `nginx_http_snippets`
- `nginx_include_snippets`
- `nginx_stream_sites`
- `nginx_stream_snippets`
- `nginx_http_site_hsts_default`
- `nginx_http_site_autoindex_default`
- `nginx_global_https_redirect`
- `nginx_global_https_redirect_http_port`
- `nginx_mount_letsencrypt`
- `nginx_letsencrypt_dir`
- `nginx_certbot_http_01_enabled`
- `nginx_certbot_http_01_webroot`
- `nginx_ssl_stapling_enabled`
- `nginx_ssl_stapling_resolver`
- `nginx_limit_req_zones`
- `nginx_limit_conn_zones`
- `nginx_http_site_use_default_limits`
- `nginx_http_site_default_limit_req`
- `nginx_http_site_default_limit_conn`
- `nginx_global_https_redirect_limit_req`
- `nginx_global_https_redirect_limit_conn`


## Quadlet Behavior

The role renders its own native `.container` unit and does not route nginx
through the generic `quadlet` role. Network units are not created by this role;
create them explicitly in the site playbook and pass the desired attachments
through `nginx_networks`.

The container name, restart policy, systemd timeouts, health check, published
ports, environment, hardening settings, and `NET_BIND_SERVICE` capability are
intentionally fixed by the role until the deployment needs a concrete reason to
expose them.

`nginx_memory` is rendered as Quadlet `Memory=` in the `[Container]` section
only when set.


## HTTP Site Behavior

- the role mounts the whole `nginx_sites_dir` at `nginx_sites_container_dir` read-only with SELinux relabeling; by default the host directory is `{{ nginx_base_dir }}/sites` and the container directory is `/usr/local/share/html`
- this volume mount does not create an nginx server or assign a site root; put each site's files in a user-defined subdirectory under `nginx_sites_dir` and set `root` to the matching child under `nginx_sites_container_dir`, such as `/usr/local/share/html/example.com`
- do not set a site's `root` to the shared mount directory itself; use a child directory for every static site
- the role creates the shared `nginx_sites_dir`, but the importing playbook or taskbook must create and populate each site subdirectory; ensure directories are traversable and files readable by the nginx container UID
- `autoindex` is explicitly rendered per site and defaults to `off`; set `nginx_http_site_autoindex_default` to change the default or `autoindex` on one site
- `tls_certificate_name` derives `fullchain.pem`, `privkey.pem`, and `chain.pem` paths under `/etc/letsencrypt/live/<name>/`; alternatively, set `tls_certificate` and `tls_certificate_key` directly, with an optional trusted chain path
- set `listen_https_proxy_protocol: true` on an HTTPS site when it receives traffic from a local stream proxy that sends PROXY protocol; Nginx restores the client address and port for logs and forwarded headers
- `nginx_http_https_proxy_protocol_trusted_addresses` lists the proxy addresses allowed to supply PROXY headers and defaults to `127.0.0.1`
- sites using PROXY protocol must use HTTPS-only server blocks; their `X-Forwarded-Port` and `grpc_set_headers` default use the original destination port from the PROXY header
- for NGINX-generated redirects behind a stream proxy, use `absolute_redirect off;` in the affected location's `extra_config` to keep redirects relative and avoid exposing the internal listener port
- per-site `hsts: true` enables HSTS using `nginx_http_site_hsts_header_value`
- by default, HTTP sites inherit server-level request-rate and connection limits from `nginx_http_site_default_limit_req` and `nginx_http_site_default_limit_conn`
- set `use_default_limits: false` on a site to opt out, or define `limit_req` / `limit_conn` explicitly per site
- the global HTTP redirect server uses `nginx_global_https_redirect_limit_req` and `nginx_global_https_redirect_limit_conn`, which default to the same baseline as normal HTTP sites
- server-level `limit_req` entries support:
  - `zone`
  - optional `burst`
  - optional `delay`
  - optional `nodelay`
- server-level `limit_conn` entries support:
  - `zone`
  - `count`
- per-location proxy controls support:
  - `proxy_buffering`
  - `proxy_request_buffering`
  - `proxy_send_timeout`
  - `proxy_read_timeout`
  - `gzip_off`
- per-location gRPC controls support:
  - `grpc_pass`
  - optional `grpc_set_headers`
  - optional `grpc_connect_timeout`
  - optional `grpc_send_timeout`
  - optional `grpc_read_timeout`
- per-location `limit_req` and `limit_conn` use the same option shapes as the server-level directives above
- `locations` can express nginx modifiers in `path` and raw directives in `extra_config`, including exact matches, redirects, `try_files`, and 404 fallbacks


## Default Limit Baseline

By default, the role renders global zones and applies them to HTTP sites:

- request rate zone `perip_req`
  - key: `$binary_remote_addr`
  - size: `10m`
  - rate: `15r/s`
- connection zone `perip_conn`
  - key: `$binary_remote_addr`
  - size: `10m`
- default per-site request limiting:
  - `limit_req zone=perip_req burst=30`
- default per-site connection limiting:
  - `limit_conn perip_conn 20`

These are conservative ingress-hardening defaults for authenticated services, not a substitute for application authentication or a WAF.


## Global Limit Configuration

The following variables control the `http`-scope limit configuration rendered into `nginx.conf`, they closely mirror the nginx [http_limit_req](https://nginx.org/en/docs/http/ngx_http_limit_req_module.html) and [http_limit_conn](https://nginx.org/en/docs/http/ngx_http_limit_conn_module.html) modules:

- `nginx_limit_req_status`
  - HTTP status returned when a request rate limit is exceeded
- `nginx_limit_req_log_level`
  - log level used when request rate limiting triggers
- `nginx_limit_req_zones`
  - list of request-rate zone objects with:
    - `name`
    - `key`
    - `size`
    - `rate`
    - optional `sync`
- `nginx_limit_conn_status`
  - HTTP status returned when a connection limit is exceeded
- `nginx_limit_conn_log_level`
  - log level used when connection limiting triggers
- `nginx_limit_conn_zones`
  - list of connection-limit zone objects with:
    - `name`
    - `key`
    - `size`

These zones are then referenced by the server-level and location-level `limit_req` and `limit_conn` directives documented above.


## Notes

- when `nginx_global_https_redirect` is enabled and `nginx_certbot_http_01_enabled` is true, the global HTTP redirect server serves the certbot HTTP-01 challenge path before redirecting other requests
- this role does not install Podman or prepare the Quadlet unit directory; apply
  the `podman` role first
