# BizPulse AI — 5-in-1 Smart SME Operations Hub

**Presidency University Programming Club — Hackathon Week 1**  
**Participant Mode:** Solo Developer  
**Live Demo Link:** *(Paste your GitHub Pages or Vercel URL here)*

BizPulse AI is an all-in-one, bilingual (**English & বাংলা**) web command center built to solve five critical operational challenges faced by Small and Medium Enterprises (SMEs).

---

## 1. Who Faces Each Problem & Why It Is Critical

1. **Cash Flow (Customers Pay Late):**
   * **Who faces it:** Local wholesalers, distributors, and retail shops selling goods on credit.
   * **Why it is critical:** Uncollected credit freezes working capital, preventing businesses from paying rent, employee salaries, and suppliers on time.
2. **Inventory (Stock Runs Out):**
   * **Who faces it:** Grocery stores, pharmacies, stationery shops, and e-commerce sellers.
   * **Why it is critical:** Empty shelves cause customers to buy from competitors immediately, resulting in lost revenue and damaged customer trust.
3. **Pricing (Sales Do Not Cover Costs):**
   * **Who faces it:** Small manufacturers, bakeries, clothing brands, and local workshops.
   * **Why it is critical:** Setting prices based only on unit production cost while ignoring fixed monthly overhead (rent, utilities) leads to financial loss even when sales volume is high.
4. **Sales (Leads Are Forgotten):**
   * **Who faces it:** Shopkeepers and solo founders tracking customer inquiries on loose paper or phone logs.
   * **Why it is critical:** Most buyers require a timely follow-up before making a purchase; forgotten leads hand ready customers directly to competitors.
5. **Customers (Complaints Are Missed):**
   * **Who faces it:** Online pages and customer support desks receiving high volumes of daily messages.
   * **Why it is critical:** Urgent complaints (damaged goods, wrong deliveries) get buried under routine questions, leading to negative reviews and lost repeat customers.
---

## 2. How My Website Solves Each Problem

All five solutions operate inside one unified, single-page dashboard (`index.html`) with live executive KPI summary cards and one-click **English / বাংলা** switching:

1. **Cash Flow Tracker:** Logs customer invoices, calculates **Total Owed**, **Overdue**, and **Paid** balances in real time, highlights overdue accounts in red, and allows one-click payment status updates.
2. **Inventory Alert System:** Tracks live stock quantities against custom reorder thresholds, simulates `-1 Sale` and `+10 Restock` actions, and displays red **REORDER** warnings automatically when stock runs low.
3. **Smart Price & Break-Even Calculator:** Computes profit per unit, recommends an optimal selling price based on a target profit margin, warns when a price causes a loss, and plots an interactive **Total Sales vs. Total Cost** break-even graph.
4. **Sales Lead Tracker:** Organizes prospective buyer inquiries in a digital pipeline, flags uncontacted buyers with `FOLLOW UP` buttons, and updates pending follow-up counts live.
5. **AI Smart Complaint Desk:** Uses bilingual (English & Bangla) keyword sentiment detection to classify incoming messages as `COMPLAINT`, `QUESTION`, or `PRAISE`, pins complaints to the top, and generates instant reply drafts.

---

## 3. Tech Stack, Tools & AI Disclosure

* **Tech Stack:** HTML5, Tailwind CSS, Vanilla JavaScript (ES6+), and Chart.js.
* **Storage:** Browser `localStorage` for instant client-side data persistence across page reloads, paired with a **Reset Demo** button for testing.
* **AI Assistance Disclosure (Rule #3):** Generative AI was used to assist with Tailwind CSS layout styling, bilingual UI translations, and customer reply template phrasing. All business formulas, state logic, and test cases were verified and customized by me, and I can explain every part of the codebase.
* **Third-Party Credits (Rule #4):**
  * [Tailwind CSS](https://tailwindcss.com) for responsive utility-first UI styling.
  * [Chart.js](https://chartjs.org) for rendering the interactive break-even line chart.
  * [Google Fonts](https://google.com) (`Inter` & `Hind Siliguri`) for English and Bengali typography.
---

## 4. How to Run & Test (One Example Per Problem)

### How to Run
* **Live Link:** Open the deployed GitHub Pages / Vercel URL in any modern web browser.
* **Local Run:** Download the repository/ZIP and double-click `index.html` to open it directly in Chrome, Edge, or Firefox (no server or installation required).

### Test Cases (1 Example Per Problem)
1. **Cash Flow:** In **Problem 1**, enter `"Metro Store"`, amount `"4500"`, status `"Overdue"`, and click **+ Add Invoice**. *Expected Result:* Total Owed and Overdue Cash increase by `Tk 4,500`, and the row appears highlighted in red.
2. **Inventory:** In **Problem 2**, click **-1 Sale** on *Notebooks (A4)* (starts at `7`, reorder threshold `10`). *Expected Result:* Stock drops to `6` and the red **REORDER** badge remains active.
3. **Pricing:** In **Problem 3**, enter Unit Cost = `50`, Fixed Costs = `10000`, Selling Price = `100`. *Expected Result:* Profit/Unit shows `Tk 50`, Break-Even Point shows `200 units`, and the Sales and Cost lines intersect at `200 u`.
4. **Sales Leads:** In **Problem 4**, enter `"Karim"`, `"01700-112233"`, `"Wants 50 units"` and click **+ Save Lead**. *Expected Result:* The lead appears with a blue **FOLLOW UP** button and increments *Pending Follow-Ups*.
5. **Complaints:** In **Problem 5**, enter `"Nusrat"` and `"My order arrived broken"` and click **Analyze & Add**. *Expected Result:* Automatically tagged `COMPLAINT`, pinned to the top of the list, and generates an apology/replacement reply draft.

---

## 5. Limitations & What I Would Build Next

* **Limitations:**
  * Data is stored in local browser storage (`localStorage`) rather than a multi-device cloud database.
  * Complaint classification relies on rule-based bilingual keyword matching rather than deep contextual NLP.
* **What I Would Build Next:**
  * Connect **Firebase** or **Supabase** for real-time multi-device cloud sync and user authentication.
  * Integrate automated **WhatsApp / SMS** payment reminders for overdue customer invoices.
