# 🌾 Gram Haat — Flagsmith A/B Experimentation & Conversion Telemetry

**Live Demo:** [https://gram-haat-toggle-wars.vercel.app](https://gram-haat-toggle-wars.vercel.app)  
**Hackathon Track:** Toggle Wars — Track 1 (Feature Flagging & A/B Experimentation)

---

## 📌 Overview
**Gram Haat** is a farm-direct D2C e-commerce storefront for *Desi Chakki Sharbati Atta* built to solve a real-world conversion challenge for rural and tier-2/3 Indian consumers: **Do shoppers convert better with a traditional blue `"Buy Now"` checkout button, or a conversational green `"Order on WhatsApp"` CTA?**

Using **Flagsmith Multivariate Feature Flags**, the storefront dynamically assigns visitors to control or treatment variants in real time, tracks impressions and `buy_now_click` conversions, and visualizes live Click-Through Rate (CTR) performance through an integrated **Developer Telemetry Console**.

---

## ✨ Key Features
- **Dynamic Multivariate A/B Testing:** Powered by Flagsmith's `button_color` feature flag (`buy_now` vs. `Order on whatsapp`) with a 50/50 traffic split.
- **Real-Time Visitor Identity Resolution:** Generates unique visitor IDs (`user_...`) and evaluates feature states directly against the Flagsmith Edge API (`https://edge.api.flagsmith.com/api/v1/identities/`), logging live identities in the Flagsmith dashboard.
- **Authentic D2C Storefront UI:** Includes interactive pack-size selection (`5 kg` at ₹249 vs. `10 kg Family Pack` at ₹479), dynamic pricing updates, verified buyer ratings, and trust badges.
- **Live Developer Telemetry Console:** Built-in experiment analytics drawer displaying real-time visit counts, conversion clicks (`buy_now_click`), and comparative CTR bar charts persisted via `localStorage`.
- **Instant Visitor Simulator:** Includes a **Simulate New Visitor** control to test randomized traffic allocation and variant switching on demand.

---

## 🛠️ Tech Stack
- **Frontend:** HTML5, CSS3 (Responsive Grid & Custom Properties), Vanilla JavaScript (ES6+)
- **Feature Management & A/B Testing:** Flagsmith Edge REST API (`button_color` multivariate flag)
- **Deployment & Hosting:** Vercel (Continuous Deployment via GitHub)

---

## ⚙️ How It Works
1. **Visitor Initialization:** When a user lands on the storefront (or clicks **Simulate New Visitor**), a unique identifier (`user_XXXXXX`) is generated.
2. **Flagsmith Evaluation:** The client sends a `GET` request to `/api/v1/identities/?identifier=<uid>` using the environment key.
3. **Variant Rendering:**
   - **Control (`buy_now`):** Renders a blue **Buy Now** CTA button and logs a Control impression.
   - **Treatment (`Order on whatsapp`):** Renders a green **Order on WhatsApp** CTA button and logs a WhatsApp impression.
4. **Conversion Tracking:** Clicking the CTA triggers the `buy_now_click` conversion event, updating the live CTR comparison bars and telemetry counters immediately.

---
