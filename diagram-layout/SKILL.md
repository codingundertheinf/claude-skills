---
name: diagram-layout
description: Layout and styling conventions for architecture, deployment, and data-flow diagrams (draw.io, OpenFlowKit, SVG). Use whenever creating, editing, or re-laying-out such a diagram.
---

# Diagram layout

## Tiers and columns
- Lay out left to right in tier columns, one tier per column:
  1. Users and clients
  2. Edge (CDN, WAF, proxy, load balancer, API gateway)
  3. Processing (frontends, backends, workers, in-house ingest and sync jobs)
  4. Data (databases, caches, queues, object storage)
  5. External systems (upstream feeds, third-party APIs, external producers and scanners)
- Nodes of one tier share a column: same centre x, same width. Leave out the column of an empty tier; don't keep a gap for it.
- A tier may split into sub-columns only to keep connectors straight (for example, a second store one sub-column left of the first so its arrow can branch off). Keep sub-columns next to each other.
- A boundary (cluster, VPC, zone) is a container with a solid (not dashed or dotted) border, labelled top-left. It wraps whole columns or column segments. If it would split a tier column, put the column wholly inside or wholly outside it.
- An external system that has its own tiers (for example, a producer → queue → consumer chain outside the boundary) keeps that internal order inside the external column region. Align it with the row it connects to.

## Rows
- Inside a column, order nodes so each one sits on the row of the node it connects to most. Put the stores a service uses on its row, and the external feeds of a store on the store's row.
- Group similar nodes (several clients, several ingest jobs) next to each other in their column, and keep the layout compact.
- Put a node's label on a side no connector uses (above an icon whose arrow leaves from the bottom).

## Nodes
- Show end users as a monitor icon (draw.io: `shape=mxgraph.azure.computer`), never a person. Use a platform icon (phone, OS) only when the platform matters.
- Use vendor icons for off-the-shelf products (PostgreSQL, Kafka, nginx), labelled below. Use rounded boxes for in-house services, all the same size.
- Keep icons at their real aspect ratio (check the SVG `viewBox`; in draw.io, `imageAspect=0` stretches an icon to its box).

## Connectors
- Link only components that talk directly. Point from the dependent to the service it relies on (backend → DB; producers and consumers → queue), even when data flows back.
- Connectors run left to right between neighbouring columns wherever possible. Avoid connectors that run backwards or skip columns.
- Make connectors straight wherever possible. Allow at most one corner per connector, or two where arrows merge or branch. Allow no crossings and no lines through nodes or labels.
- Merge arrows from neighbouring, similar nodes into one line. Let a node's arrows to stacked targets branch from one line rather than run in parallel.
- Set exit and entry points explicitly. Add waypoints only to merge or branch.
- Label a connector (protocol, topic) only when its meaning isn't obvious.

## Style
- Use one fill per node category, consistently. Add a legend once there are more than three categories.
- Everything must read on dark and light backgrounds: no black or near-black strokes, text or logos.
  - Image logos don't adapt to the theme, so check them.
  - Fix a dark logo by embedding a recoloured copy of the SVG. A white tile behind it doesn't work: dark mode turns the tile black.
- Grey out inactive, planned or out-of-scope components:
  - fill `#f5f5f5`, strokes and text `#999999`
  - their outgoing connectors `#999999`
  - a grey copy of any logo

## Page and checking
- Use A4 landscape (draw.io: `pageWidth="1169" pageHeight="827"`). Overflow is allowed, but keep the diagram roughly centred.
- In draw.io, keep `adaptiveColors="auto"` and snap to the 10 px grid.
- Before finishing, export the diagram in both light and dark themes and view it. Check the column alignment, the corners per connector and that labels are clear.
