# About Arch Flows Designer

Atlanta, USA

[![GitHub](https://img.shields.io/badge/--181717?logo=github&logoColor=ffffff)](https://github.com/)
[Cloud2BR OSS - Learning Hub](https://github.com/Cloud2BR-MSFTLearningHub)

Last updated: 2026-07-31

----------

Arch Flows Designer is a browser-based canvas for exploring Azure cloud
architectures, service flows, and infrastructure topologies. It is designed for
quick solution conversations, technical learning, and documentation drafts.

## What you can do

- Add Azure compute, integration, data, security, and general infrastructure assets.
- Drag assets across the canvas and edit their labels, environments, and notes.
- Connect assets to show system flow and arrange connected nodes by dependency flow.
- Build flowcharts with symbols and starter templates in the Flow Designer.
- Save a portable JSON file, reload it later, or export an SVG for documentation.

## Diagram files

The editor uses a small JSON model containing a `nodes` array and an `edges`
array. Save a JSON copy before leaving the page to preserve an editable diagram;
the editor does not automatically save it. Diagram content is processed in the
browser, while Azure service icons are loaded from a public CDN. Treat saved
and shared files according to your organization's data-handling requirements.

## Notes

This project is an educational sandbox. Validate cloud service configuration,
security controls, pricing, and support status against official Microsoft
documentation before using a diagram as a production design.
The catalog does not indicate service-tier availability or retirement. For
example, [Azure Front Door (classic) and Azure CDN Standard from Microsoft
(classic) have announced retirement dates](https://learn.microsoft.com/en-us/azure/frontdoor/front-door-cdn-comparison);
check current migration guidance before selecting a tier.
