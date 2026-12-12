# Fin Collat

## What is Collateral Financing?

Collateral financing is when a party borrows money and provides assets as collateral to reduce the lender’s risk.

If the borrower cannot repay the loan, the lender can take or sell the collateral to recover its money.

It is commonly used by investment banks, financial institutions, and large corporates.

**Interest still exists, of course.** The collateral does not replace interest. It simply gives the lender additional protection.

---

## Exposure

When a bank lends money, it has an **exposure**, meaning an amount it could lose if the counterparty does not repay.

**Example:**

- Bank lends €10M → initial exposure = €10M
- Borrower provides collateral → the collateral protects the bank against that exposure

Collateral can consist of assets such as cash, government bonds, corporate bonds, or other eligible securities.

Collateral mainly exists to reduce **counterparty credit risk**, which is the risk that the counterparty defaults before fulfilling its financial obligations.

If the counterparty defaults, the collateral holder can sell or retain the collateral to recover the amount owed.

The transaction creates the exposure. The collateral protects against the exposure.

Collateral reduces risk, but it does not eliminate it completely because the collateral’s value may fall or it may be difficult to sell.

---

## Haircut

Haircut is “The bank protecting itself by requiring MORE collateral than the loan value”.

A haircut is the percentage deducted from the collateral’s market value.

With a 10% haircut, €100 of collateral is recognized as €90.

Therefore, covering a €100 exposure with 10% haircut requires:

let x = needed collat value

x - 10%x = 100

x(1 - 0.1) = 100

x = 100 / 0.9

x = €111.11 of collateral

---

## Master Agreement

Collateralized financing operations rely on standards known as master agreements which define the structure of these operations.

A MA is a legal contract between two parties that defines *how they will deal with each other* for all transactions covered by this agreement.

Instead of signing a new contract for every trade, the bank and the client say:

> Let’s sign ONE big agreement that covers EVERYTHING we will do together.

### 🔑 The most important things inside

Each trade has its own amount, interest rate, collateral, haircut, and dates, but every trade follows the common rules of the same Master Agreement.

**The trade contains the economic details:**

- How much is borrowed?
- Which collateral is posted?
- What is the haircut?
- What is the interest rate?
- What are the start and maturity dates?

**The master agreement contains the legal and operational rules for when things don’t go normally, for example:**

- What counts as a default?
- What happens if the borrower doesn’t repay?
- Can the lender sell the collateral after default?
- What happens if the collateral value falls?
- How are all open trades closed and calculated after default?
- Which country’s law applies?
- How are disputes handled?

### ✅ What products are allowed

- Repo
    - Repurchase agreement: collateralized loan masked as a buy/sell, bank buys collateral at a lower price, then client repurchases it at a higher price; difference is the interest aka the profit.
- Derivatives
- Securities lending
    - Client borrows a security (usually a share) and returns it back.

### ✅ How risk is measured

- Exposure calculation rules

### ✅ Collateral rules

It defines:

- Eligible collateral ✅
- Haircuts ✅
- Threshold ✅
- Margin frequency ✅

👉 Everything we discussed earlier comes from HERE

### ✅ What happens if something goes wrong

**Example:**

- Client defaults
- Misses a payment

👉 Agreement defines:

- Can the bank seize collateral?
- How to close positions?

# Products :

Products are types of transactions for fin collat.
It defines the basic structure of the operation:

- What is being lent: **money or securities?**
- What does the other party provide in return?
- How and when are the assets returned?

```text
One Master Agreement
├── Repo trade 1 = one collateral-financing transaction
├── Repo trade 2 = another collateral-financing transaction
└── Repo trade 3 = another collateral-financing transaction
```

Trade still defines the finer details like:

- exact amount;
- specific collateral;
- haircut;
- interest rate;
- start date;
- maturity date;

## 1- Repo

Repo stands for repurchase agreement.

A repo is a collateral-financing product where one party:

1. sells securities to receive cash;
2. agrees to buy the same or equivalent securities back later;
3. buys them back for a slightly higher amount.

It goes like this,

A wants to borrow money from B. A sells B securities worth €111.11, counted as €100 after a 10% haircut, in exchange for €100 cash. A gets the money, and B gets the securities. At maturity, A buys back the securities by paying €100 plus the repo interest, paid all at once.

## 2- Reverse Repo :

This is how the other party that buys securities and then sells them back (the lender) sees it. If A does a repo with B, B is doing a reverse repo with A.

## 3- Securities Lending

In securities lending, the borrower wants to borrow securities, not money.

A wants to borrow securities worth €100 from B. A posts collateral worth €111 to B, then at maturity gives back the securities, with loan fees paid at maturity.

The borrower usually needs the securities temporarily, for example to complete another transaction. The lender earns a fee from securities that would otherwise remain unused.

**Difference from Repo:** in repo you borrow cash, not securities.

## 4- Margin Lending

In margin lending, a bank lends money to a client so the client can buy or hold securities.

The securities in the client's portfolio act as collateral for the cash loan.

**Example:**

- Client's own money: €40
- Money borrowed: €60
- Total shares purchased: €100

The purchased shares are held as collateral for the €60 loan.
The client pays interest on the borrowed €60.
Suppose the shares fall from €100 to €70. The bank's protection has decreased, while the client still owes €60.

The bank may make a **margin call**, requiring the client to:

- provide additional cash;
- provide more securities;
- or repay part of the loan.

**Margin lending means borrowing money to finance securities, with those securities serving as collateral.**

# Derivatives

## 1- The Architectural Split: Financing vs. Derivatives

Financial products are split into two primary design patterns based on the type of risk they model.

### 🏦 Pattern A: Secured Financing (Repos, Margin Lending, Securities Lending)

- **What it is:** A straightforward loan mechanism where cash or securities are explicitly borrowed upfront.
- **Why it is "Normal/Simple":** It represents a static liability. One party takes an asset out of the building, and the other party holds onto a physical security deposit to back that specific loan amount.
- **Risk Shield:** Uses a static upfront haircut to ensure the market value of the collateral is always higher than the fixed debt.

### 📈 Pattern B: Derivatives

- **What it is:** A bilateral contract between two parties that tracks a moving index, where no money or assets are borrowed upfront.
- **Why it is different:** It represents a dynamic liability. The financial obligation is created over time entirely by shifting market forces.

---

## 2. What is a Derivative?

A derivative is a financial contract whose value is completely determined by (or "derived" from) the price movement of an underlying asset, index, or rate (e.g., a stock, a commodity like oil, or an interest rate).

- It separates price risk from physical asset ownership.
- Instead of buying the physical asset, parties contractually agree to pay each other the cash difference as the asset's price moves over time.

---

## 3. The New Definition of Financial Collateral for Derivatives

In secured financing, collateral is a security deposit backing a *fixed loan principal*.

In the derivatives context:

> **Financial Collateral** is a credit risk mitigation tool acting as a **performance bond** to back a *fluctuating bet*.

It does not fund or finance anything. Instead, it is a buffer exchanged between parties to prove they have the financial health to pay out their contractual obligations if their position continues to lose value.

---

## 4. The Two Pillars of Derivatives Collateral: IM and VM

Because derivative liabilities move continuously, systems rely on two distinct collateral layers:

- **Initial Margin (IM) — *The Buffer:***
    - Exchanged at Day 1 (trade inception).
    - Calculated via complex risk algorithms (like ISDA SIMM) based on historical volatility.
    - Acts as an emergency shield to cover potential liquidation losses if a counterparty suddenly goes bankrupt.
- **Variation Margin (VM) — *The Daily Equalizer:***
    - Exchanged on a recurring, daily basis.
    - Tracks the daily fluctuation of the contract.
    - The losing party transfers cash or bonds to the winning party every 24 hours to reset the net outstanding risk between them to zero.

---

## 5. The Lifecycle of a Derivative Contract & Collateral Exchange

A step-by-step look at how the data and collateral state shifts throughout the lifecycle before the contract matures:

1. **Day 1: Trade Open**
    - Net Present Value (NPV) of the contract is exactly $0. No cash moves.
    - Both parties post Initial Margin (IM) into a segregated, neutral third-party custody account.
2. **Day 2 to Maturity: The Daily Loop**
    - Market prices change. The system recalculates who is winning and who is losing.
    - If the contract moves in your favor, the counterparty hands you Variation Margin (VM) by depositing cash/bonds into the collateral account.
    - If the market swings back the next day, you return that collateral and may have to post your own if the position flips negative.
3. **Maturity: Final Settlement**
    - The contract ends. The final net cash balance is transferred to the winner.
    - All held collateral (IM and accumulated VM) is released and safely returned to its original owners.

---

## 6. Why Mark-to-Market (MTM) is Crucial

Mark-to-Market (MTM) is the state mutation engine that recalculates the contract's current liquidation value based on live market feeds. Without MTM, the daily collateral pipeline breaks completely.

- **Risk Mitigation:** Instead of letting a hidden, unpayable debt build up over a multi-year contract (which creates catastrophic systemic default risk), MTM forces the system to catch losses daily.
- **The Engineering Analogy:**

    > MTM is a Continuous Integration (CI/CD) loop. You run small micro-adjustments daily so that if a counterparty defaults, they only default on one day's worth of volatility, rather than a giant 5-year accumulated debt.

---

## 7. Real-World Case Studies: The Business Motivation

### ✈️ Case A: Why an Airline (e.g., Delta) uses Derivatives

- **The Goal:** Lock in predictable operating costs (Jet Fuel).
- **The Setup:** Delta signs a contract with a bank to lock fuel at $70 a barrel.
- **The "Losing" Scenario:** Market fuel price crashes to $40. Delta's derivative account displays massive MTM losses, and they are forced to post millions in daily VM to the bank.
- **The Business Reality:** Delta is perfectly happy to lose the derivative bet. Why? Because their physical airplanes are now filling up with incredibly cheap $40 fuel at real-world airports. The physical business savings completely wipe out the digital derivative loss. It acts as a perfect insurance hedge.

### 🏦 Case B: Why an Investment Bank takes the Trade

Investment banks are not directional gamblers; they are market makers who build automated architectures to extract risk-free revenue.

- **The Spread:** The bank prices the contract slightly above true market value (e.g., selling to Delta at $70.50 when the market rate is $70.00), pocketing a clean transaction markup.
- **Back-to-Back Hedging:** The millisecond Delta accepts the trade, the bank's automated algorithm routes an offsetting trade to an energy producer wanting to sell at $69.50. The bank passes the risk along instantly, locking in a guaranteed profit margin.
- **Collateral Optimization:** The bank pools the billions in cash collateral (IM/VM) sitting in its ecosystems and sweeps it into overnight, ultra-safe government repos to collect continuous interest yield.

## 8- Derivatives Types/Examples :

They are classified by their Underlying:

- **Equity Swaps (Total Return Swap):** An Equity Swap is a contract where two parties agree to exchange the economic returns of a stock or an index without actually owning it.
    - Imagine a Hedge Fund client wants exposure to Apple stock (AAPL) but doesn't want a massive loan on their balance sheet. They buy an Equity Swap from your investment bank.
    - **The Equity Leg (The Bank Pays):** The bank pays the client the total return of AAPL (any stock price increases + dividends paid).
    - **The Funding Leg (The Client Pays):** The client pays the bank a floating interest rate (e.g., SOFR + 1.00%) on the total value of the trade.
    - If AAPL stock jumps 5%, the Equity Leg goes up. The bank now owes the client $500,000. The client's system calls your bank for $500,000 in **Variation Margin**.
    - If AAPL stock crashes 5%, the contract swings negative for the client. Your bank's system automatically fires off a **Variation Margin call** demanding $500,000 from the Hedge Fund.
- **Interest Rate Swap:** This is the largest derivative market in the world. Parties use this to trade **Fixed Interest Rates** for **Floating Interest Rates**.
    - Imagine a real estate corporation. They buy large plots of land and buildings and rent them out. To do so, they get large loans from banks. They usually go with variable interest rate loans. They pay the interest from the money they get from rents, etc. But if interest rates rise, rents usually do not, and they start losing money.
    - A real estate corporation has a $100M variable-rate mortgage. They are terrified that interest rates will rise. They use your bank's IRS product to swap their variable rate for a safe, flat 4.0% fixed rate.
- **Prepaid Forward:** A forward is a deal where A agrees to sell something to B at a given price agreed on Day 1, with delivery at a specified time in the future.
    - Example: In a year from now, you agree to buy and I agree to sell you my car for 1k. We're both obliged to do it.
    - A prepaid forward is when the payment is on Day 1 and delivery is in the future.
    - If the value of the thing being sold goes up or down, one of the parties has a counterparty risk. To hedge it, you can use collateral.

## Recap :

In general, when a bank "offers a derivative product," they are selling **customizable risk-transfer contracts**.

The fundamental framework of any bank derivative product is:

1. **The Client's Problem:** They are exposed to a real-world variable they cannot control (oil prices, interest rates, stock drops, currency crashes).
2. **The Bank's Product:** A digital contract that locks that variable in place or acts as an insurance policy.
3. **The Bank's Compensation:** The bank takes on that risk in exchange for an upfront fee (a premium) or an embedded markup in the price (the spread).

---
