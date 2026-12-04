# Licensing across MishMesh Network

Each repository has its own `LICENSE`. This page gives the overview.
The reasons are recorded in [net ADR 0008](https://github.com/mishmesh-network/net/blob/main/docs/adr/0008-licensing.md).

| Repository / part | Licence |
|---|---|
| [net](https://github.com/mishmesh-network/net): node software (agent, drivers, OS image, lab) | GPL-3.0-or-later |
| net: network services (`provisioning/worker/`, `provisioning/deploy/`, `services/`) | AGPL-3.0-or-later |
| net: specifications and schemas (`spec/`, `provisioning/schema/`) | Apache-2.0 |
| Documentation and wiki (net, [radio](https://github.com/mishmesh-network/radio)), website text | CC BY-SA 4.0 |
| Website, map and chat code | MIT |
| Map point data | CC BY 4.0 (ODbL for any data derived from OpenStreetMap) |
| This repository (templates, community files), code snippets in documentation | CC0-1.0 |
| Name, logo, mark, pictograms | Not licensed; see [TRADEMARKS.md](TRADEMARKS.md) |

Third-party software keeps its own licence. Notable ones: Reticulum (Reticulum License, optional and never bundled), Stoat (AGPL-3.0, used unmodified), ZeroTier One (client MPL-2.0; its network controller needs a paid licence for commercial use), Linux, batman-adv and WireGuard (GPL-2.0-only).
The full list is in [net/docs/related-projects.md](https://github.com/mishmesh-network/net/blob/main/docs/related-projects.md).

## Can I use MMN commercially?

Yes. All MMN licences allow commercial use. What you must give back depends on the part:

- Distribute modified node software (for example on devices you sell): share the source under GPL-3.0.
- Run a modified network service for others: offer its source to the users (AGPL-3.0).
- Implement the specifications: no copyleft, keep the Apache-2.0 notices.
- Use the MMN name or logo for a product: ask first ([TRADEMARKS.md](TRADEMARKS.md)).

## Contributions

Contributions are licensed under the licence of the files they change (inbound = outbound) and are certified with a `Signed-off-by:` line ([Developer Certificate of Origin](https://developercertificate.org)). There is no CLA.

This page explains our choices; it is not legal advice.
