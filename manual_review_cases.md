# Edge-Case Manual Review & Action Framework

Below are 10 illustrative edge-case customer profiles from the dataset where metrics show conflicting behavior, requiring manual review rather than generic automated rules.

---

### Case 1: The Window Shopper with High Interest but No Recent Purchase
* **Customer ID Reference:** `CUST00623`
* **Metrics:** Recency: $108$ days (Poor), Frequency: $4$ (Moderate), Monetary: $\$1945.71$ (High), Ticket Count: $2.0$ (Low Friction), App Activity: $18$ (Very High Browsing).
* **The Conflict:** Their transaction data flags them as a lapsed or at-risk account ($108$ days since last purchase), but their app activity proves they are still highly engaged with your digital ecosystem ($18$ sessions in the past $30$ days). They are actively window-shopping but hesitating to finalize a purchase.
* **Resolution Action:** Do not offer a high-value sitewide discount code that could harm profit margins. Instead, trigger an automated browse-abandonment sequence highlighting product reviews, social proof, or a small, time-sensitive incentive ($\le 10\%$) specifically applied to the items they added to their cart or viewed most during those $18$ sessions.

---

### Case 2: The Premium Customer on the Brink of Churn Due to Friction
* **Customer ID Reference:** `CUST00075`
* **Metrics:** Recency: $3$ days (Excellent), Frequency: $9$ (Very High), Monetary: $\$6791.61$ (Top Tier), Ticket Count: $4.0$ (High Friction), App Activity: $10$ (Active).
* **The Conflict:** They look like an absolute rockstar customer based on recent purchases ($3$ days ago) and extraordinary lifetime value ($\$6791.61$), but they have compiled $4$ support tickets. This indicates a highly loyal advocate who is experiencing severe transactional or logistics breaks.
* **Resolution Action:** Suspend all generic marketing promotions, newsletter blasts, or automated upsells to this user immediately to avoid sounding tone-deaf. Flag this ID for direct, white-glove outreach from a senior customer support manager to resolve the underlying tickets manually, ensuring this premium account is preserved.

---

### Case 3: The Lapsed High-Value One-Hit Wonder
* **Customer ID Reference:** `CUST00856`
* **Metrics:** Recency: $135$ days (Lapsed), Frequency: $1$ (Low), Monetary: $\$2235.84$ (Very High), Ticket Count: $1.0$ (Low Friction), App Activity: $1$ (Dormant).
* **The Conflict:** They made a single massive order worth over $\$2200$ but completely abandoned the platform immediately after ($135$ days ago with an app activity score of $1$). They do not have significant support complaints to explain their departure.
* **Resolution Action:** This behavior suggests a corporate buyer, a one-off seasonal gift purchaser, or an unrecorded catastrophic first-delivery experience. Avoid broad win-back discounts. Route to marketing for an exclusive personalized email inquiry asking for product feedback, bundled with a premium VIP concierge invitation to incentivize a second purchase.

---

### Case 4: The High-Value Customer Who Went Silently Dark
* **Customer ID Reference:** `CUST00408`
* **Metrics:** Recency: $40$ days (Slipping), Frequency: $7$ (High), Monetary: $\$4155.91$ (High), Ticket Count: $4.0$ (Severe Friction), App Activity: $0$ (Total Drop-off).
* **The Conflict:** This customer has a solid transaction history ($7$ orders, over $\$4100$ in total value) but has stopped opening the app entirely ($0$ sessions in the past month) following a sequence of $4$ support complaints. They have completely disconnected from the digital platform.
* **Resolution Action:** Since digital push notifications or app banners will fail due to zero sessions, trigger an SMS or transactional direct email offering a personalized apology from the operations team. Combine this with a concrete confirmation that their issues have been resolved, alongside a high-value store credit ($\$50$) to rebuild brand equity.

---

### Case 5: The Lapsed Spender with Surprising Residual App Engagement
* **Customer ID Reference:** `CUST00051`
* **Metrics:** Recency: $210$ days (Severely Lapsed), Frequency: $4$ (Moderate), Monetary: $\$4444.30$ (High Tier), Ticket Count: $2.0$ (Moderate Friction), App Activity: $6$ (Lingering Presence).
* **The Conflict:** Based on standard RFM boundaries, a recency of $210$ days assigns them to a dead or dormant segment. However, they opened the application $6$ times in the last $30$ days. They still maintain interest in the brand despite not buying for nearly seven months.
* **Resolution Action:** This customer is evaluating competitive brands or waiting for a replacement cycle. Deploy a re-engagement survey asking, *"What can we improve?"* paired with an aggressive milestone win-back incentive ($20\%$ off their next purchase) to capitalize on their residual session traffic.

---

### Case 6: The Omnichannel or Unparsed Champion
* **Customer ID Reference:** `CUST00097`
* **Metrics:** Recency: $1$ day (Excellent), Frequency: $7$ (High), Monetary: $\$4703.46$ (High), Ticket Count: $2.0$ (Moderate), App Activity: $0$ (Unrecorded Activity).
* **The Conflict:** They ordered yesterday (Recency $= 1$) and are a clear high-value champion. However, their recorded digital session footprint is exactly $0$. This presents an apparent paradox where a customer purchases without digital tracking events.
* **Resolution Action:** This highlights an integration anomaly, an offline or phone-ordered purchase, or a clickstream tracking/cookie-blocking script issue. Do not treat them as an inactive user. Keep them in the **Champions** segment and flag their technical profile for your CRM systems engineering team to fix the data tracking mismatch.

---

### Case 7: The Silent Ghost Champion
* **Customer ID Reference:** `CUST00359`
* **Metrics:** Recency: $3$ days (Excellent), Frequency: $8$ (High), Monetary: $\$6332.55$ (Top Tier), Ticket Count: $0.0$ (Zero Friction), App Activity: $0$ (Unrecorded Activity).
* **The Conflict:** Similar to Case 6, this user bought three days ago and has an elite spend history ($\$6332.55$) with zero support issues, but shows absolute zero app or web sessions in the clickstream database.
* **Resolution Action:** They are highly satisfied but likely complete transactions via alternative channels (e.g., third-party integrations, subscription renewals, or direct links) or block script tracking. Maintain standard automated retention exclusion rules—they do not require expensive incentives because their organic lifetime value remains perfect.

---

### Case 8: The Lingering Dormant Account with Unresolved Friction
* **Customer ID Reference:** `CUST00302`
* **Metrics:** Recency: $148$ days (Lapsed), Frequency: $4$ (Moderate), Monetary: $\$2534.00$ (High), Ticket Count: $3.0$ (Friction), App Activity: $4$ (Low Lingering).
* **The Conflict:** Classified as Dormant due to a lack of purchase activity for $148$ days, yet they have logged into the application $4$ times this month. They are actively monitoring the app but are likely holding back due to their $3$ unresolved support tickets.
* **Resolution Action:** Execute a proactive recovery strategy. Have a support agent manually review their historical complaints and send a direct update via email confirming resolution. Attach a dedicated customer-satisfaction store credit to clear the historical friction block.

---

### Case 9: The High-Spend Regular Trapped in Support Escalation
* **Customer ID Reference:** `CUST00438`
* **Metrics:** Recency: $64$ days (Slipping), Frequency: $3$ (Low-Moderate), Monetary: $\$2466.39$ (High Average Order Value), Ticket Count: $3.0$ (High Friction), App Activity: $6$ (Active).
* **The Conflict:** This customer places very large individual orders (averaging over $\$800$ per transaction) but their recency is slipping past two months. They have opened $3$ support tickets and continue to browse the platform ($6$ sessions) looking for a resolution.
* **Resolution Action:** Their high average order value makes them an exceptionally valuable customer to protect. Prioritize them for a dedicated customer loyalty service call. Provide an option for a direct phone consultation or priority video support to resolve their concerns, saving the account before it fully transitions into a dormant status.

---

### Case 10: The High-Friction Loyalist
* **Customer ID Reference:** `CUST00901`
* **Metrics:** Recency: $35$ days (On the Line), Frequency: $4$ (Moderate), Monetary: $\$2025.21$ (Moderate-High), Ticket Count: $3.0$ (High Friction), App Activity: $9$ (High Browsing).
* **The Conflict:** Part of the core Loyal Customers segment, but their ticket count has spiked to $3.0$. They are actively using the application ($9$ sessions in the past month) but are running into repetitive service or delivery issues.
* **Resolution Action:** Offer a proactive service recovery incentive. Combine a direct support ticket check-in with a loyalty bonus (e.g., *"We noticed you've had a few issues lately, here are 500 bonus loyalty points as a thank you for sticking with us"*). This reinforces their membership value without relying on margin-eroding discount codes.
