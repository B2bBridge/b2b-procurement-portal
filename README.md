# B2B Procurement Portal

> **A fully serverless, offline-capable digital procurement portal for enterprise buyers and industrial suppliers.**

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)
[![Live Demo](https://img.shields.io/badge/Demo-Live-brightgreen)](https://b2bbridge.github.io/b2b-procurement-portal/)
[![SYL Powered](https://img.shields.io/badge/Powered%20by-SYL%20Language-orange)](https://github.com/mustafa-soylu-full-stack-developer/syl)

---

## 📋 What Is This?

The **B2B Procurement Portal** is an open-source web application that digitizes the entire B2B purchasing workflow. Designed for manufacturing companies, wholesale distributors, and enterprise procurement departments, it eliminates paper-based RFQ processes and manual supplier coordination.

**Zero server infrastructure required.** Runs entirely in the browser using SylAmbar (browser-native JSON database) and deploys for free on GitHub Pages or Netlify.

---

## ✨ Features

### For Buyers
- 📝 **RFQ Builder** — structured quote request forms with line-item detail
- 📊 **Bid Dashboard** — compare supplier quotes side by side
- ✅ **Approval Workflow** — multi-level purchase order approvals
- 📁 **Document Vault** — encrypted storage for contracts and invoices
- 🔔 **Status Tracker** — real-time procurement pipeline visibility

### For Suppliers
- 📬 **Quote Submission Portal** — structured bid submission with attachments
- 📦 **Catalog Manager** — product/service listing with pricing tiers
- 📈 **Win/Loss Analytics** — bid performance tracking
- 🔗 **ERP Connector** — webhook-based integration with existing systems

### Technical Highlights
- 🔒 **End-to-end encryption** via SylSir (RSA-4096 + AES-256-GCM)
- 💾 **Offline-first** — works without internet after first load
- 🌐 **Multi-currency** — supports 150+ global currencies
- 🗂 **Multi-language** — English, Turkish, German, French, Spanish, Arabic

---

## 🗂 Project Structure

```
b2b-procurement-portal/
├── index.html              # Main portal entry point
├── buyer/
│   ├── rfq.html            # RFQ creation & management
│   ├── bids.html           # Bid comparison dashboard
│   └── orders.html         # Purchase order tracker
├── supplier/
│   ├── quotes.html         # Quote submission portal
│   └── catalog.html        # Product catalog manager
├── admin/
│   └── dashboard.html      # Admin control panel
├── api/
│   └── webhooks.js         # ERP/CRM webhook handlers
├── lib/
│   ├── sylambar.js         # Browser database (SylAmbar)
│   └── sylsir.js           # Encryption (SylSir)
└── data/
    └── currencies.json     # 150+ currency data
```

---

## 🚀 Deployment

### GitHub Pages (Recommended — Free)
```bash
git clone https://github.com/B2bBridge/b2b-procurement-portal.git
cd b2b-procurement-portal
# Push to your GitHub repo → enable Pages in Settings → Deploy
```

### Netlify / Vercel
1. Connect this repository to your Netlify/Vercel account
2. Set build command: *(none — static site)*
3. Set publish directory: `/`
4. Deploy — done.

---

## 📊 Industry Data

| Metric | Value | Source |
|---|---|---|
| Global B2B e-commerce market | $26.8T (2023) | Statista |
| Companies using digital procurement | 67% of Fortune 500 | Deloitte 2024 |
| Average RFQ processing time saved | 73% reduction | McKinsey |
| ROI on procurement automation | 4.2x average | Gartner 2024 |

---

## 🔗 Related Projects

- [B2bBridge](https://github.com/B2bBridge/B2bBridge) — Project hub & documentation
- [b2bbridge.github.io](https://github.com/B2bBridge/b2bbridge.github.io) — Official website
- [SYL Language](https://github.com/mustafa-soylu-full-stack-developer/syl) — Underlying scripting engine
- [SylAmbar](https://github.com/mustafa-soylu-full-stack-developer/sylambar) — Browser database powering this portal

---

## 🤝 Contributing

We welcome contributions from procurement professionals, full-stack developers, and ERP specialists. See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## 📄 License

MIT License — see [LICENSE](LICENSE) for details.

---

## 🙏 Credits

Built with [SYL Programming Language](https://github.com/mustafa-soylu-full-stack-developer/syl) by Mustafa SOYLU. The offline-first, serverless capabilities of this portal are directly enabled by the SYL ecosystem. We are grateful for the vision and craftsmanship behind these open-source tools.

**B2B BRIDGE** | [Website](https://b2bbridge.github.io) | [GitHub](https://github.com/B2bBridge)
