# 🛍 Telegram Personal Shopper Commerce Bot Platform (PRD)

## 🧭 Overview

A scalable Telegram-based commerce platform that empowers **personal shoppers and small sellers** to automate sales, order tracking, and payments — without changing how they already sell via Telegram channels.

The bot integrates seamlessly into sellers’ channels, automatically enhances their posts with “Buy” and “Enquire” buttons, handles buyer checkout, and manages communication and payments between buyer and seller.

---

## 🎯 Goals

- **Enable Telegram sellers** to sell directly through their channels.
- **Simplify buyer checkout** with in-chat purchase flow.
- **Allow sellers to track and fulfill orders** through Telegram or a simple dashboard.
- **Offer SaaS-style monetization** (subscription or pay-per-use).
- **Support multi-tenant scaling** for thousands of sellers.

---

## 🧩 Core Components

### 1. Telegram Bots
- **Main Platform Bot** (`@ShopAssistantPlatformBot`)
  - Handles seller onboarding and subscription.
- **Seller Bots**
  - Created by sellers (via BotFather) and linked through the main bot.
  - Monitors seller’s channel posts and manages buyer interactions.

### 2. Backend
- Centralized backend (Node.js / NestJS or Express)
- Handles:
  - Webhooks (Telegram → backend)
  - Payment webhooks (ToyyibPay / Stripe)
  - State management for orders and chats
  - Role-based access and tenant separation

### 3. Database
- Firestore or DynamoDB (NoSQL)
- Key collections:
  - `sellers`
  - `products`
  - `orders`
  - `buyers`
  - `payments`
  - `messages`

### 4. Seller Dashboard (Next.js Web App)
- For order management, subscription tracking, and support messages.

---

## 👥 User Roles

| Role | Description |
|------|--------------|
| **Platform Admin** | Manages subscriptions, support, billing, and platform-wide configs. |
| **Seller (Personal Shopper)** | Runs their Telegram channel, posts products, manages orders. |
| **Staff/Admin Assistants** | Optional helpers who can manage orders or reply to buyers. |
| **Buyer** | Telegram user interacting with channel posts. |

---

## 🔁 End-to-End Flows

### 1️⃣ Seller Onboarding Flow

**Goal:** Link seller’s Telegram bot + channel to platform.

**Steps:**
1. Seller starts `/start` on Platform Bot.
2. Bot asks:
   - Business name
   - Email (optional)
   - Currency preference (MYR)
3. Bot instructs seller to:
   - Create new bot via [@BotFather](https://t.me/BotFather)
   - Send token to Platform Bot
4. Platform verifies token via `/getMe`.
5. Seller adds the new bot to their sales channel as **admin**.
6. Platform calls `/setWebhook` for the seller’s bot:
```

[https://yourapp.com/webhooks/](https://yourapp.com/webhooks/)<sellerId>

````
7. Seller completes setup.
8. (Optional) Bot sends subscription payment link.

---

### 2️⃣ Seller Daily Workflow

1. Seller posts product manually in their Telegram channel.
2. Seller Bot (admin) receives `channel_post` update.
3. Backend parses product caption (title, price, description).
4. Product is saved to DB:
```json
{
  "product_id": "P001",
  "seller_id": "S123",
  "message_id": 55,
  "title": "Chloé Gift Set",
  "price": 569,
  "currency": "MYR",
  "created_at": "2025-11-11T10:00:00Z"
}
````

5. Bot edits the message to add buttons:

   ```
   [💬 Enquire] [💸 Buy Now]
   ```
6. Seller continues posting as usual — zero friction.

---

### 3️⃣ Buyer Purchase Flow

**Triggered when buyer taps [💸 Buy Now]**

| Step | Description                                                                               |
| ---- | ----------------------------------------------------------------------------------------- |
| 1    | Buyer taps “Buy Now” on channel post                                                      |
| 2    | Bot opens private DM with buyer                                                           |
| 3    | Bot collects order details:<br> - Size<br> - Quantity<br> - Shipping method<br> - Address |
| 4    | Bot shows order summary for confirmation                                                  |
| 5    | Buyer confirms → `order_id` created (`status: pending_payment`)                           |
| 6    | Bot generates payment link (ToyyibPay/Stripe)                                             |
| 7    | Buyer pays ✅                                                                              |
| 8    | Payment webhook marks order as `paid`                                                     |
| 9    | Bot DMs buyer: “✅ Payment received”                                                       |
| 10   | Seller notified in staff group: “New paid order from @buyer123”                           |

---

### 4️⃣ Buyer Enquiry Flow

**Triggered when buyer taps [💬 Enquire]**

| Step | Description                                                      |
| ---- | ---------------------------------------------------------------- |
| 1    | Buyer taps “Enquire”                                             |
| 2    | Bot opens DM with buyer                                          |
| 3    | Buyer sends message                                              |
| 4    | Bot relays buyer message to seller’s staff group (mirroring)     |
| 5    | Seller/staff replies in group → Bot sends response back to buyer |
| 6    | All messages logged to DB under `messages` collection            |

---

### 5️⃣ Order Management Flow

**Seller side (via Telegram or dashboard):**

* `/orders` → list recent orders
* `/order <id>` → view details
* `/ship <id> <tracking>` → mark shipped
* `/cancel <id>` → cancel order
* Dashboard can show:

  * Buyer info
  * Shipping address
  * Payment status
  * Chat history

---

### 6️⃣ Payment & Subscription Flow

| Step | Action                                                             |
| ---- | ------------------------------------------------------------------ |
| 1    | Seller completes onboarding                                        |
| 2    | Bot sends subscription link (ToyyibPay/Stripe)                     |
| 3    | Payment webhook → backend verifies                                 |
| 4    | Seller record updated: `"plan": "pro", "expiry": "2025-12-11"`     |
| 5    | Cron job or webhook monitors expiry and disables service if unpaid |

#### Example Seller Record

```json
{
  "seller_id": "S123",
  "tg_user_id": 99999,
  "bot_token": "123456:ABC",
  "plan": "pro",
  "subscription_expiry": "2025-12-11",
  "channel_id": "-1008888",
  "staff_group_id": "-7777"
}
```

---

## 🧱 Database Schema Overview

### Sellers

| Field               | Type      | Description              |
| ------------------- | --------- | ------------------------ |
| seller_id           | string    | Primary key              |
| tg_user_id          | number    | Telegram user ID         |
| bot_token           | string    | BotFather token          |
| channel_id          | string    | Telegram channel ID      |
| staff_group_id      | string    | Group for staff replies  |
| plan                | string    | "free", "pro", "premium" |
| subscription_expiry | timestamp | Subscription end date    |

### Products

| Field      | Type      | Description      |
| ---------- | --------- | ---------------- |
| product_id | string    | Unique ID        |
| seller_id  | string    | Link to seller   |
| message_id | number    | Telegram message |
| title      | string    | Parsed title     |
| price      | number    | Price            |
| currency   | string    | MYR              |
| created_at | timestamp | When posted      |

### Orders

| Field            | Type      | Description                               |
| ---------------- | --------- | ----------------------------------------- |
| order_id         | string    | Unique order                              |
| seller_id        | string    | Seller reference                          |
| buyer_id         | string    | Buyer reference                           |
| product_id       | string    | Product reference                         |
| total            | number    | Total amount                              |
| status           | string    | pending_payment, paid, shipped, completed |
| shipping_address | string    | Address                                   |
| created_at       | timestamp | Created time                              |

### Messages (for mirrored chat)

| Field     | Type   | Description         |
| --------- | ------ | ------------------- |
| chat_id   | string | Order ID reference  |
| from      | string | "buyer" or "seller" |
| text      | string | Message content     |
| timestamp | number | Epoch time          |

---

## 🧑‍💼 Admin-only Features

| Feature              | Description                                                |
| -------------------- | ---------------------------------------------------------- |
| Mark product as sold | `/soldout <message_id>` → bot edits message `[❌ Sold Out]` |
| View all orders      | `/orders` or dashboard                                     |
| View order details   | `/order <id>`                                              |
| Mark shipped         | `/ship <id> <tracking>`                                    |
| Staff management     | `/addstaff @username`                                      |
| Manage subscription  | `/plan`                                                    |

---

## 💬 Buyer–Seller Chat (Relay System)

**Flow Logic:**

1. Buyer sends DM → bot forwards to seller’s staff group
   Example message:

   > 💬 @buyer123: “Is size M still available?”
2. Seller replies in group → bot relays reply to buyer’s DM.
3. All messages stored in `messages` collection.

**Benefits:**

* Admins can respond directly from Telegram.
* Buyers stay within Telegram DM context.
* Backend retains full conversation history.

---

## ⚙️ Architecture Diagram (Conceptual)

```
[Buyer Telegram] → [Seller Bot] → [Webhook / API Gateway]
                                    ↓
                             [Backend Services]
                                ├─ Orders Engine
                                ├─ Chat Relay
                                ├─ Payment Webhook
                                ├─ Subscription Manager
                                └─ Notification Hub
                                    ↓
                                [Database]
                                    ↓
                            [Seller Dashboard / Bot]
```

---

## 🔒 Permissions

| Action               | Buyer | Seller | Platform Admin |
| -------------------- | ----- | ------ | -------------- |
| View channel posts   | ✅     | ✅      | ✅              |
| Enquire / Buy        | ✅     | ❌      | ❌              |
| View orders          | ❌     | ✅      | ✅              |
| View buyer chat      | ❌     | ✅      | ✅              |
| Edit posts           | ❌     | ✅      | ❌              |
| Manage staff         | ❌     | ✅      | ✅              |
| Manage subscriptions | ❌     | ✅      | ✅              |

---

## 💰 Monetization Strategy

| Plan        | Price   | Features                                                   |
| ----------- | ------- | ---------------------------------------------------------- |
| **Free**    | RM0     | 1 channel, 10 products/day, manual payment                 |
| **Pro**     | RM25/mo | Unlimited products, ToyyibPay integration, analytics       |
| **Premium** | RM50/mo | Multi-channel support, white-labeled bot, priority support |

**Future Add-ons:**

* Multi-admin team access
* AI-powered buyer Q&A
* Sales analytics dashboard

---

## 🧠 Future Enhancements

* 🔍 Vector Search: semantic product discovery across sellers
* 🧾 Invoicing automation for buyers
* 🧑‍🎤 Influencer affiliate tracking
* 🧠 AI assistant for seller product description & Q&A
* 📦 Integration with delivery APIs (e.g., EasyParcel, NinjaVan)
* 🌐 Full web checkout (optional)

---

## 🧱 Tech Stack

| Layer         | Technology                                         |
| ------------- | -------------------------------------------------- |
| Backend       | Node.js / NestJS (TypeScript)                      |
| Bot Framework | Telegraf                                           |
| Database      | Firestore / DynamoDB                               |
| Frontend      | Next.js + Tailwind                                 |
| Payments      | ToyyibPay (MYR), Stripe (international)            |
| Hosting       | Vercel (dashboard), AWS Lambda / Railway (backend) |

---

## 🧩 MVP Milestones

| Phase       | Deliverable                                     | Target   |
| ----------- | ----------------------------------------------- | -------- |
| **Phase 1** | Seller onboarding + channel link + auto-buttons | Week 1–2 |
| **Phase 2** | Buyer checkout + ToyyibPay integration          | Week 3–4 |
| **Phase 3** | Chat relay (buyer↔seller)                       | Week 5   |
| **Phase 4** | Dashboard (orders view + subscriptions)         | Week 6–8 |
| **Phase 5** | Public beta launch                              | Week 9   |

---

## 📊 Success Metrics

| Metric                            | Target                            |
| --------------------------------- | --------------------------------- |
| Seller onboarding completion rate | >80%                              |
| Orders successfully paid          | >70% of initiated orders          |
| Avg. buyer response time          | <10 mins                          |
| Monthly retention                 | >60% sellers active after 30 days |

---

## 🧩 Appendix

**Key API Endpoints**

| Endpoint                        | Description                               |
| ------------------------------- | ----------------------------------------- |
| `POST /webhooks/:sellerId`      | Receives Telegram updates for seller bots |
| `POST /payment/webhook`         | Receives payment confirmations            |
| `GET /orders/:sellerId`         | Fetch orders for dashboard                |
| `POST /orders/:id/status`       | Update order status                       |
| `GET /sellers/:id/subscription` | Get seller plan info                      |

---

**Document version:** `v1.0`
**Last updated:** `2025-11-11`