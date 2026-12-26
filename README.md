![Alaa Elbana — Senior Full-Stack Engineer](banner.png)

I'm a senior full-stack engineer. I've been building with React and Node.js since 2022, and shipping production web platforms end to end since 2023: architecture, UI, payments, AI features, search, and the Linux servers they run on.

I'm the lead engineer and technical partner at [Estajer](https://estajer.com), a bilingual (Arabic/English) rental marketplace in Saudi Arabia with white-label storefronts for rental shops. I own the architecture, lead the integrations with payment partners, and mentor two junior engineers.

### Selected work at Estajer

The codebase is private; the results are live at [estajer.com](https://estajer.com).

- **Performance.** 100 / 95 Lighthouse (desktop / mobile), 86–128 ms edge response time, and 100% "Good" Core Web Vitals across 2,048 URLs in Google's real-user data. Next.js ISR, Redis cache-tag invalidation across a PM2 cluster, Cloudflare edge caching, and a self-hosted Sharp + Nginx image service.
- **Self-hosted database.** Moved production MongoDB (318K records) from Atlas to our own server without taking the site offline. A single read went from about 130 ms to under 1 ms, and product search from 169 ms to about 27 ms. Encrypted hourly backups, point-in-time restore and weekly automated restore tests.
- **Multi-vendor payments.** One checkout that splits into per-owner orders, with Waffy escrow settlement, Tap Connect merchant accounts, Nafath identity verification, electronic rental contracts and automated VAT invoicing.
- **AI that books, not just chats.** A Gemini tool-calling assistant that checks live availability, quotes delivery and drops a booking summary into the chat, with instant handoff to the owner. Also photo-to-listing AI, and a public read-only MCP server so AI agents can search live inventory.
- **Search growth.** 2.1M Google impressions and 79K clicks (about 9× in 13 months), 2,262 valid product schemas with zero errors, bilingual hreflang sitemaps and `llms.txt`.
- **White-label SaaS.** Branded shop storefronts on custom domains with 6 editable themes, and an affiliate program.
- **Observability and operations.** In-house rrweb session replay with funnels and real-user vitals, a Socket.io chat server with contact-leak blocking, and hardened Oracle Linux servers (Nginx, PM2, Redis, CSP).

### Earlier

- **Freelance, 2022–2024.** Next.js e-commerce with Stripe, NextAuth and MongoDB for Midnight Style, plus business sites for other clients.
- **RunResto, 2023.** Restaurant management SaaS: QR menus, real-time kitchen orders over Socket.io, inventory, staff shifts and revenue dashboards.

### Stack

Next.js, React, TypeScript, Node.js, Express, MongoDB, Redis, Socket.io, Tailwind CSS, Gemini API, MCP, Nginx, Cloudflare, Linux.

### Contact

I'm open to remote senior full-stack and product engineering roles.
[LinkedIn](https://www.linkedin.com/in/alaaelbana/) · [alaaelbana58@gmail.com](mailto:alaaelbana58@gmail.com)
