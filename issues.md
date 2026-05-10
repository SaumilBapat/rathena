# Pre-Deployment Issues Review

Generated from a local read-only review plus parallel subagent review. No code fixes have been applied yet.

## Critical / High

### 1. Forged RODEX mail packet can read beyond the received packet

- Evidence: `src/map/clif.cpp:16831-16871`
- What happens: `clif_parse_Mail_send()` accepts a packet as long as the declared length is at least `0x3e`, then trusts `titleLength` and `textLength` when reading title/body data.
- Why it matters: an authenticated client that has started mail writing can send a small packet with a huge `titleLength`, making the map-server read far beyond the packet buffer. This can crash the server or copy unintended memory into mail fields.
- Fix direction: validate `length >= fixed_header + titleLength + textLength` before reading either string. Cap both declared and copied lengths.

### 2. Web API exposes unauthenticated load endpoints and binds publicly by default

- Evidence: `src/web/web.cpp:288-290`, `conf/web_athena.conf:7-13`, `src/web/charconfig_controller.cpp:92-107`, `src/web/userconfig_controller.cpp:90-105`, `src/web/merchantstore_controller.cpp:97-110`
- What happens: the web-server defaults to `0.0.0.0:8888`, and several `load` handlers have their auth checks commented out.
- Why it matters: if `web-server` is started on a public host, callers can query or create config rows by account/world identifiers without an `AuthToken`.
- Fix direction: require `isAuthorized()` on load endpoints, validate required fields before `stoi`, and bind web-server to localhost or a private interface unless it is behind a trusted proxy.

### 3. Default inter-server credentials are live and network accepted

- Evidence: `conf/char_athena.conf:7-9`, `conf/map_athena.conf:12-14`, `sql-files/main.sql:796-799`, `src/login/loginclif.cpp:397-429`, `src/char/char_clif.cpp:786-813`
- What happens: the seeded server account is `s1` / `p1`, and char/map server registration accepts these credentials over the network.
- Why it matters: if login/char inter-server ports are reachable and defaults remain, a fake char/map server can gain trusted server status.
- Fix direction: rotate the server account in SQL and import configs before deployment, firewall inter-server ports, and consider stronger server-to-server authentication.

### 4. PIN max-try does not actually stop further attempts

- Evidence: `conf/char_athena.conf:224-226`, `src/char/char.cpp:2127-2136`, `src/char/char_clif.cpp:1655-1668`
- What happens: wrong PIN attempts increment `sd.pincode_try`, but reaching `pincode_maxtry` only notifies login. The char session remains open and PIN ACK packets are still accepted.
- Why it matters: a valid account session can continue brute-forcing a 4-digit PIN beyond the configured max.
- Fix direction: after max tries, close the char session or mark it locked so further PIN packets are rejected.

### 5. YAML import load failures do not fail the parent database load

- Evidence: `src/common/database.cpp:92-145`, `src/common/database.cpp:224`, `db/item_db.yml:91-97`
- What happens: `YamlDatabase::load()` returns `false` for missing or invalid YAML, but `parseImports()` ignores the return value from imported files.
- Why it matters: top-level DB files can appear to load successfully while important mode-specific imports are missing, corrupt, or empty.
- Fix direction: propagate import load failures and fail startup/reload when required imports fail.

### 6. Docker compose exposes MariaDB with known credentials

- Evidence: `tools/docker/docker-compose.yml:7-16`
- What happens: compose publishes `3306:3306` and sets root/app passwords to `ragnarok`.
- Why it matters: using this compose file on a reachable host exposes the game DB with public default credentials.
- Fix direction: remove the host port mapping, use secrets or environment-specific passwords, and treat the current compose file as local-dev only.

### 7. Clean Docker first start can race because servers do not wait for the builder

- Evidence: `tools/docker/docker-compose.yml:18-39`, `tools/docker/docker-compose.yml:53-54`
- What happens: `login`, `char`, and `map` containers run binaries from the mounted repo, but they only depend on `db`, not the `builder`.
- Why it matters: on a clean checkout, server containers can start before `login-server`, `char-server`, or `map-server` exist.
- Fix direction: build binaries into the image or make runtime services depend on a successful build artifact.

## Medium

### 8. Account passwords default to plaintext storage

- Evidence: `conf/login_athena.conf:116-118`, `src/login/login.cpp:444-446`, `sql-files/main.sql:770-774`
- What happens: default config stores and compares plaintext passwords. The optional MD5 mode is also legacy and unsalted.
- Why it matters: database disclosure exposes reusable player passwords.
- Fix direction: do not deploy with plaintext password storage. Prefer a modern password hashing strategy or a hardened external auth layer.

### 9. Login/char/map auth tickets ignore source IP

- Evidence: `src/login/login.cpp:136-147`, `src/login/loginchrif.cpp:84-92`, `src/char/char_mapif.cpp:1049-1056`
- What happens: auth nodes store IP addresses, but the IP checks are commented out during login-to-char and char-to-map validation.
- Why it matters: a leaked auth tuple can be replayed from another IP during the auth window.
- Fix direction: re-enable or replace IP binding where compatible, and keep auth traffic off untrusted networks.

### 10. Malformed NPC string input can read stale/out-of-packet bytes

- Evidence: `src/map/packets.hpp:1844-1848`, `src/map/clif.cpp:13382-13398`
- What happens: `clif_parse_NpcStringInput()` subtracts `sizeof(*p)` from `packetSize` without first ensuring `packetSize >= sizeof(*p)`.
- Why it matters: a logged-in client can send a too-short variable packet, causing the handler to read fields/string bytes outside the actual packet.
- Fix direction: reject packets shorter than the fixed header before reading `GID` or `value`.

### 11. Partial TCP packets are disconnected instead of buffered

- Evidence: `src/map/clif.cpp:25747-25769`
- What happens: if a known packet header arrives before the full packet body, map parsing logs a length mismatch and sets EOF.
- Why it matters: TCP segmentation is normal; legitimate clients behind proxies or slow links can be disconnected, and attackers can generate cheap noisy disconnects.
- Fix direction: return “need more data” for incomplete valid packets instead of closing.

### 12. Unix outbound server connections ignore the configured timeout

- Evidence: `src/common/socket.cpp:691-700`
- What happens: non-Windows `make_connection()` performs blocking `connect()` and only sets nonblocking mode afterward.
- Why it matters: bad routing or a blackholed `char_ip` can hang startup/reconnect for the OS TCP timeout instead of the configured timeout.
- Fix direction: set nonblocking before `connect()` and use `select`/`poll` timeout on Unix too.

### 13. Web emblem config parser ignores `emblem_transparency_limit`

- Evidence: `conf/inter_athena.conf:19-22`, `src/web/web.cpp:213-216`, `src/web/web.cpp:297-298`, `src/web/emblem_controller.cpp:205-214`
- What happens: web inter-config parsing checks `emblem_transparency_limit` twice and writes into `emblem_woe_change`; the actual transparency limit remains at the default `100`.
- Why it matters: the web emblem upload path can skip the transparency restriction that map-server enforces.
- Fix direction: parse `emblem_woe_change` and `emblem_transparency_limit` into the correct fields.

### 14. Web auth token collision retry loop never increments its counter

- Evidence: `src/login/account.cpp:676-690`
- What happens: `i` is initialized to `0`, but never incremented inside the duplicate-token retry loop.
- Why it matters: a repeated duplicate-key error can spin forever instead of stopping after `MAX_RETRIES`.
- Fix direction: increment the retry counter and make duplicate handling bounded.

### 15. Map-to-char packet count fields can drive out-of-packet reads

- Evidence: `src/char/char_mapif.cpp:517-528`, `src/char/char_mapif.cpp:955`, `src/char/char_mapif.cpp:1349`
- What happens: some map-interface handlers trust count fields after only checking the declared packet length exists.
- Why it matters: a compromised or rogue authenticated map-server can make char-server read past the received packet and build oversized SQL buffers.
- Fix direction: validate `packet_len >= fixed_header + count * entry_size` before looping.

### 16. Duplicated point shops lose the last character of the point variable

- Evidence: `src/map/npc.cpp:4203-4205`, `src/map/npc.cpp:4610-4614`, `src/common/strlib.cpp:249-254`
- What happens: duplicate point shop copy uses `strlen(...)` instead of `strlen(...) + 1` with `safestrncpy`.
- Why it matters: a duplicated point shop using `#CASHPOINTS` can become `#CASHPOINT`, causing purchases to read/update the wrong variable.
- Fix direction: copy with room for the null terminator, matching the original pointshop parser.

### 17. `athena-start` restart/watch behavior is unreliable

- Evidence: `athena-start:57-85`, `athena-start:88-103`, `athena-start:199-203`
- What happens: `restart()` removes `$1_fifo` instead of each server FIFO, and `watch` documents `-1` as infinite restarts even though the comparison breaks after the first restart.
- Why it matters: deployment supervision can leave stale FIFOs or stop watching when operators expect infinite restart.
- Fix direction: use `${i}_fifo` in restart cleanup and handle `-1` as a special unlimited value.

### 18. Docker advertises loopback char/map IPs

- Evidence: `tools/docker/asset/char_conf.txt:1-2`, `tools/docker/asset/map_conf.txt:1-2`, `tools/docker/docker-compose.yml:59-79`
- What happens: Docker config advertises `127.0.0.1` for char/map server IPs.
- Why it matters: remote players can receive loopback addresses after login or character select and fail to connect.
- Fix direction: set advertised IPs/hostnames to values reachable by clients.

### 19. NPC CI helper mutates production-loaded custom NPC config

- Evidence: `tools/ci/npc.sh:3-12`, `npc/re/scripts_main.conf:47-49`, `npc/test/infinite_warp.txt:1-19`
- What happens: the CI helper appends custom and test NPCs directly to `npc/scripts_custom.conf`, which normal startup imports.
- Why it matters: running validation in a deployment checkout can permanently enable test NPCs and duplicate entries.
- Fix direction: write CI-generated script lists to a temp file or restore the custom config after validation.

### 20. Install/config helper shells out with unescaped DB parameters

- Evidence: `tools/rA_Common.pm:88-100`
- What happens: `CheckAndLoadSQL()` builds a shell command with DB user, password, host, database, and file path as one interpolated string.
- Why it matters: special characters in config values can break setup, and malicious values can become shell injection if the helper is run with elevated privileges.
- Fix direction: use list-form `system()` or DBI loading APIs instead of shell interpolation.

## Validation Notes

- `cmake -S . -B /tmp/rathena-cmake-check -DCMAKE_BUILD_TYPE=Release` failed on this machine because system MySQL client headers/libraries were not found. No full compile was run.
- `shellcheck athena-start install.sh function.sh tools/ci/*.sh tools/docker/builder.sh` reported multiple script issues; the deployment-relevant ones are captured above.
- Subagent validation reported YAML syntax was OK for 189 YAML files and enabled renewal/pre-renewal NPC config paths had no missing script files.
