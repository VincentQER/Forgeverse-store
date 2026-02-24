# Delivery Plan

## 0. Foundations (You Are Here)
- ✅ Repo + scaffolded Next.js storefront (`frontend/`).
- [ ] Brand identity tokens captured in `docs/brand-guide.md`.
- [ ] Shared UI primitives + layout shell established.

## 1. Experience Design
1. **Brand / Visual System**
   - Lock palette (deep charcoal base, electric blue/purple accents, warm ivory text states).
   - Design logotype + icon; export SVG + PNG variants.
   - Document typography stack and component spacing.
2. **Information Architecture**
   - Home hero, featured lines, quick filters.
   - Catalog filtering (category, size, availability, price).
   - Product detail (media gallery, materials, authorization notes, customization toggles).
   - Cart → checkout → confirmation; membership dashboard; FAQ + policy pages.
3. **Wireframes / Prototypes**
   - High-level wireframes → interactive prototype for validation.

## 2. Frontend Implementation
1. Set up layout, theme provider, and global styles.
2. Build shared atoms (buttons, badges, cards, accordions, media gallery, price tags).
3. Implement core pages using mock data.
4. Add CMS/data integration layer (Medusa SDK / GraphQL / REST) behind typed data hooks.
5. Accessibility + performance passes (aria labels, focus management, image optimization).

## 3. Commerce Backend
1. Stand up Medusa (or similar) with PostgreSQL + Redis.
2. Model entities: products, variants, licenses, stock, production queues, members, points, coupons.
3. Implement order pipeline states (pending payment → queued for print → in production → QA → fulfilled).
4. Connect payment providers (Stripe, PayPal, VISA gateway) with 3DS + risk rules.
5. Build admin dashboard views for catalog, orders, memberships, and support tickets.

## 4. Operations & Compliance
1. Policy pages (shipping, returns, warranty, FAQ) and TOS/privacy.
2. Fraud/chargeback handling workflow (evidence capture, media attachments, CRM notes).
3. Customer service integration (AI assistant + human handoff), SLA tracking.
4. Analytics + observability (GA4, Meta Pixel, logging, metrics dashboards).

## 5. Launch & Iteration
1. Populate real products & media.
2. Run E2E smoke tests + payment sandbox orders.
3. Launch to production hosting (Vercel + Render/Railway) with DNS + SSL.
4. Monitor KPIs (traffic, conversion, production throughput) and iterate on backlog.
