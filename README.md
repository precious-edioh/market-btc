# **MarketBTC – Bitcoin-Native Decentralized Marketplace**

A fully decentralized marketplace built on Stacks enabling **Bitcoin-settled commerce** with brand identity, direct sales, auctions, escrow-based bidding, and customer reputation.
MarketBTC empowers merchants to create provable on-chain brands, list products, run auctions, and build trust through verifiable reviews — all secured by Bitcoin.

---

## **🚀 Key Features**

* **Bitcoin-Settled Transactions:** All payments use STX with Bitcoin-secured finality through Stacks.
* **Brand Registration & Verification:** On-chain brand ownership with optional admin verification.
* **Direct Sales & Auctions:** Supports fixed-price listings and competitive auctions with automated escrow.
* **Trust & Reputation System:** Buyers can leave immutable reviews and ratings for purchased products.
* **Configurable Platform Fees:** Contract owner can earn fees per sale or auction.

---

## **📂 Repository Structure**

Recommended structure when placing this contract in an OSS repo:

```
/contracts
  ├── market-btc.clar
/docs
  ├── architecture.md
  ├── data-flow.md
/tests
  ├── market-btc.test.ts
/README.md
```

---

## **🧠 System Overview**

MarketBTC combines identity, commerce, payments, and trust into one Clarity smart contract:

| Component     | Purpose                                    |
| ------------- | ------------------------------------------ |
| Brands        | Registers verified merchant identities     |
| Products      | Direct-sale listings or auctionable items  |
| Auctions      | Manages bids, escrow, settlement & refunds |
| Reviews       | Immutable product feedback and ratings     |
| Platform Fees | Generates revenue for contract owner       |

---

## **🏗 Contract Architecture**

The contract is organized around five main modules:

### **1. Brand Management**

* Merchants register a brand (self-sovereign identity).
* Contract owner can verify brand authenticity.
* Ensures only registered brands can list products.

### **2. Product Listings**

* Supports direct sales with instant settlement.
* Owner receives proceeds minus a platform fee.
* Listings are immutable once sold (marked unavailable).

### **3. Auction Engine**

* Sellers create auctions with minimum price and duration.
* Bids escrow funds into the contract.
* Outbid bidders are automatically refunded.
* On completion: payout to seller + fee to owner, product locked as sold.

### **4. Reviews & Ratings**

* Buyers publish on-chain reviews (1–5 rating + comment).
* Public, tamper-proof trust layer for products/brands.

### **5. Read-Only Accessors**

* Query product, brand, auction, and review state without cost.

---

## **🔐 Data Structures**

| Map        | Key                        | Value                                |
| ---------- | -------------------------- | ------------------------------------ |
| `Brands`   | `principal`                | Brand metadata & verification status |
| `Products` | `uint` (product-id)        | Product details                      |
| `Auctions` | `uint` (product-id)        | Auction state & bid metadata         |
| `Reviews`  | `{ product-id, reviewer }` | Ratings & comments                   |

Additional state:

* `product-counter` → Generates incremental product IDs
* `platform-fee` → Stored as basis-points (e.g., 25 = 2.5%)

---

## **🔁 High-Level Flow**

### **Direct Sale**

1. Seller registers brand
2. Lists product
3. Buyer purchases and pays STX
4. Platform fee routed to contract owner
5. Product marked unavailable

### **Auction**

1. Seller creates auction listing
2. Bidders place escrowed bids
3. Outbid bidder refunded automatically
4. Auction ends → contract distributes funds
5. Product marked unavailable

### **Review**

1. Buyer calls `add-review` with rating and comment
2. Review stored immutably for public reference

---

## **🧪 Testing Recommendations**

It is strongly advised to include coverage for:

✅ Brand registration & verification
✅ Direct purchase transfers with correct fee logic
✅ Auction bidding, refund flow & settlement
✅ Review posting & retrieval
✅ Permission guards (owner-only actions, valid brand check)

Recommended frameworks:

* **Clarinet** (Stacks-native)
* **Jest + @hirosystems/clarinet-sdk** for integration tests

---

## **⚙️ Deployment & Upgrade Notes**

* Contract owner is set to `tx-sender` at deployment.
* Platform fee is updatable only by owner (future extension recommended).
* No dependency on external contracts; fully standalone.

---

## **📜 Future Extensions (Optional Roadmap)**

| Enhancement                                 | Description                                  |
| ------------------------------------------- | -------------------------------------------- |
| Escrow for direct sales                     | Add dispute/confirm delivery flow            |
| Brand NFTs                                  | Transferable, tradable brand identity        |
| Off-chain indexing using Hiro or OnChainKit | Faster marketplace UI                        |
| Multi-currency via SIP-010 tokens           | Support sUSDT, sBTC, or other SIP-010 assets |

---

## **👥 Contributing**

Contributions, issues, and feature requests are welcome.
Please open a PR or discussion before large changes for design alignment.

---

## **🛡 License**

MIT License unless project owners specify otherwise.
