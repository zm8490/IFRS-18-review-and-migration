# IFRS 18 Staff Training Guide
### Presentation and Disclosure in Financial Statements: what changes and how we migrate

---

## 1. Why this matters to you

IFRS 18 replaces IAS 1 and changes **how our income statement looks**, how we talk about performance, and what our ERP and reports must produce. It does **not** change how we recognise or measure anything. Revenue, costs and profit for the year stay the same. What changes is where items sit, which subtotals we show, and what we disclose.

| Key fact | Detail |
|---|---|
| Issued by IASB | April 2024 |
| Replaces | IAS 1 *Presentation of Financial Statements* |
| Effective date | Annual periods beginning on or after **1 January 2027** |
| Early adoption | Permitted |
| Transition | Retrospective: **2026 comparatives must be restated** |
| Also affects | IAS 7, IAS 33, IAS 34 and others |

**Who needs to know:** all finance and IT staff, and every manager who uses "operating profit" or "EBITDA" in a board pack, bank report or bonus scheme.

---

## 2. The five things that change

### 2.1 Five categories in the income statement

Every income and expense item must be placed in one of five categories:

| Category | What goes here (typical non-financial company) |
|---|---|
| **Operating** | The default. Everything not classified elsewhere: sales, cost of sales, selling, admin, R&D, impairment of operating assets, FX on trade items, and **unusual items** (they stay in operating) |
| **Investing** | Returns from investments held apart from main operations: share of profit of associates and joint ventures (accounted for using the *equity method*, see glossary), income on cash and bank deposits, rent from investment property, dividends and gains on financial investments |
| **Financing** | Interest on borrowings, bonds and similar debt, plus interest on other liabilities such as **lease liabilities and pension liabilities** |
| **Income taxes** | Tax expense under IAS 12 |
| **Discontinued operations** | As under IFRS 5 |

**Special rule for banks, insurers and investment companies:** if investing or lending is a "main business activity", some of those items move into operating. Group companies with a treasury or financing arm must assess this entity by entity.

**Foreign exchange (FX) differences** follow the item that caused them. FX on trade receivables is operating. FX on a USD loan is financing.

### 2.2 Two new mandatory subtotals

1. **Operating profit or loss**
2. **Profit or loss before financing and income taxes**

These are now defined by IFRS, so "operating profit" will mean the **same thing for every IFRS reporter**. Our current internal definition may differ, for example if we exclude impairment or restructuring costs today.

### 2.3 Management-defined performance measures (MPMs)

**In plain words:** if management publicly quotes its own version of profit, such as "Adjusted EBIT" or "Underlying operating profit", IFRS 18 calls it an **MPM**. It must then be explained and reconciled in the audited financial statements.

A measure is an MPM when all three apply:

- it is a **subtotal of income and expenses**,
- we use it in **public communications** outside the financial statements (annual report narrative, investor presentations, press releases), and
- it shows **management's own view** of performance and is **not** a subtotal that IFRS already requires.

**Not MPMs:**
- Ratios and non-P&L measures, such as gross margin %, free cash flow, return on capital or net debt.
- Subtotals IFRS already specifies, such as gross profit or operating profit.
- **EBITDA**, if calculated as operating profit before depreciation, amortisation and impairment tested under IAS 36 (the standard on impairment of assets). A different "EBITDA" may be an MPM.

For each MPM we must give, in **one note**:

- what it shows and why it is useful,
- how it is calculated,
- a **reconciliation** to the closest IFRS subtotal,
- the **tax effect** and **NCI effect** of each reconciling item (NCI, *non-controlling interest*, is the share of a subsidiary owned by outside shareholders),
- the reason for any change in definition.

**Practical impact:** these numbers are now **audited**, so each needs a written definition, a clear data source and controls.

### 2.4 Grouping items and "Other" lines

IFRS 18 sets principles for grouping items with **shared characteristics**:

- Material items with different characteristics must be **shown separately**, either on the face of the statements or in the notes.
- Labels such as **"Other expenses"** may still be used, but only when no more informative label is possible. When used, we must give **extra disclosure** about what the line contains.
- Operating expenses on the income statement are shown by **nature** (raw materials, staff costs, depreciation), by **function** (cost of sales, selling, admin), or a mix, whichever gives the most useful summary.

### 2.5 Nature disclosures when presenting by function

If we present expenses **by function**, one note must show the amounts of depreciation, amortisation, employee benefits, impairment losses (and reversals) and inventory write-downs (and reversals), and **which functional line** each sits in. Costing and payroll systems must be able to split these by function, which many ERPs do not do cleanly today.

---

## 3. Changes to other standards

**In plain words:** the cash flow statement, earnings per share and interim reports must line up with the new income statement.

| Standard | What changes | Our action |
|---|---|---|
| **IAS 7 Cash flows** | The indirect method starts from **operating profit**, not profit before tax | Rebuild cash flow template |
| **IAS 7** | For non-financial companies, interest and dividends **received** go to **investing**; interest and dividends **paid** go to **financing**. The current choices are removed | Update treasury reports; check covenant definitions |
| **IAS 33 Earnings per share** | Extra per-share figures ("adjusted EPS") allowed only if based on an IFRS subtotal or an MPM | Review adjusted EPS |
| **IAS 34 Interim reports** | MPM note required in interim reports. The first-year transition reconciliation is also required there | Plan for Q1 / H1 2027 |

---

## 4. Simple illustrative example

A manufacturing group, figures in thousands. **Net profit does not change.** Only the layout and subtotals change.

**Before (IAS 1, current style)**

| Line | Amount |
|---|---:|
| Revenue | 10,000 |
| Cost of sales | (6,500) |
| **Gross profit** | **3,500** |
| Selling and distribution | (900) |
| Administrative expenses | (680) |
| Restructuring costs | (120) |
| Other income (dividend 60, bank interest 40) | 100 |
| Share of profit of associate | 150 |
| **"Operating profit"** (our own definition) | **2,050** |
| Finance cost (bank loan 300, lease interest 50) | (350) |
| **Profit before tax** | **1,700** |
| Income tax | (500) |
| **Profit for the year** | **1,200** |

**After (IFRS 18)**

| Line | Category | Amount |
|---|---|---:|
| Revenue | Operating | 10,000 |
| Cost of sales | Operating | (6,500) |
| **Gross profit** | | **3,500** |
| Selling and distribution | Operating | (900) |
| Administrative expenses | Operating | (680) |
| Restructuring costs | Operating | (120) |
| **Operating profit** | | **1,800** |
| Share of profit of associate | Investing | 150 |
| Dividend income | Investing | 60 |
| Interest on bank deposits | Investing | 40 |
| **Profit before financing and income taxes** | | **2,050** |
| Interest on bank loan | Financing | (300) |
| Interest on lease liabilities | Financing | (50) |
| **Profit before income taxes** | | **1,700** |
| Income tax | Income taxes | (500) |
| **Profit for the year** | | **1,200** |

**What to notice**

- Our old "operating profit" of 2,050 included associate and investment income. Under IFRS 18, **operating profit is 1,800**, which is 250 lower.
- Any bonus, budget, bank covenant or board KPI linked to "operating profit" needs review.
- If management publicly quotes "Adjusted operating profit" of 1,920 (operating profit 1,800 plus restructuring 120), that is an **MPM**. The note must reconcile 1,920 to 1,800 and show the tax and NCI effect of the 120.
- The cash flow statement will start from 1,800, not 1,700.

---

## 5. Migration roadmap

2026 figures must be restated, and the year is almost over. So we restate 2026 using an **offline mapping bridge** (spreadsheet mapping of 2026 balances), while ERP changes go live in Q1 2027.

### Phase 1: Impact assessment (owner: Group Reporting)
- Map every P&L line and GL account to the five categories.
- Flag judgement areas: associates, treasury income, FX, lease and pension interest, fair value gains, hedging.
- For each legal entity, assess whether investing or financing is a **main business activity**.
- List all external KPIs and draft the **MPM inventory**.
- Decide nature vs function presentation.
- Size the gap between our current and new "operating profit".

### Phase 2: Chart of accounts (CoA) and ERP (owner: Finance Systems + IT)
The **CoA** is our master list of general ledger accounts.
- Tag each GL account with its **category** (Operating / Investing / Financing / Tax / Discontinued), or split accounts that mix categories (for example, one "finance income" account holding both deposit interest and FX).
- Separate **FX gains/losses** by source (trade, borrowings, investments).
- Ensure cost centres can report the section 2.5 items **by function**.
- Update consolidation, reporting packs and intercompany mapping.
- Rebuild statement, cash flow and interim templates.

### Phase 3: MPM identification and governance (owner: CFO office + Investor Relations)
- Collect every measure used in annual reports, investor decks, press releases and analyst calls.
- Keep, rename or drop each. Fewer MPMs means less disclosure and audit cost.
- Write a definition, calculation method and reconciliation for each.
- Build a process to compute **tax and NCI effects** per reconciling item.
- Get audit committee approval of the MPM policy.

### Phase 4: Restatement and transition reconciliation (owner: Group Reporting)
- Restate 2026 annual and interim comparatives.
- Prepare the required **line-by-line reconciliation** of the 2026 P&L from IAS 1 (as reported) to IFRS 18 (restated), in both the first annual and first interim financial statements.
- Agree the approach with external auditors **early**.

### Phase 5: Controls (owner: Internal Control + Internal Audit)
- Add controls over GL category tagging and new accounts.
- Add controls over MPM calculations and reconciliations.
- Update the accounting policy manual and close checklist.

### Phase 6: KPIs, covenants and contracts (owner: Treasury + HR + Legal)
- Review **loan covenants** that use "operating profit", "EBIT" or "IFRS as applied". Speak with banks early and, where needed, agree a **"frozen GAAP"** clause (covenants keep being tested under the old accounting rules) or amend definitions.
- Review **bonus schemes**, budgets and targets linked to operating profit.
- Review dividend policy, tax packs and regulator filings that use P&L subtotals.

### Phase 7: Communication (owner: CFO + Investor Relations)
- Brief the board and audit committee with a restated 2026 bridge.
- Brief banks and investors **before** the first IFRS 18 results.
- Key message: "**Net profit and cash are unchanged. Only presentation has changed.**"

### Phase 8: Training (owner: Finance L&D)
Tailor sessions for reporting, costing/FP&A, treasury, IT, operational managers (KPIs and bonuses) and the board (MPMs, covenants, messaging).

---

## 6. Suggested timeline

| Period | Milestone |
|---|---|
| Dec 2026 | Impact assessment, MPM inventory, auditor discussion, mapping signed off |
| Jan to Feb 2027 | Restate 2026 via offline bridge; covenant talks; board briefing |
| Q1 2027 | ERP/CoA changes live; dual-run old and new reports; test interim pack |
| Q1 / H1 2027 | First interim report under IFRS 18 with MPM note and transition reconciliation |
| Year-end 2027 | First full IFRS 18 annual financial statements |

**Pakistan note:** IFRS standards apply in Pakistan only after the **ICAP** (Institute of Chartered Accountants of Pakistan) recommends and the **SECP** (Securities and Exchange Commission of Pakistan) notifies them. Group Reporting must **confirm the ICAP/SECP adoption status and effective date for IFRS 18** before finalising this timeline.

---

## 7. Glossary

| Term | Meaning |
|---|---|
| **CoA** | Chart of accounts: the list of all general ledger accounts |
| **Equity method** | Accounting for an associate or joint venture by taking our share of its profit as one line |
| **Frozen GAAP** | Loan clause keeping covenant tests on the accounting rules in force when the loan was signed |
| **IAS 36** | Standard on impairment (write-down) of assets |
| **MPM** | Management-defined performance measure: management's own profit subtotal used publicly |
| **NCI** | Non-controlling interest: outside shareholders' share of a subsidiary |
| **Retrospective** | Applied to prior-year figures as if the rule had always applied |

---

## 8. Quick self-check quiz

1. Does IFRS 18 change our net profit? *(No. Only presentation and disclosure.)*
2. Where does share of profit from an associate go? *(Investing.)*
3. Where does interest on lease liabilities go? *(Financing.)*
4. Our investor deck shows "Underlying EBIT". What does IFRS 18 require? *(An MPM note with definition, reconciliation, tax and NCI effects.)*
5. Where does the indirect cash flow statement start? *(Operating profit.)*

---

## 9. Sources

- [IASB, IFRS 18 Presentation and Disclosure in Financial Statements](https://www.ifrs.org/issued-standards/list-of-standards/ifrs-18-presentation-and-disclosure-in-financial-statements/)
- [IASB news release, April 2024](https://www.ifrs.org/news-and-events/news/2024/04/new-ifrs-accounting-standard-will-aid-investor-analysis-of-companies-financial-performance/)

*This guide is a training summary. For accounting decisions, refer to the full standard and Group Reporting.*
