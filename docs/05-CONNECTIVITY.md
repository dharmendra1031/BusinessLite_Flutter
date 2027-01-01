# Shared data: Windows, Android, local Wi-Fi and internet

Owner decisions, 01-01-2027: both Windows and mobile apps must use the same live data, both within the shop without public internet and remotely over the internet. This document supersedes the original independent-offline-device proposal.

## V1 topology

```
Windows Flutter app ─── local endpoint ─────┐
Android Flutter app ─── shop Wi-Fi ─────────┼── Shop Windows host
Remote Windows/Android ─ secure connection ─┘      ASP.NET Core API
                                                    SQLite database
                                                    Product photos
                                                    Verified backup
```

One local authoritative API host; optional secure remote connectivity reaches this same API. Never create a second writable copy of the ledger or use a network-shared SQLite file. A single Windows installer installs the host and desktop client on the designated shop PC; Android uses one app and approved pairing. The API should run independently of the desktop Flutter window, as one restricted Windows service. Other clients do not need SQL Server or direct database access.

### Availability

| Condition | Windows/phone at shop | Remote client |
| --- | --- | --- |
| Host and Wi-Fi/internet available | Works | Works |
| Public internet disconnected, local LAN and host running | Works locally | Unavailable |
| Shop host asleep/off or service unavailable | No new financial posting; preserve draft | Unavailable |
| Phone leaves Wi-Fi, internet available both ends | Use approved remote endpoint | Works |
| Client response is lost after posting | Check same request on host before retry | Same rule |

A cloud-hosted always-available database plus disconnected local writes would require conflict resolution, number reservation, stock/ledger reconciliation and synchronization. That is not part of V1. Treat remote use while host is off as a separate future requirement, not a promise.

## Local setup

- One host installation identity, versioned database, trusted LAN API endpoint. No insecure broadcast of customer data. QR/address pairing may contain an installation identifier, local address, certificate identity and short-lived one-use pairing token; owner explicitly authorizes mobile/device access. Do not put long-lived credentials or password in a QR.
- Normal business user authentication and role/location scope after pairing. Host binds to approved network interfaces, no public DB port. Use TLS with a verified certificate/trust configuration; no global certificate-validation bypass, even on LAN. Explore the smallest workable deployment for Android trust and local IP changes in proof stage.
- Store access tokens safely using OS-protected storage; expire/rotate/revoke; on sign-out or revocation clear sensitive cached data. Do not log passwords, tokens or personal details. Never embed a default administrator credential or private licence/transport key.
- Host service runs with minimum data-folder privileges; protect program files, DB and key material. Installer/update must not reset or overwrite existing data. Restrict firewall access and verify no open public database/admin endpoints.

## Remote access

Use an approved encrypted tunnel/VPN or equivalent secure transport that reaches the same host through an authenticated identity; choose provider only after feasibility, cost, licensing and onboarding review. No public SQL/SQLite port or insecure router port-forwarding. Authenticate the user on the API even through the tunnel, verify TLS, device identity, tenant/location scope, licence policy and session expiry. A path that establishes network connectivity is not itself authorization to use the business.

Prefer local connection when reachable; use remote only when approved and available. Verify the same installation ID before switching. Do not send a transaction to two endpoints simultaneously. Endpoint changes must preserve the request key and cart. Do not claim success until authoritative commit is verified.

## Live state and transaction rules

On successful post, server commits invoice, payment, stock and drawer movements atomically with unique request key. Client refreshes affected totals immediately. Other open screens refresh on focus/entry and on scoped change notification if needed; a small SignalR invalidation message is a candidate, not a second event store or financial engine. Always reread authoritative data before a sensitive write. No heavy continuous polling or global data broadcasts.

Concurrent sale of the last unit is serialized/guarded by stock policy. Distinct clients can post in parallel safely; sequence/effective permissions and price revision enforced inside transaction. Disconnected clients may retain an unpaid draft and show last-known read-only totals labelled as stale. No offline confirmation of payment, automatic duplicate sale, or independently decrementing stock. If response is uncertain, show invoice status/recovery and preserve same request identity; after proof of no commit, allow a safe retry.

## Acceptance before release

1. PC sale immediately visible on paired Android, Android credit receipt and return visible on PC; reconcile database stock, due, cash and number once.
2. Disconnect public WAN while keeping Wi-Fi; both clients work locally. Restore WAN and connect phone on a genuinely separate network; same installation and balances.
3. Shut host down; both clients indicate unavailable and preserve draft. Restart; recover pending request without duplicate posting.
4. Two clients attempt to sell last tracked unit, simultaneous receipt against same due, unknown response before/after commit, client switching endpoints. Exactly expected records and totals.
5. Attempt unpaired/revoked access, wrong installation and certificate mismatch, unauthorized shop/location; deny without data leak or bypass.
6. Real low-memory Windows host, phone, router and power interruption, actual printing and verified backup/restore. No claims of physical feasibility until observed.
