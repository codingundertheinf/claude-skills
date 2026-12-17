---
name: diagram-layout
description: Layout and styling conventions for architecture, deployment, and data-flow diagrams (draw.io, OpenFlowKit, SVG). Use whenever creating, editing, or re-laying-out such a diagram.
---

# Diagram layout

## Placement
- Read left to right: users, clients, edge (CDN, proxy, LB) → application services → storage and external sources (DBs, queues, upstream feeds).
- Background jobs (ingesters, sync, scanners) go on the right, beside the storage they read or feed, even though they are services.
- Wrap deployment or trust boundaries (cluster, VPC, zone) in containers, dashed, labelled top-left. External systems go outside them.
- Group similar nodes (e.g. several CLI clients) and keep the layout compact.
- Show end users as a computer or platform icon (phone, browser, OS), never a person.

## Connectors
- Link only components that talk directly. Point from the dependent to the service it relies on (backend → DB; producers and consumers → queue), even when data flows back.
- Keep connectors straight: align each node on the row or column of what it connects to. No crossings, no lines through nodes.
- Merge arrows from adjacent, similar nodes into one.
- Label an edge (protocol, topic) only when it isn't obvious.

## Style
- One fill per node category, used consistently; add a legend past three categories.
- Vendor icons for off-the-shelf products (PostgreSQL, Kafka), label below; rounded boxes for in-house services, same size per kind.
- Everything must read on dark and light backgrounds: no black or near-black strokes, text, or logos (image logos don't adapt to the theme; check them).

## Page and checking
- A4 landscape (draw.io: `pageWidth="1169" pageHeight="827"`); overflow is allowed, but keep the diagram roughly centred.
- draw.io: keep `adaptiveColors="auto"`; snap to the 10 px grid.
- Before finishing, export and view the diagram in both light and dark themes.
