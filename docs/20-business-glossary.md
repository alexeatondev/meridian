# 20 — Business Glossary (plain language)

**Version 1.0 · 2026-12-15 · Audience:** engineers, testers, auditors and anyone new to investment management who works on or with Meridian.

Meridian is built for an asset manager's investment team, so the code, screens and docs use the industry's vocabulary. This glossary explains that vocabulary in plain words and says **where each idea shows up in Meridian**. It explains concepts; the short labels on each screen are explained by the in-app info bubbles (`config/glossary.yaml`), and the two use the same definitions.

How to read it: terms are grouped by topic and ordered so that earlier terms help explain later ones. **Bold** words inside a definition have their own entry. Section 12 lists the abbreviations.

> Regulatory descriptions here are a simplified orientation, not legal advice (see doc 04 and doc 18).

---

## 1. The big picture in one paragraph

An **asset manager** invests other people's money according to written rules. Meridian manages a series of **target-date funds**: one fund per expected retirement year (**vintage**). Each month, AI **agents** do the analysis a research team would do (read the economy, forecast returns, propose portfolios, debate them and vote), while ordinary code computes every number and a rule engine checks every proposal against the **Investment Policy Statement (IPS)** and the regulations. People then approve or reject the proposals, turn approved ones into **trade lists**, and send those to the firm's trading system. Every step is written to a tamper-evident **decision ledger** so auditors and regulators can see who decided what, when and why. Today it runs in **shadow mode**: nothing is actually traded.

---

## 2. Industry basics

| Term | Meaning | In Meridian |
|---|---|---|
| **Asset manager** | A firm that invests money on behalf of clients (individuals, retirement plans, institutions) for a fee. | The kind of firm Meridian is built for. |
| **Institutional investor** | A large organization investing at scale, such as a pension plan, endowment, insurer or a fund company. | Meridian's users work for one. |
| **Portfolio** | The collection of investments held for a goal. | Each fund in the series is a portfolio. |
| **Portfolio manager (PM)** | The person accountable for a portfolio's positioning and trades. | The **Portfolio Manager** workspace; PMs approve proposals and trade lists. |
| **Security** | A single tradable investment: a stock, a bond, a fund share, an ETF. | Level 5 of the asset hierarchy; the **security master** lists them. |
| **Stock (equity)** | A share of ownership in a company. Higher expected return, larger swings. | The "Equity" asset group. |
| **Bond (fixed income)** | A loan to a government or company that pays interest and returns the principal at maturity. Lower expected return, smaller swings. | The "Fixed income" asset group. |
| **Real assets** | Investments in physical things or things whose value tracks inflation: real estate (REITs), commodities, inflation-protected bonds. | The "Real assets" asset group. |
| **Cash / T-bills** | Very short-term, very safe holdings such as US Treasury bills. Used as the "risk-free" yardstick. | The "Cash" asset class; the T-bill rate is the base for the **Sharpe ratio**. |
| **Asset class** | A group of investments that behave alike (e.g. US large-cap stocks, US core bonds). Portfolios are built by deciding how much goes into each. | 13 asset classes in the pilot (e.g. US Large Cap Equity, US High Yield, Short-Term TIPS). |
| **Weight** | The share of a portfolio in one holding or asset class, in %. Weights add up to 100%. | Every allocation table. |
| **Percentage points (pp)** | The difference between two percentages. 40% → 42% is +2pp (a 5% relative increase). | Tilts, gaps and changes are shown in pp. |
| **Basis point (bp)** | One hundredth of a percentage point (0.01%). 50 bp = 0.5%. | The **ETF cash buffer** is set in bp. |
| **Return** | The gain or loss on an investment over a period, in %. | Home screen **cumulative returns** (1W, MTD, QTD, YTD, 1Y). |
| **MTD / QTD / YTD** | Month-, quarter-, year-to-date: from the start of the current period until today. | Returns columns. |
| **Benchmark** | The yardstick a portfolio is measured against. For Meridian's funds it is the **glide path**; for some views a global 60/40 **market proxy**. | Risk and performance tables. |
| **60/40** | A classic portfolio of 60% stocks and 40% bonds, often used as a simple benchmark. | Board memo comparison; market proxy. |
| **Market capitalization (market cap)** | A company's total stock-market value: shares outstanding × share price. | **% of market cap** owned on Look-through. |
| **Market-cap weighting** | Holding each stock in proportion to its market cap, as most index funds do. | The **market** column on the PM Home compares Meridian with the global market-cap mix (MSCI ACWI IMI). |
| **Index** | A rules-based list of securities that represents a market (e.g. S&P 500). | Benchmarks and proxies. |
| **Active vs passive management** | Passive funds track an index; active funds pick securities or tilt to try to beat it. Hybrid funds mix both. | **Management style** per fund (Active, Passive, Hybrid). |

## 3. Funds and products

| Term | Meaning | In Meridian |
|---|---|---|
| **Mutual fund** | A pooled investment registered with the SEC that many investors buy shares of; priced once a day. Governed by the **1940 Act**. | Product line **MTRS** (Meridian Target Retirement Funds). |
| **Collective investment trust (CIT)** | A pooled fund run by a bank or trust company, offered mainly to retirement plans such as 401(k)s. Often cheaper than a mutual fund; regulated by banking rules and **ERISA**, not the 1940 Act. | Product line **MTRT** (Meridian Target Retirement Trust). |
| **Product line** | A family of funds sold the same way. | Mutual funds vs CITs; most screens have an All / Mutual funds / CITs toggle. |
| **ETF (exchange-traded fund)** | A fund that trades on a stock exchange during the day, like a stock. | ETFs are held by some funds and used as **proxies**; they get the **cash buffer** and whole-share **lot rounding**. |
| **Target-date fund** | A fund built for people retiring around a given year. It starts growth-oriented and becomes more conservative as that year approaches, automatically. | The pilot: Meridian Target Retirement Series. |
| **Vintage** | The target year in a target-date fund's name (2030, 2035 … 2070). | Nine vintages; each has a mutual fund and a CIT. |
| **Years to target** | How far a vintage is from its target year (negative once past it). | Drives where a fund sits on its glide path. |
| **Fund of funds (FoF)** | A fund whose holdings are other funds rather than individual securities. | The pilot funds are mostly funds of funds. |
| **Fund of sleeves** | A fund split into separately managed parts (**sleeves**), each with its own guidelines and manager. | Supported in the design (doc 02 §3). |
| **Sleeve** | A slice of a portfolio managed to its own mandate (e.g. "US equity sleeve"). | Portfolio graph node type. |
| **Mandate** | The written instructions for managing a portfolio or sleeve: objective, benchmark, limits. | Portfolio graph node; mandates are on the blocked list until example documents arrive (doc 03). |
| **Building block** | One underlying fund or ETF that a fund of funds holds to get exposure to an asset class. | Rows in fund drill-downs and look-through. |
| **Separately managed account (SMA)** | A portfolio owned directly by one client and run by a manager, rather than a pooled fund. | Portfolio graph `FundHolding` type. |
| **Net asset value (NAV)** | A fund's total value (holdings + cash). NAV per share is what one share is worth. | Fund pages; example data until custodian files are loaded. |
| **Share / unit** | One slice of ownership in a fund. | Positions and fills. |
| **Fiscal year end** | The date a fund's accounting year closes; annual and semiannual reports and filings key off it. | Set per fund on Regulations; obligations follow it. |

## 4. Policy and governance (who decides, and within what rules)

| Term | Meaning | In Meridian |
|---|---|---|
| **Investment Policy Statement (IPS)** | The governing document for a portfolio: goals, risk limits, allowed investments, rebalancing rules and who approves what. Everything else must fit inside it. | `policies/ips/` (text) and `policies/target_date_series.yaml` (policy as code); versioned on the **Policy** screen. |
| **Policy as code** | The IPS's limits written as machine-readable rules so software can check them automatically and identically every time. | YAML rules compiled and enforced by the compliance engine. |
| **Glide path** | The planned mix of stocks, bonds and other assets for each vintage by years to retirement: mostly stocks when retirement is far off, shifting toward bonds and cash as it nears. | The IPS glide path is the strategic policy; charts on Console → Glide path and Policy → Glide paths. |
| **Named glide path** | An alternative glide path the Investment Committee approves and assigns to particular funds. | Policy → Glide paths; IPS bands move with it. |
| **Glide-path adjustment** | A temporary, approved shift in a vintage's glide-path mix that stays within the IPS bands. | Requested in a table, decided once by the Investment Committee, then fed into the next agent run. |
| **Roll-down** | How often a fund steps along its glide path (monthly, quarterly …). Between steps its target stays fixed. | Per-fund setting in `config/trading.yaml`. |
| **IPS bands** | How far a fund may sit from its glide path: ±3pp per asset class and ±5pp for total equity. Bigger moves need an IPS amendment. | Checked on every proposal and trade list. |
| **Investment Committee (IC)** | The senior group that approves investment policy, the glide path and major changes. | The `investment_committee` permission. |
| **Board / trustees** | The people with legal oversight of a fund (a fund board for mutual funds, a bank trustee for CITs). | Audience for the **board memo**. |
| **Board memo** | A plain-language summary of a run's recommendation for the board or IC: allocation, rationale, risks, compliance statement. | Produced each run (`board_memo.md`); see `docs/sample-run-board-memo.md`. |
| **Proposal** | The agents' recommended weights for a vintage in a run. Approving a proposal does **not** trade. | Console → Proposals. |
| **Approval** | A named person's recorded decision (approve or reject, with a reason). | Needs the **Approver** permission; written to the ledger. |
| **Segregation of duties (SoD)** | No one person should both request and approve the same thing, so a single mistake or bad actor can't push a change through alone. Also called the "four-eyes" principle. | Enforced by user ID: you can't approve your own request, and one person can't decide the same vintage twice in different roles. |
| **Autonomy level** | How much the system may do without a human (from analysis only to acting within limits). | Set per pipeline by an AI governance committee (doc 04 GOV-3); the pilot is fixed at L3 in shadow mode: agents propose, a human approves each proposal. |
| **Kill switch** | A control that immediately stops new runs and freezes approvals. | Designed; not built yet. |
| **Change control** | The process for approving changes to models, code and policy before they affect portfolios. | Pull requests, tests and code-owner review; agents can only propose changes. |
| **Model risk** | The risk that a model (including an AI model) is wrong or misused and causes bad decisions. Regulators expect it to be managed. | Why agents never compute numbers, outputs are schema-checked, and deterministic fallbacks exist. |
| **Shadow mode** | Running the system alongside the real process without letting it move money, to prove it works. | The pilot's mode: trade lists and approvals are real records, but nothing is sent to brokers. |
| **Parallel run** | Running the new process next to the existing one for a set period and comparing results before switching over. | At least two quarters before production (doc 03). |

## 5. How the agents build a portfolio (the monthly run)

| Term | Meaning | In Meridian |
|---|---|---|
| **Agent** | An AI worker given one role, instructions (`AGENT.md`), skills and read-only tools. It supplies judgment and writing; code supplies the numbers. | `agents/` folder; 50 agent sessions per run. |
| **Run** | One end-to-end pass of the pipeline for a month-end date, producing proposals, a board memo and ledger records. | `agent-run` workflow; listed in the run picker. |
| **Strategic asset allocation (SAA)** | The long-term target mix of asset classes, reviewed periodically. The paper's pipeline produces it. | What each run proposes, per vintage. |
| **Tactical asset allocation (TAA)** | Short-term deliberate deviations from the strategic mix to take advantage of conditions. | **Tilts**; a TAA pipeline is in the design. |
| **Macro regime** | A label for the economic backdrop: expansion, late-cycle, recession or recovery. | The `macro-regime` agent reviews a rule-based classifier built on FRED data. |
| **Capital market assumptions (CMAs)** | Forecasts of each asset class's long-term (10-year) return, risk and how they move together. The foundation of portfolio construction. | Research → CMA tab; `asset-class-analyst` agent. |
| **CMA methods** | Different ways to forecast returns: **historical** (past average), **equilibrium** (what market prices imply), **building block** (dividend yield + growth + inflation + valuation change), **CAPE yield** (inverse of the Shiller P/E), **yield based** (bond yield minus expected defaults) and **regime adjusted**. | Each asset class gets several estimates. |
| **CMA judge** | An agent that weighs the methods' estimates into one forecast, with a reason. Code keeps the result inside the methods' range. **Auto-blend** is the plain average shown for comparison. | "Judge − blend" column. |
| **CAPE (Shiller P/E)** | Price divided by 10-year average inflation-adjusted earnings; a valuation gauge. High CAPE → lower expected stock returns. | Manual input (`config/manual_inputs.yaml`). |
| **Covariance / correlation** | How assets move together. Correlation runs from −1 (opposite) to +1 (in step); covariance is the same idea scaled by each asset's volatility. Low correlation is what makes diversification work. | Computed by code (shrinkage estimator) and used by every risk number. |
| **Portfolio construction (PC) method** | A recipe for turning forecasts and risk into weights, usually an **optimizer**. Different recipes reflect different beliefs. | Seven methods: glide-path neutral, max Sharpe tilt, min variance tilt, Black-Litterman tilt, max diversification tilt, risk budget tilt, and the adversarial diversifier. |
| **Optimizer** | Math that finds the weights that best meet a goal (e.g. highest return per unit of risk) subject to limits. | `src/meridian/analytics/optimizers.py`. |
| **Mean-variance / max Sharpe** | Choose weights that give the best expected return for the risk taken. | `max_sharpe_tilt`. |
| **Minimum variance** | Choose the weights with the lowest expected volatility. | `min_variance_tilt`. |
| **Black-Litterman** | Start from market-implied returns and blend in the forecaster's views, which avoids extreme weights. | `black_litterman_tilt`. |
| **Risk parity / risk budgeting** | Size positions by how much risk each contributes rather than by dollars. | `risk_budget_tilt`. |
| **Adversarial diversifier** | A deliberately contrarian method that proposes a portfolio unlike the others, to widen the debate. | Usually voted lowest; that is expected. |
| **Peer review** | Each method's agent critiques two other proposals. Assignments are random but recorded. | `pc-review.assignments` record. |
| **Borda vote** | A ranked vote: each agent gives 3, 2 and 1 points to its top three and −2 to the weakest, never itself. | "Vote points" in Agent votes. |
| **Shortlist / revision** | The top three proposals may soften or blend their tilts after reading the reviews; code re-checks compliance. | Revision step in the strategy review. |
| **Chief Risk Officer (CRO) agent** | A neutral agent that flags each proposal's risk (none, watch, concern) but never votes. | Risk officer column. |
| **Chief Investment Officer (CIO) agent** | Picks how to combine the shortlisted proposals into the final recommendation per vintage. | Code rejects any choice with a compliance FAIL. |
| **Ensemble** | A blend of several methods' portfolios, which is usually more robust than any single method. | The CIO's pick, e.g. `inverse_tracking_error`. |
| **Dissent** | Minority or opposing views recorded alongside the decision so reviewers see the disagreement. | Carried into the CIO input and the board memo. |
| **Deterministic fallback** | If the AI is off, fails or runs out of budget, a documented rule makes the decision instead and the ledger says so. | Recorded as `offline-deterministic`. |

## 6. Positioning: where a fund sits versus its targets

| Term | Meaning | In Meridian |
|---|---|---|
| **Neutral (glide-path) target** | The fund's glide-path weights on its roll-down date, including approved adjustments, with no tilts. | Neutral table in Trading. |
| **Strategic table** | A PM-set target for a fund: either the glide path or custom weights totalling 100%. | Trading → allocation tables. |
| **Previous close** | The fund's actual weights at last night's market close. Investing new money at this mix keeps the fund as it is. | Cashflow allocation option. |
| **Approved proposal table** | The asset-class weights PM and Risk approved for the vintage, split down to the fund's securities. | Trading table; rebalance target. |
| **Tilt** | A deliberate over- or underweight versus the glide path. | Shown blue (over) or orange (under); Trading → Tilts. |
| **Security tilt** | A tilt on one security within a fund, funded proportionally from the other holdings. | Tilts table, levels 1–5. |
| **Drift** | How far holdings have moved from target, usually because markets moved rather than because anyone traded. | Drift columns; triggers rebalancing. |
| **Gap / Δ vs target** | Weight held minus target weight. | PM Home and trade impact views. |
| **Off target** | The share of the fund that would need to trade to match the target exactly (0% = on target). | Trade impact "now → after". |
| **Asset hierarchy (levels 1–5)** | L1 asset group, L2 region, L3 developed vs emerging, L4 size/sector, L5 security. Changes at a higher level apply first. | `config/hierarchy.yaml`; glide-path and tilts tables. |
| **Developed vs emerging markets** | Mature economies (US, Europe, Japan) vs faster-growing, less established ones (e.g. China, India, Brazil). | Level 3 of the hierarchy. |
| **Security line-up** | Which securities a fund uses for each asset class and how the class is split between them. | Trading → Security line-up. |
| **Exclusion** | A security a fund must not buy. | Trading settings; cashflows skip it. |
| **Exit** | Selling a whole position, in one fund or across many. | `EX-` trade lists. |
| **Look-through** | Seeing through a fund of funds to the individual securities its building blocks hold. | Look-through & search; who holds a ticker. |
| **Proxy** | A public ETF or index fund used to stand in for a holding that has no public prices or holdings. | Labelled wherever used; must be replaced by real data before production. |

## 7. Risk and performance measures

| Term | Meaning | In Meridian |
|---|---|---|
| **Volatility (total risk)** | How much a portfolio's value is expected to swing in a typical year (one standard deviation). Roughly two years in three land within ± this of the expected return. | Fund risk. |
| **Tracking error (active risk)** | How much a fund's return is expected to differ from its benchmark (here the glide path) in a typical year. | The key measure for tilts. |
| **Risk budget** | The most tracking error a vintage may take. The IPS sets the ceiling; changing a vintage's budget needs two approvals. | Risk budget used, warning at 80%. |
| **Value at Risk (VaR 95)** | A loss that should not be exceeded in 19 months out of 20 under normal conditions. Real markets have "fat tails", so check stress tests too. | Fund risk. |
| **Maximum drawdown** | The largest fall from a peak to a later low. Shows what a bad stretch felt like. | Simulated max drawdown per vintage in the board memo. |
| **Stress test / scenario** | Applying a past crisis (2008, COVID, 2022) or a hypothetical shock to today's weights to see the loss. | Risk → Stress tests (12 historical, 7 hypothetical). |
| **Sharpe ratio** | Return above cash per unit of volatility. Higher is better. | Candidate metrics. |
| **Sortino / information ratio** | Sortino counts only downside swings as risk. Information ratio is extra return per unit of tracking error. | Performance tables. |
| **Diversification** | The share of risk that disappears because holdings don't move together. | Fund risk. |
| **Risk contribution (% of risk)** | Each holding's share of total risk. A holding whose risk share is far above its weight concentrates risk. | Fund risk drill-down. |
| **Factor / factor model** | A common driver of returns (equity market, interest rates, credit, inflation …). A factor model explains a portfolio's risk by its exposure to each. | Risk → Factor risk. |
| **Beta (β)** | How strongly something moves with a factor or the market. β 0.8 means a 0.8% move for a 1% factor move. | Factor exposures; beta vs market. |
| **Alpha** | Return above what market exposure (beta) would explain. | Performance tables (hypothetical). |
| **Duration** | A bond portfolio's sensitivity to interest rates. Duration 6 ≈ a 6% fall if rates rise 1pp. | Effective duration. |
| **Credit spread / spread duration** | The extra yield a riskier borrower pays over government bonds, and how sensitive the portfolio is to that extra yield changing. | Credit spread duration. |
| **Yield curve** | Interest rates on government bonds across maturities; its slope (10-year minus 2-year) is a classic economic signal. | US Treasury data feeds the macro regime. |
| **High yield** | Bonds from lower-rated borrowers that pay more interest for more default risk. | US High Yield asset class. |
| **TIPS** | Treasury Inflation-Protected Securities: US government bonds whose principal rises with inflation. | Short-Term TIPS asset class. |
| **Liquidity** | How quickly and cheaply something can be sold without moving its price. | Liquidity-capped tranche templates; illiquid-holdings limits. |
| **Hypothetical / back-tested performance** | Returns computed by applying weights to past data rather than from real trading. Useful but must be labelled as such. | Fund returns on Home and memo figures are hypothetical. |

## 8. Trading and implementation (turning decisions into orders)

| Term | Meaning | In Meridian |
|---|---|---|
| **Cashflow** | Money coming into a fund (**subscriptions**, investors buying) or going out (**redemptions**, investors selling). | Uploaded from Excel/CSV or entered by hand; API later. |
| **Net flow** | Subscriptions minus redemptions for the day. Positive is invested; negative is raised by selling. | Trading. |
| **Pro rata** | Split in proportion to existing weights. | How cashflows are spread across holdings. |
| **Rebalance** | Trading a fund back to its target mix after drift. | Rebalance trade lists. |
| **Order / ticket** | An instruction to buy or sell a quantity of one security. | Single-security tickets. |
| **Trade list** | A set of orders prepared together for one or more funds, reviewed and approved before sending. Starts as a draft. | Trading → Trade lists (`TL-`, `EX-`). |
| **Pre-trade / post-trade compliance** | Checking the portfolio *as it would look after* the trades before sending them (pre-trade), and checking actual holdings after (post-trade). | IPS and regulation checks on every trade list; a FAIL blocks approval. |
| **Dry run / impact view** | Showing what a trade list would do (now vs after) without saving anything. | **See the impact**; **Simulations**. |
| **Tranche** | One dated slice of a large order, so it is traded over several days. | Tranche plans; must total 100%. |
| **Calculation template** | A named, approved rule that splits orders into tranches (e.g. "20% a day" or "at most 10% of average daily volume"). | Needs a second person's approval per version. |
| **Average daily volume (ADV)** | How much of a security normally trades per day; used to avoid trading too large a share and moving the price. | Liquidity-capped templates (example figures for now). |
| **Lot rounding** | Rounding to whole shares or a minimum lot. Meridian rounds ETF and stock sells up and buys down. | Trade quantities. |
| **ETF cash buffer** | A small part of each ETF buy left in cash so a price move before settlement can't overdraw the account. | 50 bp example. |
| **Settlement** | The exchange of cash and securities after a trade (usually one business day later for US stocks and ETFs). | Reason for the cash buffer. |
| **Fill** | Confirmation that an order (or part of it) executed, at what quantity and price. | Fills file or "mark all filled"; booked to positions. |
| **Order management system (OMS)** | The firm's software that receives orders, runs final compliance and routes them for execution. | **Charles River** (mock import file for now). |
| **Charles River (CRD)** | A widely used OMS. | Meridian exports an import file in its layout. |
| **Routing / destination** | Where each order is sent for execution, by security type. | Mutual fund orders → SS&C; CIT orders → State Street; ETFs, stocks, bonds → internal trading desk. Changing a route needs the Trade route manager permission. |
| **Transfer agent (TA)** | The firm that keeps the record of who owns a fund's shares and processes purchases and redemptions. | SS&C (formerly DST) for mutual funds; source of cashflow data. |
| **Custodian** | The bank that holds a fund's assets safely and reports official positions and cash. | State Street for the CITs; source of positions data. |
| **IBOR / ABOR** | Investment Book of Record (the investment team's real-time view of positions) and Accounting Book of Record (the official accounting view). | Real IBOR feed is on the blocked list. |
| **Trading desk** | The team that executes orders in the market. | Destination for ETF, stock and bond orders. |
| **Redemption in kind** | Paying a redeeming investor with securities instead of cash. | Blocked until an in-kind policy exists. |
| **Derivatives (futures, options, swaps, FX forwards)** | Contracts whose value depends on another asset; used to hedge or adjust exposure cheaply. Carry leverage and counterparty risk. | In the design (overlay pipeline); not built. |
| **Margin / collateral** | Cash or securities posted to cover potential losses on derivatives. | Not built. |
| **Capital call** | A private-markets fund asking investors to send money they committed earlier. | Not built. |
| **Security master** | The reference list of every security with its identifiers and attributes (type, asset class, ticker). | `config/trading.yaml`; Security line-up can add securities. |
| **Ticker / identifiers** | Short market symbols (VOO, BRK-B) and formal IDs (CUSIP, ISIN) that identify a security. | Search and data matching. |

## 9. Regulation and compliance

| Term | Meaning | In Meridian |
|---|---|---|
| **SEC** | US Securities and Exchange Commission, the main regulator of investment advisers and funds. | Regimes in `regimes/`. |
| **FINRA** | The self-regulatory body that oversees broker-dealers. | Broker-dealer regime pack. |
| **Registered investment adviser (RIA)** | A firm registered under the **Investment Advisers Act of 1940** to give investment advice for pay; it owes clients a fiduciary duty. | `sec_ria` entity profile. |
| **Fiduciary duty** | The legal duty to act in the client's best interest, with care and loyalty. | Why approvals carry reasons and records are kept. |
| **Investment Company Act of 1940 ("1940 Act", ACT 40)** | The law governing mutual funds: diversification, limits on owning other funds, liquidity, derivatives and reporting. | `ICA40` regulation tag. |
| **Diversification rule (75-5-10)** | For a "diversified" fund, 75% of assets must be spread so no issuer is more than 5% of the fund or 10% of the issuer's voting shares. | Control kind `diversified_75_5_10`. |
| **12(d)(1)** | 1940 Act limits on one fund owning other funds. | Control kind `max_unaffiliated_fund`. |
| **Rule 22e-4 (liquidity)** | Mutual funds must run a liquidity risk program and cap illiquid holdings at 15%. | Control kind `max_illiquid`. |
| **Rule 18f-4 (derivatives)** | Limits a fund's derivatives risk, measured with **VaR**. | Needed once derivatives are in scope. |
| **ERISA** | The US law protecting workplace retirement plans; managers of plan assets are fiduciaries with strict rules on conflicts. | `ERISA` tag; applies to the CITs. |
| **OCC 12 CFR 9.18** | The banking rule for collective investment funds (CITs) run by national banks. | `OCC_CIT` tag. |
| **CFTC Rule 4.5** | Lets a registered fund use limited futures and swaps without registering as a commodity pool operator. | `CFTC45` tag. |
| **UCITS / AIFMD / NI 81-102 / SFC** | Fund rulebooks in the EU (UCITS for retail funds, AIFMD for alternative funds), UK (FCA COLL), Canada and Hong Kong. | International regulation tags. |
| **Books and records (Rule 204-2)** | Advisers must keep specified records (decisions, communications, trades) for set periods, typically at least 5–6 years. | The decision ledger; 6-year retention applied. |
| **WORM** | Write once, read many: storage that can't be changed or deleted, required for some regulated records. | Planned (S3 Object Lock); not built. |
| **Chief Compliance Officer (CCO)** | The officer responsible for the firm's compliance program. | `chief_compliance_officer` permission; production needs a named human CCO. |
| **Agentic Compliance Officer** | An AI agent that drafts the compliance narrative. It never decides compliance; the rule engine does. | `compliance-officer` agent (doc 10). |
| **Compliance result (PASS / WARN / FAIL / ATTEST)** | PASS: within limits. WARN: close to a limit or needs a look. FAIL: breaks a hard limit and blocks approval. ATTEST: needs a named person to confirm. | Every check, with rule ID, measured value and limit. |
| **Hard vs soft limit** | A hard limit FAILs and blocks; a soft limit WARNs. | Rule severity. |
| **Exception** | An approved, time-limited departure from a rule, with a reason code, approver and expiry. | Exceptions workflow; overdue obligations open one. |
| **Obligation** | A recurring or one-time compliance task (a filing, a review, a board report) with an owner, due date and evidence. | Regulations → Obligations. |
| **Attestation** | A person formally confirming something is true or complete. | ATTEST results; obligation evidence. |
| **Entity profile / regime pack** | Which kinds of regulated firm the operator is (RIA, broker-dealer, registered fund, bank trustee …); each switches on its own rules and records. | `config/entity_profile.yaml`, `regimes/regimes.yaml` (doc 08). |
| **Decision ledger** | The permanent record of every signal, judgment, vote, approval and trade action, with who, when, why and the data used. | Postgres table the database refuses to edit. |
| **Hash chain / fingerprint (SHA-256)** | Each record includes a code computed from the previous record, so changing or deleting any record breaks the chain and is detected. | "Ledger verified" on every page load. |
| **Evidence pack** | An export of the records and files behind a decision, for auditors or regulators. | Audit workspace. |
| **Data lineage / snapshot** | A record of exactly which data, from which source, fed a decision. | Each run's `snapshot/` with SHA-256 hashes. |
| **Entitlements** | Rules for which people may see which portfolios. | Open item F-3: today every signed-in role sees all pilot data. |

## 10. People and roles (workspaces and permissions)

| Role | What they do | In Meridian |
|---|---|---|
| **Portfolio Manager** | Owns fund positioning; approves proposals and trade lists. | `portfolio_manager` workspace. |
| **Research / analyst** | Builds CMAs, studies methods, prepares trades and analysis. | `analyst` workspace. |
| **Risk analytics** | Measures and challenges risk; co-approves proposals and risk budgets. | `risk` workspace. |
| **Manager selection** | Chooses and monitors the outside funds and managers used as building blocks. | `manager_selection` workspace (pipeline not built yet). |
| **Leadership** | Senior oversight; the Investment Committee sits here. | `leadership` workspace + `investment_committee` permission. |
| **Compliance** | Runs regulations, obligations and exceptions. | `compliance` workspace + `chief_compliance_officer` for the CCO. |
| **Audit** | Independent review of records and controls; read-only. | `audit` workspace. |
| **Admin** | Manages user access. | `admin` workspace, User access screen. |
| **Approver** | Permission that lets a PM or Risk user record approval decisions; without it they review only. | `approver` permission. |
| **Trade route manager** | Permission to change where orders are routed. | `route_manager` permission. |

## 11. Data and market information

| Term | Meaning | In Meridian |
|---|---|---|
| **Market data vendor** | A company that sells prices, holdings, ratings and analytics (Bloomberg, FactSet, MSCI, S&P, Moody's, Fitch). | Pluggable adapters; not licensed yet. |
| **Credit rating** | An agency's grade of a borrower's ability to repay (AAA down to D). | Dataset `credit.ratings`. |
| **FRED** | The St. Louis Fed's free database of economic data. | Macro indicators, spreads, T-bill rates. |
| **SEC EDGAR / XBRL** | The SEC's public filings database and its machine-readable financial-statement format. | Company financials and shares outstanding on Look-through. |
| **Holdings file** | A fund's list of what it owns on a date. | iShares files for proxy look-through. |
| **Point-in-time data** | Data as it was known on a past date, without later corrections, so tests don't "see the future". | Run snapshots; git history of the cache. |
| **Look-ahead bias** | Accidentally using information that wasn't available at the time, which makes back-tests look better than reality. | Why AI back-tests are treated as indicative only. |
| **Licensing (AI use)** | Many vendor contracts restrict feeding their data to AI systems; this must be checked per vendor. | `license_review` flag per data source. |

## 12. Abbreviations

| Abbreviation | Stands for |
|---|---|
| ABOR / IBOR | Accounting / Investment Book of Record |
| ADV | Average daily volume (in trading); also SEC Form ADV, an adviser's registration document |
| AIFMD | EU Alternative Investment Fund Managers Directive |
| bp | Basis point (0.01%) |
| CAPE | Cyclically adjusted price-to-earnings ratio |
| CCO | Chief Compliance Officer |
| CFTC | Commodity Futures Trading Commission |
| CIO / CRO | Chief Investment Officer / Chief Risk Officer |
| CIT | Collective investment trust |
| CMA | Capital market assumption |
| CRD | Charles River Development (the OMS) |
| DD | Due diligence |
| ERISA | Employee Retirement Income Security Act |
| ETF | Exchange-traded fund |
| FINRA | Financial Industry Regulatory Authority |
| FoF | Fund of funds |
| FRED | Federal Reserve Economic Data |
| IC | Investment Committee |
| IPS | Investment Policy Statement |
| MTD / QTD / YTD | Month- / quarter- / year-to-date |
| MTRS / MTRT | Meridian Target Retirement Series funds (mutual funds) / Trust (CITs) |
| NAV | Net asset value |
| OCC | Office of the Comptroller of the Currency (bank regulator) |
| OMS | Order management system |
| PC | Portfolio construction |
| PM | Portfolio manager |
| pp | Percentage points |
| REIT | Real estate investment trust |
| RIA | Registered investment adviser |
| SAA / TAA | Strategic / tactical asset allocation |
| SEC | Securities and Exchange Commission |
| SMA | Separately managed account |
| SoD | Segregation of duties |
| TA | Transfer agent |
| TE | Tracking error |
| TIPS | Treasury Inflation-Protected Securities |
| UCITS | EU Undertakings for Collective Investment in Transferable Securities |
| VaR | Value at Risk |
| WORM | Write once, read many |

---

**Keeping this current.** When a feature adds a business concept, add it here in the right section with "In Meridian" filled in; when it adds an on-screen label, add an info bubble to `config/glossary.yaml` with the same definition.
