# Shadowrocket Config

Personal Shadowrocket configuration repository.

## Import URL (Shadowrocket)

In Shadowrocket, go to **Config** → **+** → paste the raw URL below and download:

```text
https://raw.githubusercontent.com/avk458/shadowrocket-config/main/default-dns-protected.conf
```

### Lightweight AdBlock Module (`adblock-lite.srmodule`)

In Shadowrocket, go to **Config** → **Module** → **+** → paste the raw URL below and enable it:

```text
https://raw.githubusercontent.com/avk458/shadowrocket-config/main/adblock-lite.srmodule
```

- Pure domain & HTTPDNS `[Rule]` blocking (~290 curated rules: commercial HTTPDNS, Pangle/ByteDance, Tencent GDT & Tencent Video splash, iQIYI splash/ads/telemetry, Baidu MobAds, Kuaishou, Alimama, Sigmob/TopOn/Mintegral, Google AdMob/DoubleClick, Apple iAd, X Ads, etc.) plus minimal URL Rewrite for Qinbaobao (`api.qbb6.com/ad/`).
- **Minimal footprint (1 MITM hostname, 0 JS scripts)**: negligible RAM usage (avoids iOS 50 MB Network Extension OOM kills) and zero SSL Pinning / page breakage.
- Safe to combine with standalone app-specific modules (e.g. Bilibili, Weibo, YouTube) and your local MITM certificate module.

## Key Optimizations (`default-dns-protected.conf`)

- **Proxy Groups (`[Proxy Group]`)**:
  - `US-DMIT` (`fallback`): Matches `DMIT-US` nodes; prefers Hysteria2 on mobile and falls back to VLESS+Vision TCP automatically without changing the US exit IP.
  - `JP` (`url-test`): Matches `JP-` nodes; selects the lowest-latency Japan node (`tolerance=80`).
  - `Proxy` (`select`): Default general proxy group (`JP`, `US-DMIT`, `PROXY`).
  - `Claude` (`select`): Strictly pinned to `US-DMIT` / `DMIT-US` nodes or `REJECT` (never `DIRECT` or JP); includes Claude domains and IP CIDRs.
  - `AI` (`select`): Routes OpenAI/ChatGPT, Gemini, Grok, Copilot, and Apple Intelligence relay (`US-DMIT`, `JP`, `Proxy`), placed ahead of `DOMAIN-KEYWORD,google`.
- **Block HTTP/3 (QUIC / UDP:443)**: Enables `AND,((PROTOCOL,UDP),(DEST-PORT,443)),REJECT-NO-DROP` so iOS apps (X/Twitter, Reddit, YouTube, Instagram, etc.) immediately fall back to TCP/HTTP2 instead of stalling on QUIC-over-TCP over VLESS + Reality + Vision.
- **Resilient Anti-Leak DNS**:
  - Sets `dns-fallback = true` so `fallback-dns-server` (`dns.google`) works when primary DoH (`cloudflare-dns.com`) resets on mobile IP changes.
  - Uses IP-based domestic DoH (`https://223.5.5.5/dns-query,https://1.12.12.12/dns-query`) for `direct-dns-server` and `proxy-dns-server` to eliminate domain bootstrap overhead/loops.
  - Adds `DOMAIN-SUFFIX,alidns.com,DIRECT` and explicit `PROXY` rules for DoH endpoints & high-frequency overseas services (Grok, ChatGPT, Claude, Reddit, Discord) to avoid unnecessary remote DoH lookups for `GEOIP,CN`.
  - Adds `,no-resolve` to all LAN `IP-CIDR` rules.
- **No `[MITM]` in Remote Config**: `[MITM]` is intentionally omitted so remote updates never overwrite local HTTPS decryption settings or expose private CA certificates. To use HTTPS ad-blocking modules, enable a local-only MITM certificate module in Shadowrocket:

```ini
#!name=Local MITM Cert
#!desc=Keep local HTTPS decryption enabled across remote config updates

[MITM]
enable = true
h2 = true
ca-passphrase = <your-passphrase>
ca-p12 = <your-ca-p12>
```
