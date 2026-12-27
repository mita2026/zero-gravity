# HisabKhata AI (হিসাবখাতা AI) — 5-in-1 Smart SME Operations Hub

**Presidency University Programming Club — Hackathon Week 1 Submission**  
**Live Demo Link:** *(Insert your GitHub Pages or Vercel link here)*

HisabKhata AI is a unified, bilingual (**English & বাংলা**) web dashboard built to solve five critical day-to-day operational bottlenecks faced by Small and Medium Enterprises (SMEs).

---

## 1. Who Faces Each Problem & Why It Is Critical

1. **Cash Flow (Customers Pay Late):**
   * **Who faces it:** Local wholesalers, B2B suppliers, and retail shops selling goods on credit.
   * **Why it is critical:** Delayed payments freeze working capital. Even with strong sales on paper, businesses struggle to survive when they lack liquid cash to pay rent, employee salaries, and suppliers on time.
2. **Inventory (Stock Runs Out):**
   * **Who faces it:** Grocery stores, pharmacies, stationery shops, and online retailers.
   * **Why it is critical:** When low stock goes unnoticed, shelves become empty. Customers immediately switch to competitors, resulting in lost revenue and reduced customer trust.
3. **Pricing (Sales Do Not Cover Costs):**
   * **Who faces it:** Small manufacturers, bakeries, clothing startups, and local workshops.
   * **Why it is critical:** Owners often calculate selling prices based only on unit material cost while ignoring fixed monthly overhead (rent, utilities, salaries). Selling high volumes below the break-even point accelerates financial loss.
4. **Sales (Leads Are Forgotten):**
   * **Who faces it:** Shopkeepers, sales agents, and service providers who note buyer inquiries on loose paper or phone logs.
   * **Why it is critical:** Interested buyers rarely purchase on their first inquiry. Forgetting to follow up hands ready-to-buy customers directly to competitors.
5. **Customers (Complaints Are Missed):**
   * **Who faces it:** E-commerce pages and customer support desks receiving dozens of daily messages.
   * **Why it is critical:** Urgent complaints (damaged items, wrong deliveries) get buried under routine questions. An ignored complaint leads to negative reviews and permanent customer churn.

---

## 2. How Our Website Solves Each Problem

All five solutions work together inside a single responsive dashboard (`index.html`) with live executive KPI cards, customizable shop branding, and one-click **English / বাংলা** language switching:

1. **Customer Invoice & Overdue Tracker:** Tracks all credit invoices, calculates **Total Owed**, **Overdue**, and **Paid** balances in real time, highlights overdue accounts in red, and supports one-click payment updates.
2. **Stock & Reorder Alert System:** Monitors live stock quantities against custom minimum thresholds, provides `-1` sale and `+10` restock simulation buttons, and triggers automatic red **REORDER** warnings.
3. **Smart Price & Break-Even Calculator:** Computes profit per unit, recommends a target selling price based on desired profit margin, warns if the price causes a loss, and renders an interactive **Total Sales vs. Total Cost** break-even line chart.
4. **Customer Lead & Follow-Up Tracker:** Replaces scattered paper notes with a structured pipeline that flags pending buyers (`FOLLOW UP`) and tracks contacted leads.
5. **Smart Inbox & Complaint Triage Desk:** Uses bilingual (English & Bangla) keyword sentiment detection to classify incoming messages into `COMPLAINT`, `QUESTION`, or `PRAISE`, pins complaints to the top, and generates an instant draft reply.

---

## 3. Tech Stack, Tools & AI Disclosure

* **Frontend Stack:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+), and Chart.js.
* **Data Persistence:** Browser `localStorage` API so entries remain saved across page reloads, paired with a one-click **Reset Demo** button.
* **AI Assistance Disclosure (Rule #3):** Generative AI was used to assist with responsive Tailwind CSS layout structuring, bilingual UI translation keys, and drafting the customer support reply templates. All business logic, break-even math formulas, state management, and testing were reviewed, customized, and verified by our team.
* **Third-Party Credits (Rule #4):**
  * [Tailwind CSS](https://tailwindcss.com) for utility-first styling.
  * [Chart.js](https://chartjs.org) for rendering the interactive break-even line chart.
  * [Google Fonts (Inter & Hind Siliguri)](https://google.com) for English and Bengali typography.

---

## 4. How to Run & Test (One Example Per Problem)

### How to Run
* **Option A (Live Link):** Open the deployed GitHub Pages / Vercel URL in any browser.
* **Option B (Local):** Download the repository/ZIP and double-click `index.html` to open it directly in Chrome, Edge, or Firefox (no installation required).

### Test Cases (1 Per Problem)
1. **Cash Flow Test:** Go to **1. Cash Flow**, enter `"Delta Store"`, amount `"6000"`, status `"Overdue"`, and click **+ Add Invoice**. *Result:* Total Owed and Overdue totals increase by Tk 6,000, and the invoice appears highlighted in red.
2. **Inventory Test:** Go to **2. Inventory**, click **-1** on *Document Folders* until stock drops to `10` (the minimum threshold). *Result:* The status badge switches from `OK` to red `REORDER`, and the top *Low-Stock Items* counter updates.
3. **Pricing Test:** Go to **3. Pricing**, set Unit Cost = `50`, Fixed Costs = `10000`, and Selling Price = `100`. *Result:* Profit/Unit shows `Tk 50`, Break-Even Units shows `200 units`, and the Sales and Cost lines intersect at 200 units on the chart.
4. **Sales Leads Test:** Go to **4. Sales Leads**, add `"Buyer D"`, `"01700-000009"`, `"Wants quote for 100 boxes"`. *Result:* The lead appears with a `FOLLOW UP` button. Clicking it marks the lead as `CONTACTED` and updates the counter.
5. **Complaints Test:** Go to **5. Support**, enter sender `"Tanvir"` and message `"আমার পার্সেলটা ভাঙ্গা এসেছে!"`, then click **Analyze Message**. *Result:* Tagged `COMPLAINT`, pinned to the top of the inbox, and auto-generates an apology/replacement draft reply.

---

## 5. Limitations & What We Would Build Next

* **Current Limitations:**
  * Data is stored locally in the user's browser (`localStorage`) rather than a centralized multi-user cloud database.
  * Complaint detection relies on rule-based bilingual keyword matching rather than deep contextual NLP.
* **What We Would Build Next:**
  * Connect a cloud backend (Firebase or Supabase) with user authentication for multi-device team access.
  * Integrate an LLM API via a secure serverless proxy for deeper sentiment analysis and automated WhatsApp/SMS invoice reminders.
