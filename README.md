# ForgeVerse Store

ForgeVerse is a deep-tone ecommerce experience for selling licensed, finished 3D-printed action figures. This repository hosts both the storefront (Next.js + Tailwind) and the future operations stack (order pipeline, memberships, CMS, and automation scripts).

## Tech Stack

- **Frontend**: Next.js 15 (App Router) + React + Tailwind CSS
- **Language & Tooling**: TypeScript, ESLint (Next.js config), PostCSS
- **Package Manager**: npm (Node 18+ / 20+ recommended)
- **Planned additions**:
  - Medusa.js (commerce backend) or analogous service for orders/inventory
  - PostgreSQL + Redis
  - Stripe / PayPal / VISA payment connectors
  - Observability + analytics (GA4, Meta Pixel)

## Repository Layout

```
Forgeverse-store/
├── frontend/        # Next.js storefront (App Router)
├── README.md        # Project overview (this file)
└── docs/            # Product, design, and delivery notes (coming soon)
```

## Getting Started

1. **Install dependencies**
   ```bash
   cd frontend
   npm install
   ```
2. **Run the dev server**
   ```bash
   npm run dev
   ```
   Visit <http://localhost:3000> to view the storefront scaffold.
3. **Build for production**
   ```bash
   npm run build && npm run start
   ```

## Immediate Roadmap

1. Finalize brand identity (logo, palette tokens, typography) and capture it under `docs/brand-guide.md`.
2. Produce UX wireframes for the core flows (Home, Catalog, Product, Cart/Checkout, Member Hub, FAQs).
3. Flesh out the frontend structure (layout shell, theme tokens, shared components, CMS-ready product types).
4. Stand up the commerce backend (Medusa.js or equivalent) and connect to PostgreSQL + Redis.
5. Integrate payments (Stripe + PayPal) with fraud/chargeback guardrails.
6. Ship customer-facing policies (FAQ, Shipping, Returns) and backend tooling (product import scripts, order statuses, membership/points logic).

## Contribution Workflow

- Prefer feature branches (`feature/<summary>`), followed by Pull Requests into `main`.
- Keep commits scoped: one logical change per commit, with descriptive messages.
- Run `npm run lint` and `npm run type-check` (coming soon) before pushing.

## Notes

- The repository is temporarily public for setup convenience. Once CI and permissions are stable, we can revert to private visibility.
- Product data will be added via the CMS/back-office once the structure is in place. Until then, use mocks/placeholders for UI work.
