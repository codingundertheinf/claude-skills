---
name: diagram-layout
description: Layout and styling conventions for architecture, deployment, and data-flow diagrams (draw.io, OpenFlowKit, SVG). Use whenever creating, editing, or re-laying-out such a diagram.
---

# Diagram layout

## Columns and rows
- Lay out left to right in tier columns: users and clients → edge (CDN, WAF, proxy, LB, API gateway) → processing (frontends, backends, workers, in-house ingest/sync jobs) → data (DBs, caches, queues, object storage) → external systems (upstream feeds, third-party APIs, external producers/scanners). Skip empty tiers without leaving a gap.
- A tier's nodes share a column: same centre x, same width. Split a tier into adjacent sub-columns only to keep connectors straight.
- Within a column, put each node on the row of what it connects to: a service's stores on its row, a store's external feeds on the store's row. A node with several targets in one direction sits centred on them (see fan-out below).
- Group similar nodes next to each other and keep the layout compact.
- Boundaries (cluster, VPC, zone) are containers with a solid border, labelled top-left, wrapping whole columns or column segments. External systems go outside them; an external chain (producer → queue → consumer) keeps its own order there.

## Nodes
- End users: a monitor icon (draw.io: `shape=mxgraph.azure.computer`), never a person; a platform icon (phone, OS) only when the platform matters.
- Off-the-shelf products (PostgreSQL, Kafka, nginx): vendor icon at its real aspect ratio (check the SVG `viewBox`; draw.io's `imageAspect=0` stretches it to its box), labelled below. In-house services: rounded boxes, all the same size.
- Put labels on a side no connector uses.

## Connectors
- Link only components that talk directly. Point from the dependent to what it relies on (backend → DB; producers and consumers → queue), even when data flows back.
- Run connectors left to right between neighbouring columns; avoid backward or column-skipping ones.
- Keep them straight; at most one corner, or two where lines merge or fan out. Never run a line through a node or label.
- Fan-out: arrows leaving a node on the same side share one exit point and overlap until they split. Merge: arrows from neighbouring, similar nodes into one target join before it. Position the shared node so the branches are symmetric (e.g. a user centred between the frontend and backend it calls).
- Crossings are allowed when they avoid detours: the horizontal line hops over the vertical one with a rounded jump (draw.io: `jumpStyle=arc;jumpSize=8;` on the horizontal edge, placed after the vertical edge in the XML so it draws on top).
- Set exit and entry points explicitly; add waypoints only to merge or fan out.
- Label a connector (protocol, topic) only when its meaning isn't obvious.

## Style
- One fill per node category; add a legend past three categories.
- Everything must read on dark and light backgrounds: no black or near-black strokes, text or logos. Image logos don't adapt to the theme: recolour a dark one by embedding an edited copy of its SVG (a white tile behind it turns black in dark mode).
- Grey out inactive, planned or out-of-scope parts: fill `#f5f5f5`, stroke and text `#999999`, outgoing connectors `#999999`, grey copies of logos.

## Page and checking
- A4 landscape (draw.io: `pageWidth="1169" pageHeight="827"`), diagram roughly centred; overflow is allowed.
- draw.io: keep `adaptiveColors="auto"`; snap to the 10 px grid.
- Before finishing, export in light and dark themes and view both: check column alignment, corners per connector, jumps at crossings, and that labels are clear.
