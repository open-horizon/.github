# Security Policy

## CRA Stewardship

This project is supported under the Linux Foundation CRA stewardship framework, as described at [https://www.linuxfoundation.org/security](https://www.linuxfoundation.org/security). Security vulnerabilities should be reported through the mechanisms described below, which we will coordinate with our CRA steward. For actively exploited vulnerabilities and severe incidents that may require CRA escalation, please use the project’s emergency security reporting mechanisms as appropriate.

## Reporting a Vulnerability

Please report any potential security issues to `<open-horizon-security@lists.lfedge.org>`. This will notify the core project team who will respond accordingly.

## CVE History

- On November 1 2022, the OpenSSL community released [OpenSSL 3.0.7](https://www.openssl.org/news/openssl-3.0-notes.html) which detailed two vulnerability alerts; [CVE-2022-3786](https://www.openssl.org/news/vulnerabilities.html#CVE-2022-3786) and [CVE-2022-3602](https://www.openssl.org/news/vulnerabilities.html#CVE-2022-3602). Both high severity CVE alerts related to x.509 certificate verification buffer overruns.
  - Open Horizon is not affected by these CVE security alerts
    - Open Horizon uses TLS encryption in the anax / exchange / css / vault / SDO components via the **Go** [crypto/tls](https://pkg.go.dev/crypto/tls) library.
    - Several Open Horizon components use the OpenSSL 1.x command line utilities to generate x.509 certificates / keys within containers and for testing.
    - Only the Open Horizon Exchange UBI9 based container includes the OpenSSL 3.0.x package to generate x.509 certificates. This usage is not affected by the CVE alerts resolved by OpenSSL 3.0.7
    - In the abundance of caution, the Exchange UBI9 container with the recently released OpenSSL 3.0.7 package will be rebuilt.  That work is being tracked by [Exchange API Issue #650](https://github.com/open-horizon/exchange-api/issues/650)

### Exchange API dependency vulnerabilities remediated

The [Exchange API](https://github.com/open-horizon/exchange-api) tracks third-party dependency vulnerabilities with [Dependabot](https://github.com/open-horizon/exchange-api/security/dependabot?q=is%3Aclosed). All 35 alerts closed to date were resolved by upgrading the affected library in `build.sbt`. None were dismissed. A dash means Dependabot did not report a patched version.

| Severity | Count |
|----------|-------|
| Critical | 2 |
| High | 14 |
| Medium | 11 |
| Low | 8 |

**Closed in 2025**

| Advisory | Severity | Package | Patched in | Closed | Summary |
|----------|----------|---------|------------|--------|---------|
| [CVE-2024-12798](https://github.com/advisories/GHSA-pr98-23f8-jwxv) | Medium | `ch.qos.logback:logback-core` | 1.5.13 | 2025-06-10 | QOS.CH logback-core Expression Language Injection vulnerability |
| [CVE-2023-2976](https://github.com/advisories/GHSA-7g45-4rm6-3mm3) | Medium | `com.google.guava:guava` | 32.0.0-android | 2025-06-10 | Guava vulnerable to insecure use of temporary directory |
| [CVE-2024-12801](https://github.com/advisories/GHSA-6v67-2wr5-gvf4) | Low | `ch.qos.logback:logback-core` | 1.5.13 | 2025-06-10 | QOS.CH logback-core Server-Side Request Forgery vulnerability |
| [CVE-2020-8908](https://github.com/advisories/GHSA-5mg8-w23w-74h3) | Low | `com.google.guava:guava` | 32.0.0-android | 2025-06-10 | Information Disclosure in Guava |
| [CVE-2025-49146](https://github.com/advisories/GHSA-hq9p-pm7w-8p54) | High | `org.postgresql:postgresql` | 42.7.7 | 2025-06-13 | pgjdbc Client Allows Fallback to Insecure Authentication Despite channelBinding=require Configuration |

**Closed in 2026**

| Advisory | Severity | Package | Patched in | Closed | Summary |
|----------|----------|---------|------------|--------|---------|
| [CVE-2025-14813](https://github.com/advisories/GHSA-574f-3g2m-x479) | Critical | `org.bouncycastle:bcprov-jdk18on` | 1.84 | 2026-10-02 | Bouncy Castle for Java GOST 28147 CTR mode reuses keystream after 255 blocks |
| [CVE-2026-8763](https://github.com/advisories/GHSA-9pwp-9qqc-pr26) | Critical | `org.bouncycastle:bcprov-jdk18on` | 1.85 | 2026-10-02 | Bouncy Castle: Name Constraints bypass via trailing dot in rfc822Name and URI |
| [CVE-2026-68494](https://github.com/advisories/GHSA-r7wm-3cxj-wff9) | High | `com.fasterxml.jackson.core:jackson-core` | 2.21.4 | 2026-10-02 | jackson-core: Async parser maxNumberLength bypass via chunked digit accumulation (incomplete fix for GHSA-72hv-8253-57qq) |
| [CVE-2026-54512](https://github.com/advisories/GHSA-j3rv-43j4-c7qm) | High | `com.fasterxml.jackson.core:jackson-databind` | 2.21.4 | 2026-10-02 | jackson-databind has a PolymorphicTypeValidator bypass via generic type parameters that allows arbitrary class instantiation |
| [CVE-2026-54513](https://github.com/advisories/GHSA-rmj7-2vxq-3g9f) | High | `com.fasterxml.jackson.core:jackson-databind` | 2.21.4 | 2026-10-02 | jackson-databind has an array subtype allowlist bypass in BasicPolymorphicTypeValidator (allowIfSubTypeIsArray) |
| [CVE-2026-68497](https://github.com/advisories/GHSA-q4xh-88c3-wmh7) | High | `com.fasterxml.jackson.core:jackson-databind` | 2.21.6 | 2026-10-02 | jackson-databind: Duration XMLGregorianCalendar Unbounded Number Parse DoS |
| [CVE-2026-13506](https://github.com/advisories/GHSA-qp49-qgx5-5m26) | High | `org.bouncycastle:bcprov-jdk18on` | 1.85 | 2026-10-02 | Bouncy Castle: Lazy ASN.1 sequence forcing resets nesting-depth guard |
| [CVE-2026-5598](https://github.com/advisories/GHSA-p93r-85wp-75v3) | High | `org.bouncycastle:bcprov-jdk18on` | 1.84 | 2026-10-02 | Bouncy Castle Has Covert Timing Channel Vulnerability |
| [CVE-2026-42198](https://github.com/advisories/GHSA-98qh-xjc8-98pq) | High | `org.postgresql:postgresql` | 42.7.11 | 2026-10-02 | pgjdbc: Unbounded PBKDF2 iterations in SCRAM authentication allows CPU exhaustion DoS |
| [CVE-2026-54291](https://github.com/advisories/GHSA-j92g-9f8w-j867) | High | `org.postgresql:postgresql` | 42.7.12 | 2026-10-02 | PostgreSQL JDBC Driver: Silent channel-binding authentication downgrade via unsupported certificate algorithms |
| [CVE-2026-41850](https://github.com/advisories/GHSA-r5w3-xv2f-j59q) | High | `org.springframework:spring-expression` | 7.0.8 | 2026-10-02 | Spring Framework Algorithmic Denial of Service via SpEL Expressions |
| [CVE-2026-18401](https://github.com/advisories/GHSA-72hv-8253-57qq) | Medium | `com.fasterxml.jackson.core:jackson-core` | 2.21.1 | 2026-10-02 | jackson-core: Number Length Constraint Bypass in Async Parser Leads to Potential DoS Condition |
| [CVE-2026-19032](https://github.com/advisories/GHSA-wjgm-6hv5-3cvf) | Medium | `com.fasterxml.jackson.core:jackson-databind` | 2.21.6 | 2026-10-02 | jackson-databind: Path Deserialization Missing Scheme Allowlist for FileSystemProvider Resolution |
| [CVE-2026-54514](https://github.com/advisories/GHSA-hgj6-7826-r7m5) | Medium | `com.fasterxml.jackson.core:jackson-databind` | 2.21.4 | 2026-10-02 | jackson-databind: InetSocketAddress deserialization triggers eager DNS resolution (SSRF) |
| [CVE-2026-54515](https://github.com/advisories/GHSA-5jmj-h7xm-6q6v) | Medium | `com.fasterxml.jackson.core:jackson-databind` | 2.21.5 | 2026-10-02 | jackson-databind has case-insensitive deserialization bypasses per-property @JsonIgnoreProperties |
| [CVE-2026-59888](https://github.com/advisories/GHSA-3pjw-73gf-8qr5) | Medium | `com.fasterxml.jackson.core:jackson-databind` | 2.21.4 | 2026-10-02 | jackson-databind: @JsonIgnore on a Record property is bypassed with a PropertyNamingStrategy |
| [CVE-2026-77310](https://github.com/advisories/GHSA-vvgp-rfg2-7rr6) | Medium | `com.fasterxml.jackson.core:jackson-databind` | 2.21.5 | 2026-10-02 | jackson-databind: Incomplete fix for CVE-2026-54514: eager DNS resolution (SSRF) still present in InetAddress deserialization |
| [CVE-2026-83557](https://github.com/advisories/GHSA-gx83-3vf8-gh7j) | Medium | `com.fasterxml.jackson.core:jackson-databind` | 2.21.6 | 2026-10-02 | jackson-databind: Comparable missing from DefaultBaseTypeLimitingValidator's unsafe base types (incomplete PolymorphicTypeValidator denylist) |
| [CVE-2025-48924](https://github.com/advisories/GHSA-j288-q9x7-2f5v) | Medium | `org.apache.commons:commons-lang3` | 3.18.0 | 2026-10-02 | Apache Commons Lang is vulnerable to Uncontrolled Recursion when processing long inputs |
| [CVE-2026-41851](https://github.com/advisories/GHSA-wxpp-56q6-5pcg) | Medium | `org.springframework:spring-expression` | 7.0.8 | 2026-10-02 | Spring Framework Denial of Service via Unbounded Cache in SpEL |
| [CVE-2026-10532](https://github.com/advisories/GHSA-jhq6-gfmj-v8fx) | Low | `ch.qos.logback:logback-core` | 1.5.34 | 2026-10-02 | Logback vulnerable to Object Injection through HardenedObjectInputStream modules |
| [CVE-2026-1225](https://github.com/advisories/GHSA-qqpg-mvqg-649v) | Low | `ch.qos.logback:logback-core` | 1.5.25 | 2026-10-02 | Logback allows an attacker to instantiate classes already present on the class path |
| [CVE-2026-9828](https://github.com/advisories/GHSA-p47f-322f-whfh) | Low | `ch.qos.logback:logback-core` | 1.5.33 | 2026-10-02 | QOS.CH Sarl logback logback-core has a deserialization of untrusted data vulnerability |
| [CVE-2026-22746](https://github.com/advisories/GHSA-vxf7-qj7q-83fh) | Low | `org.springframework.security:spring-security-core` | 7.0.5 | 2026-10-02 | Spring Security Vulnerable to User Attribute Enumeration when Using DaoAuthenticationProvider |
| [CVE-2026-41848](https://github.com/advisories/GHSA-659m-px2c-25wj) | Low | `org.springframework:spring-core` | 7.0.8 | 2026-10-02 | Spring Framework Denial of Service via AntPathMatcher |
| [CVE-2026-41852](https://github.com/advisories/GHSA-9f52-rjqv-25qv) | Low | `org.springframework:spring-expression` | 7.0.8 | 2026-10-02 | Spring Framework Arbitrary Method Invocation in SpEL Expressions |
| [CVE-2026-89407](https://github.com/advisories/GHSA-p6pp-m3f8-5c89) | High | `com.fasterxml.jackson.core:jackson-core` | 2.22.3 | 2026-10-19 | jackson-core: ReDoS: quadratic backtracking in NumberInput.PATTERN_FLOAT via looksLikeValidNumber() |
| [CVE-2026-89425](https://github.com/advisories/GHSA-7hhh-6rmp-j9qf) | High | `com.fasterxml.jackson.core:jackson-core` | 2.22.3 | 2026-10-19 | jackson-core: UTF8DataInputJsonParser._reportInvalidToken() missing maxErrorTokenLength limit -> unbounded StringBuilder growth (DoS) |
| [CVE-2026-91776](https://github.com/advisories/GHSA-wv8q-qhhj-9h54) | High | `com.fasterxml.jackson.core:jackson-databind` | 2.22.3 | 2026-10-19 | jackson-databind retains every unknown raw type ID |
| [CVE-2026-91777](https://github.com/advisories/GHSA-cxp5-3px4-pw24) | High | `com.fasterxml.jackson.core:jackson-databind` | 2.22.3 | 2026-10-19 | jackson-databind quadratic forward-reference completion |

### Anax dependency vulnerabilities remediated

The [Anax](https://github.com/open-horizon/anax) agent tracks third-party Go module vulnerabilities with [Dependabot](https://github.com/open-horizon/anax/security/dependabot?q=is%3Aclosed). All 58 distinct advisories closed to date were resolved by upgrading the affected module in `go.mod`. None were dismissed. Advisories that Dependabot raised against more than one manifest are listed once, with the earliest closed date. Advisories with no CVE ID are listed by their GitHub advisory ID. A dash means Dependabot did not report a patched version.

| Severity | Count |
|----------|-------|
| Critical | 8 |
| High | 15 |
| Medium | 30 |
| Low | 5 |

**Closed in 2022**

| Advisory | Severity | Module | Patched in | Closed | Summary |
|----------|----------|--------|------------|--------|---------|
| [CVE-2022-23648](https://github.com/advisories/GHSA-crp2-qrr5-8pq7) | High | `github.com/containerd/containerd` | 1.5.10 | 2022-03-18 | containerd CRI plugin: Insecure handling of image volumes |
| [GHSA-5j5w-g665-5m35](https://github.com/advisories/GHSA-5j5w-g665-5m35) | Low | `github.com/containerd/containerd` | 1.5.8 | 2022-05-05 | Ambiguous OCI manifest parsing |
| [GHSA-77vh-xpmg-72qh](https://github.com/advisories/GHSA-77vh-xpmg-72qh) | Low | `github.com/opencontainers/image-spec` | 1.0.2 | 2022-05-05 | Clarify `mediaType` handling |
| [CVE-2021-43816](https://github.com/advisories/GHSA-mvff-h3cj-wj9c) | High | `github.com/containerd/containerd` | 1.5.9 | 2022-05-06 | Unprivileged pod using `hostPath` can side-step active LSM when it is SELinux |
| [CVE-2021-43784](https://github.com/advisories/GHSA-v95c-p5hm-xq8f) | Medium | `github.com/opencontainers/runc` | 1.0.3 | 2022-05-06 | Overflow in netlink bytemsg length field allows attacker to override netlink-based container configuration in RunC |
| [CVE-2022-29162](https://github.com/advisories/GHSA-f3fp-gc8g-vw66) | Medium | `github.com/opencontainers/runc` | 1.1.2 | 2022-09-30 | Default inheritable capabilities for linux container should be empty |
| [CVE-2022-31030](https://github.com/advisories/GHSA-5ffw-gxpp-mxpf) | Medium | `github.com/containerd/containerd` | 1.6.6 | 2022-10-12 | containerd CRI plugin: Host memory exhaustion through ExecSync |
| [CVE-2022-23471](https://github.com/advisories/GHSA-2qjp-425j-52j9) | Medium | `github.com/containerd/containerd` | 1.6.12 | 2022-12-14 | containerd CRI stream server vulnerable to host memory exhaustion via terminal |

**Closed in 2023**

| Advisory | Severity | Module | Patched in | Closed | Summary |
|----------|----------|--------|------------|--------|---------|
| [CVE-2022-41723](https://github.com/advisories/GHSA-vvpx-j8f3-3w6h) | High | `golang.org/x/net` | 0.7.0 | 2023-03-07 | golang.org/x/net vulnerable to Uncontrolled Resource Consumption |
| [CVE-2023-25153](https://github.com/advisories/GHSA-259w-8hf6-59c2) | Medium | `github.com/containerd/containerd` | 1.6.18 | 2023-03-07 | OCI image importer memory exhaustion in github.com/containerd/containerd |
| [CVE-2023-25173](https://github.com/advisories/GHSA-hmfx-3pcx-653p) | Medium | `github.com/containerd/containerd` | 1.6.18 | 2023-03-07 | Supplementary groups are not set up properly in github.com/containerd/containerd |
| [CVE-2023-27561](https://github.com/advisories/GHSA-vpvm-3wq2-2wvm) | High | `github.com/opencontainers/runc` | 1.1.5 | 2023-05-22 | Opencontainers runc Incorrect Authorization vulnerability |
| [CVE-2023-28642](https://github.com/advisories/GHSA-g2j6-57v7-gm8c) | Medium | `github.com/opencontainers/runc` | 1.1.5 | 2023-05-22 | runc AppArmor bypass with symlinked /proc |
| [CVE-2023-25809](https://github.com/advisories/GHSA-m8cg-xc2p-r3fc) | Low | `github.com/opencontainers/runc` | 1.1.5 | 2023-05-22 | rootless: `/sys/fs/cgroup` is writable when cgroupns isn't unshared in runc |
| [CVE-2023-2253](https://github.com/advisories/GHSA-hqxw-f8mx-cpmw) | High | `github.com/docker/distribution` | 2.8.2-beta.1 | 2023-05-23 | distribution catalog API endpoint can lead to OOM via malicious user input |
| [CVE-2023-28840](https://github.com/advisories/GHSA-232p-vwff-86mp) | High | `github.com/docker/docker` | 20.10.24 | 2023-05-23 | Docker Swarm encrypted overlay network may be unauthenticated |
| [CVE-2023-28841](https://github.com/advisories/GHSA-33pg-m6jh-5237) | Medium | `github.com/docker/docker` | 20.10.24 | 2023-05-23 | Docker Swarm encrypted overlay network traffic may be unencrypted |
| [CVE-2023-28842](https://github.com/advisories/GHSA-6wrf-mxfj-pf5p) | Medium | `github.com/docker/docker` | 20.10.24 | 2023-05-23 | Docker Swarm encrypted overlay network with a single endpoint is unauthenticated |

**Closed in 2024**

| Advisory | Severity | Module | Patched in | Closed | Summary |
|----------|----------|--------|------------|--------|---------|
| [CVE-2024-21626](https://github.com/advisories/GHSA-xr7r-f8xq-vfvv) | High | `github.com/opencontainers/runc` | 1.1.12 | 2024-04-25 | runc vulnerable to container breakout through process.cwd trickery and leaked fds |
| [CVE-2023-39325](https://github.com/advisories/GHSA-4374-p667-p6c8) | High | `golang.org/x/net` | 0.17.0 | 2024-04-25 | HTTP/2 rapid reset can cause excessive work in net/http |
| [GHSA-7ww5-4wqc-m92c](https://github.com/advisories/GHSA-7ww5-4wqc-m92c) | Medium | `github.com/containerd/containerd` | 1.6.26 | 2024-04-25 | containerd allows RAPL to be accessible to a container |
| [CVE-2024-24557](https://github.com/advisories/GHSA-xw73-rw38-6vjc) | Medium | `github.com/docker/docker` | 24.0.9 | 2024-04-25 | Classic builder cache poisoning |
| [GHSA-jq35-85cj-fj4p](https://github.com/advisories/GHSA-jq35-85cj-fj4p) | Medium | `github.com/docker/docker` | 24.0.7 | 2024-04-25 | /sys/devices/virtual/powercap accessible by default to containers |
| [CVE-2023-3978](https://github.com/advisories/GHSA-2wrh-6pvc-2jm9) | Medium | `golang.org/x/net` | 0.13.0 | 2024-04-25 | Improper rendering of text nodes in golang.org/x/net/html |
| [CVE-2023-44487](https://github.com/advisories/GHSA-qppj-fm5r-hxr3) | Medium | `golang.org/x/net` | 0.17.0 | 2024-04-25 | HTTP/2 Stream Cancellation Attack |
| [CVE-2023-45288](https://github.com/advisories/GHSA-4v7x-pqxf-cx7m) | Medium | `golang.org/x/net` | 0.23.0 | 2024-05-24 | net/http, x/net/http2: close connections when receiving too many headers |
| [CVE-2024-24786](https://github.com/advisories/GHSA-8r3f-844c-mc37) | Medium | `google.golang.org/protobuf` | 1.33.0 | 2024-12-04 | Golang protojson.Unmarshal function infinite loop when unmarshaling certain forms of invalid JSON |

**Closed in 2025**

| Advisory | Severity | Module | Patched in | Closed | Summary |
|----------|----------|--------|------------|--------|---------|
| [CVE-2024-45337](https://github.com/advisories/GHSA-v778-237x-gjrc) | Critical | `golang.org/x/crypto` | 0.31.0 | 2025-01-06 | Misuse of ServerConfig.PublicKeyCallback may cause authorization bypass in golang.org/x/crypto |
| [CVE-2024-51744](https://github.com/advisories/GHSA-29wx-vh33-7x7r) | Low | `github.com/golang-jwt/jwt/v4` | 4.5.1 | 2025-01-08 | Bad documentation of error handling in ParseWithClaims can lead to potentially dangerous situations |
| [CVE-2024-45339](https://github.com/advisories/GHSA-6wxm-mpqj-6jpf) | Medium | `github.com/golang/glog` | 1.2.4 | 2025-02-28 | Insecure Temporary File usage in github.com/golang/glog |
| [CVE-2025-22870](https://github.com/advisories/GHSA-qxp5-gwg8-xv66) | Medium | `golang.org/x/net` | 0.36.0 | 2025-03-14 | HTTP Proxy bypass using IPv6 Zone IDs in golang.org/x/net |
| [CVE-2025-30204](https://github.com/advisories/GHSA-mh63-6h87-95cp) | High | `github.com/golang-jwt/jwt/v4` | 4.5.2 | 2025-03-26 | jwt-go allows excessive memory allocation during header parsing |
| [CVE-2025-22872](https://github.com/advisories/GHSA-vvgc-356p-c3xw) | Medium | `golang.org/x/net` | 0.38.0 | 2025-04-28 | golang.org/x/net vulnerable to Cross-site Scripting |
| [CVE-2024-40635](https://github.com/advisories/GHSA-265r-hfxg-fhmg) | Medium | `github.com/containerd/containerd` | 1.7.27 | 2025-05-28 | containerd has an integer overflow in User ID handling |
| [CVE-2025-54410](https://github.com/advisories/GHSA-4vq8-7jfc-9cvp) | Low | `github.com/docker/docker` | 28.0.0 | 2025-08-15 | Moby firewalld reload removes bridge network isolation |
| [CVE-2025-47914](https://github.com/advisories/GHSA-f6x5-jh6r-wrfv) | Medium | `golang.org/x/crypto` | 0.45.0 | 2025-11-20 | golang.org/x/crypto/ssh/agent vulnerable to panic if message is malformed due to out of bounds read |
| [CVE-2025-58181](https://github.com/advisories/GHSA-j5w8-q4qc-rx2x) | Medium | `golang.org/x/crypto` | 0.45.0 | 2025-11-20 | golang.org/x/crypto/ssh allows an attacker to cause unbounded memory consumption |

**Closed in 2026**

| Advisory | Severity | Module | Patched in | Closed | Summary |
|----------|----------|--------|------------|--------|---------|
| [CVE-2025-10543](https://github.com/advisories/GHSA-32fw-gq77-f2f2) | Medium | `github.com/eclipse/paho.mqtt.golang` | 1.5.1 | 2026-03-06 | Eclipse Paho Go MQTT may incorrectly encode strings if length exceeds 65535 bytes |
| [CVE-2026-39830](https://github.com/advisories/GHSA-vgwf-h737-ff37) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto: Invoking client can cause server deadlock on unexpected responses |
| [CVE-2026-39831](https://github.com/advisories/GHSA-89gr-r52h-f8rx) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto: FIDO/U2F security key physical presence check can be bypassed |
| [CVE-2026-39832](https://github.com/advisories/GHSA-f5wc-c3c7-36mc) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto doesn't drop invoking agent constraints when forwarding keys |
| [CVE-2026-39833](https://github.com/advisories/GHSA-jppx-rxg9-jmrx) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto doesn't enforce invoking key constraints |
| [CVE-2026-39834](https://github.com/advisories/GHSA-rm3j-f69w-wqmq) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto vulnerable to infinite loop on large channel writes |
| [CVE-2026-42508](https://github.com/advisories/GHSA-5cgq-3rg8-m6cv) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto vulnerable to auth bypass via unenforced @revoked status |
| [CVE-2026-46595](https://github.com/advisories/GHSA-x527-x647-q7gg) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto: Invoking VerifiedPublicKeyCallback permissions skip enforcement |
| [CVE-2025-15558](https://github.com/advisories/GHSA-p436-gjf2-799p) | High | `github.com/docker/cli` | 29.2.0 | 2026-09-11 | Docker CLI Plugins: Uncontrolled Search Path Element Leads to Local Privilege Escalation on Windows |
| [CVE-2026-39829](https://github.com/advisories/GHSA-w879-237q-wc7r) | High | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto: Invoking pathological RSA/DSA parameters may cause DoS |
| [CVE-2026-46597](https://github.com/advisories/GHSA-q4h4-gmj2-qvw2) | High | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto: Invoking byte arithmetic causes underflow and panic |
| [CVE-2026-39827](https://github.com/advisories/GHSA-qpw4-5x99-6vjp) | Medium | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto: Invoking memory leak when rejecting channels can lead to DoS |
| [CVE-2026-39828](https://github.com/advisories/GHSA-45gg-vh54-h5m9) | Medium | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto vulnerable to invoking bypass of certificate restrictions |
| [CVE-2026-39835](https://github.com/advisories/GHSA-78mq-xcr3-xm33) | Medium | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto is vulnerable to invoking server panic during CheckHostKey/Authenticate flow |
| [CVE-2026-46598](https://github.com/advisories/GHSA-9m57-25v3-79x9) | Medium | `golang.org/x/crypto` | 0.52.0 | 2026-09-11 | golang.org/x/crypto: Invoking pathological inputs can lead to client panic |
| [CVE-2026-25680](https://github.com/advisories/GHSA-5cv4-jp36-h3mw) | Medium | `golang.org/x/net` | 0.55.0 | 2026-09-11 | Go Net HTML parser is vulnerable to denial of service |
| [CVE-2026-17106](https://github.com/advisories/GHSA-hfg8-hc9c-6c3h) | High | `github.com/moby/go-archive` | 0.3.0 | 2026-09-14 | moby/go-archive: Crafted tar archive can write outside the extraction directory |
| [CVE-2026-41567](https://github.com/advisories/GHSA-x86f-5xw2-fm2r) | High | `github.com/docker/docker` | — | 2026-10-07 | Docker: `PUT /containers/{id}/archive` executes container binary on the host |
| [CVE-2026-42306](https://github.com/advisories/GHSA-rg2x-37c3-w2rh) | High | `github.com/docker/docker` | — | 2026-10-07 | Docker: Race condition in docker cp allows bind mount redirection to host path |
| [CVE-2026-33997](https://github.com/advisories/GHSA-pxq6-2prw-chj9) | Medium | `github.com/docker/docker` | — | 2026-10-07 | Moby has an Off-by-one error in its plugin privilege validation |
| [CVE-2026-41568](https://github.com/advisories/GHSA-vp62-88p7-qqf5) | Medium | `github.com/docker/docker` | — | 2026-10-07 | Docker: Race condition in docker cp allows creation of arbitrary empty files on the host via symlink swap |

### Edge Sync Service dependency vulnerabilities remediated

The [Edge Sync Service](https://github.com/open-horizon/edge-sync-service) tracks third-party Go module vulnerabilities with [Dependabot](https://github.com/open-horizon/edge-sync-service/security/dependabot?q=is%3Aclosed). All 27 advisories closed to date were resolved by upgrading the affected module in `go.mod`. None were dismissed.

| Severity | Count |
|----------|-------|
| Critical | 8 |
| High | 5 |
| Medium | 14 |
| Low | 0 |

**Closed in 2025**

| Advisory | Severity | Module | Patched in | Closed | Summary |
|----------|----------|--------|------------|--------|---------|
| [CVE-2024-45339](https://github.com/advisories/GHSA-6wxm-mpqj-6jpf) | Medium | `github.com/golang/glog` | 1.2.4 | 2025-03-03 | Insecure Temporary File usage in github.com/golang/glog |

**Closed in 2026**

| Advisory | Severity | Module | Patched in | Closed | Summary |
|----------|----------|--------|------------|--------|---------|
| [CVE-2024-45337](https://github.com/advisories/GHSA-v778-237x-gjrc) | Critical | `golang.org/x/crypto` | 0.31.0 | 2026-02-12 | Misuse of ServerConfig.PublicKeyCallback may cause authorization bypass in golang.org/x/crypto |
| [CVE-2025-22869](https://github.com/advisories/GHSA-hcg3-q754-cr77) | High | `golang.org/x/crypto` | 0.35.0 | 2026-02-12 | golang.org/x/crypto Vulnerable to Denial of Service (DoS) via Slow or Incomplete Key Exchange |
| [CVE-2023-39325](https://github.com/advisories/GHSA-4374-p667-p6c8) | High | `golang.org/x/net` | 0.17.0 | 2026-02-12 | HTTP/2 rapid reset can cause excessive work in net/http |
| [CVE-2025-10543](https://github.com/advisories/GHSA-32fw-gq77-f2f2) | Medium | `github.com/eclipse/paho.mqtt.golang` | 1.5.1 | 2026-02-12 | Eclipse Paho Go MQTT may incorrectly encode strings if length exceeds 65535 bytes |
| [CVE-2025-47914](https://github.com/advisories/GHSA-f6x5-jh6r-wrfv) | Medium | `golang.org/x/crypto` | 0.45.0 | 2026-02-12 | golang.org/x/crypto/ssh/agent vulnerable to panic if message is malformed due to out of bounds read |
| [CVE-2025-58181](https://github.com/advisories/GHSA-j5w8-q4qc-rx2x) | Medium | `golang.org/x/crypto` | 0.45.0 | 2026-02-12 | golang.org/x/crypto/ssh allows an attacker to cause unbounded memory consumption |
| [CVE-2023-3978](https://github.com/advisories/GHSA-2wrh-6pvc-2jm9) | Medium | `golang.org/x/net` | 0.13.0 | 2026-02-12 | Improper rendering of text nodes in golang.org/x/net/html |
| [CVE-2023-44487](https://github.com/advisories/GHSA-qppj-fm5r-hxr3) | Medium | `golang.org/x/net` | 0.17.0 | 2026-02-12 | HTTP/2 Stream Cancellation Attack |
| [CVE-2023-45288](https://github.com/advisories/GHSA-4v7x-pqxf-cx7m) | Medium | `golang.org/x/net` | 0.23.0 | 2026-02-12 | net/http, x/net/http2: close connections when receiving too many headers |
| [CVE-2025-22870](https://github.com/advisories/GHSA-qxp5-gwg8-xv66) | Medium | `golang.org/x/net` | 0.36.0 | 2026-02-12 | HTTP Proxy bypass using IPv6 Zone IDs in golang.org/x/net |
| [CVE-2025-22872](https://github.com/advisories/GHSA-vvgc-356p-c3xw) | Medium | `golang.org/x/net` | 0.38.0 | 2026-02-12 | golang.org/x/net vulnerable to Cross-site Scripting |
| [CVE-2026-39830](https://github.com/advisories/GHSA-vgwf-h737-ff37) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto: Invoking client can cause server deadlock on unexpected responses |
| [CVE-2026-39831](https://github.com/advisories/GHSA-89gr-r52h-f8rx) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto: FIDO/U2F security key physical presence check can be bypassed |
| [CVE-2026-39832](https://github.com/advisories/GHSA-f5wc-c3c7-36mc) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto doesn't drop invoking agent constraints when forwarding keys |
| [CVE-2026-39833](https://github.com/advisories/GHSA-jppx-rxg9-jmrx) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto doesn't enforce invoking key constraints |
| [CVE-2026-39834](https://github.com/advisories/GHSA-rm3j-f69w-wqmq) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto vulnerable to infinite loop on large channel writes |
| [CVE-2026-42508](https://github.com/advisories/GHSA-5cgq-3rg8-m6cv) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto vulnerable to auth bypass via unenforced @revoked status |
| [CVE-2026-46595](https://github.com/advisories/GHSA-x527-x647-q7gg) | Critical | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto: Invoking VerifiedPublicKeyCallback permissions skip enforcement |
| [CVE-2026-39829](https://github.com/advisories/GHSA-w879-237q-wc7r) | High | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto: Invoking pathological RSA/DSA parameters may cause DoS |
| [CVE-2026-46597](https://github.com/advisories/GHSA-q4h4-gmj2-qvw2) | High | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto: Invoking byte arithmetic causes underflow and panic |
| [CVE-2026-39827](https://github.com/advisories/GHSA-qpw4-5x99-6vjp) | Medium | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto: Invoking memory leak when rejecting channels can lead to DoS |
| [CVE-2026-39828](https://github.com/advisories/GHSA-45gg-vh54-h5m9) | Medium | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto vulnerable to invoking bypass of certificate restrictions |
| [CVE-2026-39835](https://github.com/advisories/GHSA-78mq-xcr3-xm33) | Medium | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto is vulnerable to invoking server panic during CheckHostKey/Authenticate flow |
| [CVE-2026-46598](https://github.com/advisories/GHSA-9m57-25v3-79x9) | Medium | `golang.org/x/crypto` | 0.52.0 | 2026-09-17 | golang.org/x/crypto: Invoking pathological inputs can lead to client panic |
| [CVE-2026-25680](https://github.com/advisories/GHSA-5cv4-jp36-h3mw) | Medium | `golang.org/x/net` | 0.55.0 | 2026-09-17 | Go Net HTML parser is vulnerable to denial of service |
| [CVE-2026-63209](https://github.com/advisories/GHSA-259r-337f-4rfw) | High | `github.com/klauspost/compress` | 1.18.7 | 2026-10-23 | Compress/s2: Integer Overflow or Wraparound and Out-of-bounds Write in compress |
