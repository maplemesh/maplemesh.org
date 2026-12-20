---
title: Coverage
layout: page
---
# Coverage

MapleMesh's coverage is focused on Maple Valley and the surrounding towns—Covington, Hobart, Ravensdale, and Black Diamond—but coverage may stretch into other areas as we grow.

## Live Measured Coverage

The maps below are simulated snapshots from Fall 2025, prior to our 2026 MeshCore repeater expansion. For up-to-date measured coverage and live packet activity, check:

- [MeshMapper](https://meshmapper.net/) — community maps of measured MeshCore radio coverage.
- [CascadiaMesh CoreScope](https://analyzer.cascadiamesh.org/#/live) — live MeshCore packet activity in the Pacific Northwest.

## Simulated Maps (Fall 2025)

You can expect reliable bidirectional connectivity (>70% of messages succeed) in green areas and occasional connectivity in yellow areas. Some of our repeaters (especially the backbone repeaters) run at higher power levels (1W / 30dBm) or into high-gain antennas, so the range that you can hear MapleMesh nodes at may exceed that which you can be heard from.

<div class="coverage-legend" aria-label="Map legend">
  <span class="legend-item"><span class="legend-swatch legend-green" aria-hidden="true"></span>&gt;70% bidirectional</span>
  <span class="legend-item"><span class="legend-swatch legend-yellow" aria-hidden="true"></span>Occasional connectivity</span>
</div>

These maps assume someone using a common, portable node operating at standard power (0.15W / 22dBm) at 1.5m / 5' above ground level. If you are transmitting at higher power, have an antenna with gain, or are significantly higher than ground level, you are likely to have connectivity even in areas the maps indicate you wouldn't otherwise.

Note: these maps should **not** be interpreted as any kind of guarantee, but our tests show they at least broadly conform to reality. If you are deep in a green area and getting no connectivity, feel free to reach out.

### Current (Fall 2025)

<figure>
  <a href="/images/coverage/expected-25-10-23.webp"><img src="/images/coverage/expected-25-10-23.webp" alt="Current Coverage" /></a>
  <figcaption>This is the coverage we expected to have active as of October 2025.</figcaption>
</figure>

### Permissed (Fall 2025)

<figure>
  <a href="/images/coverage/permissed-25-09-29.webp"><img src="/images/coverage/permissed-25-09-29.webp" alt="Permissed Coverage" /></a>
  <figcaption>This is the coverage we expected to have once we installed every node we had permission for as of September 2025.</figcaption>
</figure>

## Process

The Fall 2025 maps above were created using [Radio Mobile for Windows](https://www.ve2dbe.com). Going forward, we are transitioning to [RidgeCast](https://www.ridgecast.org), an open-source multi-node RF coverage simulator built for modern mesh networks.

To recreate the Radio Mobile style maps:
1. Configure all units correctly for their position, elevation, transceivers, antenna system parameters, and so on.
2. Overlay the InternetVirtualEarth map on the map with the *Operation* set to *Multiply*.
3. Repeat. This is the best way to get roads actually readable once you throw the coverage data on top.
4. Run your coverage for the node or nodes:
   - Polar coverage is faster, but less precise.
   - Cartesian coverage lets you combine multiple nodes' coverage as well as create Best Unit maps that differentiate between nodes' coverage instead of showing combined coverage.
