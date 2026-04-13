# Awesome Capital Gains Tax [![Awesome](https://awesome.re/badge.svg)](https://awesome.re)

> A curated list of authoritative resources, formulas, open-source tools, and official IRS guidance for US capital gains taxation — covering short-term vs long-term rates, tax-loss harvesting, NIIT, state CGT, crypto gains, real estate exclusions, and the 2026 TCJA expiration landscape.

**Last Updated:** April 2026 | Tax Year 2025–2026

> **Disclaimer:** Capital gains tax law is complex and varies by asset type, holding period, income level, and jurisdiction. All resources here are for educational purposes only and do not constitute tax, legal, or financial advice. Consult a qualified CPA or tax attorney for your specific situation.

---

## Contents

- [Official IRS Resources](#official-irs-resources)
- [2026 Capital Gains Tax Rates](#2026-capital-gains-tax-rates)
- [CGT Calculation Formulas](#cgt-calculation-formulas)
- [Tax-Loss Harvesting](#tax-loss-harvesting)
- [Net Investment Income Tax (NIIT)](#net-investment-income-tax-niit)
- [State Capital Gains Tax Reference](#state-capital-gains-tax-reference)
- [Real Estate Capital Gains](#real-estate-capital-gains)
- [Crypto Capital Gains](#crypto-capital-gains)
- [Inherited Assets & Step-Up in Basis](#inherited-assets--step-up-in-basis)
- [Gifting Assets](#gifting-assets)
- [Collectibles & Alternative Assets](#collectibles--alternative-assets)
- [TCJA 2026 Expiration: What Changes](#tcja-2026-expiration-what-changes)
- [Tax-Efficient Investing Strategies](#tax-efficient-investing-strategies)
- [Open-Source Tools](#open-source-tools)
- [Learning Resources](#learning-resources)

---

## Official IRS Resources

- [IRS Topic 409: Capital Gains and Losses](https://www.irs.gov/taxtopics/tc409) — Core overview of capital gains rules.
- [IRS Schedule D Instructions](https://www.irs.gov/pub/irs-pdf/i1040sd.pdf) — Capital Gains and Losses reporting.
- [IRS Form 8949 Instructions](https://www.irs.gov/pub/irs-pdf/i8949.pdf) — Individual asset sale reporting.
- [IRS Publication 544](https://www.irs.gov/publications/p544) — Sales and Other Dispositions of Assets.
- [IRS Publication 550](https://www.irs.gov/publications/p550) — Investment Income and Expenses (includes wash sale rules).
- [IRS Publication 523](https://www.irs.gov/publications/p523) — Selling Your Home (Section 121 exclusion).
- [IRS Rev. Proc. 2025-38](https://www.irs.gov/pub/irs-drop/rp-25-38.pdf) — 2026 inflation-adjusted tax parameters.
- [IRS Form 4797](https://www.irs.gov/forms-pubs/about-form-4797) — Sales of Business Property.

---

## 2026 Capital Gains Tax Rates

### Long-Term Capital Gains (Assets Held > 365 Days)

| Filing Status | 0% Rate | 15% Rate | 20% Rate |
|---|---|---|---|
| Single | ≤ $48,350 | $48,350 – $533,400 | > $533,400 |
| Married Filing Jointly | ≤ $96,700 | $96,700 – $600,050 | > $600,050 |
| Head of Household | ≤ $64,750 | $64,750 – $566,700 | > $566,700 |
| Married Filing Separately | ≤ $48,350 | $48,350 – $300,025 | > $300,025 |

> Source: IRS Rev. Proc. 2025-38

### Short-Term Capital Gains (Assets Held ≤ 365 Days)

**Short-term gains are taxed as ordinary income** — same brackets as wages:

| Taxable Income (Single) | Rate |
|---|---|
| $0 – $11,925 | 10% |
| $11,925 – $48,475 | 12% |
| $48,475 – $103,350 | 22% |
| $103,350 – $197,300 | 24% |
| $197,300 – $250,525 | 32% |
| $250,525 – $626,350 | 35% |
| Over $626,350 | 37% |

### Special Rates for Other Asset Types

| Asset Type | Rate | Notes |
|---|---|---|
| Collectibles (art, coins, antiques) | 28% max | Long-term only; short-term = ordinary |
| Qualified Small Business Stock (QSBS) | 28% max (after exclusion) | Section 1202; up to 100% exclusion may apply |
| Unrecaptured Section 1250 Gain | 25% max | Real estate depreciation recapture |
| Ordinary income assets (inventory, etc.) | Ordinary income rates | Not capital gains |

---

## CGT Calculation Formulas

### Basic Capital Gain/Loss

```python
def capital_gain(
    proceeds: float,          # Sale price × quantity sold
    cost_basis: float,        # Purchase price × quantity + commissions
    holding_days: int,        # Days from purchase to sale
    asset_type: str = "stock" # "stock", "collectible", "real_estate", "crypto"
) -> dict:
    """
    Calculate capital gain or loss on an asset sale.
    """
    gain_loss = proceeds - cost_basis
    is_long_term = holding_days > 365

    term = "Long-Term" if is_long_term else "Short-Term"

    # Special rates
    if not is_long_term:
        max_rate = "Ordinary income rates (10%–37%)"
    elif asset_type == "collectible":
        max_rate = "28%"
    else:
        max_rate = "0% / 15% / 20% depending on income"

    return {
        "proceeds": proceeds,
        "cost_basis": cost_basis,
        "gain_loss": round(gain_loss, 2),
        "holding_days": holding_days,
        "term": term,
        "applicable_rate": max_rate,
        "type": "Gain" if gain_loss > 0 else "Loss",
    }
```

### Federal Tax on Long-Term Capital Gain (2026)

```python
def ltcg_tax(
    gain: float,
    taxable_income_before_gain: float,
    filing_status: str = "single"
) -> dict:
    """
    Calculate federal tax on long-term capital gain.
    The gain is stacked on top of ordinary income to determine the applicable rate.

    Args:
        gain: Long-term capital gain amount
        taxable_income_before_gain: Taxable income excluding this gain
        filing_status: "single" | "married_jointly" | "head_of_household"
    """
    brackets = {
        "single": [(48_350, 0.0), (533_400, 0.15), (float('inf'), 0.20)],
        "married_jointly": [(96_700, 0.0), (600_050, 0.15), (float('inf'), 0.20)],
        "head_of_household": [(64_750, 0.0), (566_700, 0.15), (float('inf'), 0.20)],
    }

    thresholds = brackets.get(filing_status, brackets["single"])
    total_income = taxable_income_before_gain + gain

    tax = 0
    prev_threshold = 0
    for threshold, rate in thresholds:
        # Only the gain that falls within each bracket is taxed at that rate
        bracket_start = max(taxable_income_before_gain, prev_threshold)
        bracket_end = min(total_income, threshold)
        if bracket_end > bracket_start:
            tax += (bracket_end - bracket_start) * rate
        prev_threshold = threshold
        if total_income <= threshold:
            break

    return {
        "gain": gain,
        "ordinary_income": taxable_income_before_gain,
        "total_taxable_income": total_income,
        "ltcg_tax": round(tax, 2),
        "effective_ltcg_rate": round(tax / gain * 100, 2) if gain > 0 else 0,
    }

# Example: $50k ordinary income + $30k LTCG, single filer
result = ltcg_tax(30_000, 50_000, "single")
# $48,350 threshold - $50k ordinary = already above 15% threshold
# Entire $30k gain taxed at 15% = $4,500
print(result)

# Example: $30k ordinary income + $30k LTCG, single filer
result2 = ltcg_tax(30_000, 30_000, "single")
# First $18,350 of gain: 0% (fills up to $48,350 threshold)
# Remaining $11,650 of gain: 15%
# Total LTCG tax: $1,747.50
print(result2)
```

### Stacking Order (Critical for Tax Planning)

```
Correct calculation order:
  1. Calculate ordinary taxable income (wages, interest, short-term gains, etc.)
  2. Add long-term capital gains on top
  3. The LTCG rate is determined by where they fall on the rate schedule
  4. Ordinary income is NOT taxed at capital gains rates

This means: A person with $30k wages + $50k LTCG is NOT entirely in the 15% bracket.
The $30k wages fill up the lower brackets. The LTCG rate depends on the combined total.
```

---

## Tax-Loss Harvesting

### How It Works

```
Tax-loss harvesting = Deliberately selling losing investments to generate
a capital loss that offsets capital gains (or up to $3,000/year of ordinary income).

Example:
  You have: $15,000 LTCG from selling Stock A
  You have: $8,000 unrealized loss in Stock B

  Sell Stock B → realize $8,000 loss
  Net capital gain: $15,000 - $8,000 = $7,000 (taxed at LTCG rate)
  Instead of: $15,000 × 15% = $2,250 tax
  You pay: $7,000 × 15% = $1,050 tax
  Tax savings: $1,200
```

### Capital Loss Rules

```
Order of netting:
  1. Short-term gains vs. short-term losses → net short-term
  2. Long-term gains vs. long-term losses → net long-term
  3. If one net is gain and other is loss → offset each other

If net loss remains:
  → Deduct up to $3,000/year against ordinary income ($1,500 if MFS)
  → Carry forward excess losses indefinitely to future tax years

Loss carryforward example:
  Year 1: $20,000 net capital loss
  Year 1 deduction: $3,000 against ordinary income
  Carry to Year 2: $17,000 loss
  Year 2: $12,000 LTCG
  Year 2: $17,000 carryforward offsets $12,000 gain → $0 CGT + $3,000 ordinary deduction
  Carry to Year 3: $2,000 loss remaining
```

### Wash Sale Rule (Critical Limitation)

```
Wash Sale Rule (Section 1091):
  If you sell a security at a loss AND buy the "substantially identical" security
  within 30 days BEFORE or AFTER the sale, the loss is DISALLOWED.

  The 61-day window: 30 days before + sale day + 30 days after

Examples:
  ✗ Sell VTI at loss → buy VTI next day (wash sale)
  ✗ Sell SPY at loss → buy SPXL 2 weeks later (may be substantially identical)
  ✓ Sell VTI at loss → buy SCHB (Total Market ETF, different fund) → valid loss
  ✓ Sell VTI at loss → wait 31 days → buy VTI back → valid loss

Crypto EXCEPTION (current law):
  Crypto is NOT subject to the wash sale rule (it's property, not a security).
  You can sell Bitcoin at a loss and immediately repurchase.
  Congress has proposed legislation to change this — monitor for updates.

IRA Trap:
  Selling stock at a loss in taxable account and buying same stock in IRA
  within 30 days → triggers wash sale rule (wash sale applies across accounts)
```

---

## Net Investment Income Tax (NIIT)

### 3.8% Surtax on High Earners

```
The Net Investment Income Tax applies an additional 3.8% on the LESSER of:
  (a) Net Investment Income, OR
  (b) MAGI above the threshold

Thresholds (not inflation-adjusted):
  Single: $200,000
  Married Filing Jointly: $250,000
  Married Filing Separately: $125,000

Net Investment Income includes:
  ✓ Interest, dividends, royalties, rents
  ✓ Capital gains (long-term and short-term)
  ✓ Passive income from businesses
  ✓ Gains from selling passive rental property

Does NOT include:
  ✗ W-2 wages
  ✗ Self-employment income
  ✗ IRA/401(k) distributions
  ✗ Active business income
  ✗ Tax-exempt municipal bond interest
```

```python
def niit_tax(
    net_investment_income: float,
    magi: float,
    filing_status: str = "single"
) -> float:
    """
    Calculate Net Investment Income Tax (3.8% surtax).
    """
    thresholds = {
        "single": 200_000,
        "married_jointly": 250_000,
        "married_separately": 125_000,
        "head_of_household": 200_000,
    }
    threshold = thresholds.get(filing_status, 200_000)
    magi_above_threshold = max(0, magi - threshold)
    niit_base = min(net_investment_income, magi_above_threshold)
    return round(niit_base * 0.038, 2)

# Example: Single, $300k MAGI, $80k capital gains (part of NII)
niit = niit_tax(net_investment_income=80_000, magi=300_000, filing_status="single")
# MAGI above $200k: $100,000
# Lesser of $80k NII and $100k → $80k × 3.8% = $3,040
print(f"NIIT: ${niit:,.2f}")
```

---

## State Capital Gains Tax Reference

### State Treatment of Capital Gains (2026)

| State | Treatment | Max Rate |
|---|---|---|
| AK, FL, NV, NH, SD, TN, TX, WA*, WY | No income tax | 0% |
| CA | Taxed as ordinary income | 13.3% |
| HI | Taxed as ordinary income | 11.0% |
| OR | Taxed as ordinary income | 9.9% |
| MN | Taxed as ordinary income | 9.85% |
| NY | Taxed as ordinary income | 10.9% |
| NJ | Taxed as ordinary income | 10.75% |
| VT | Taxed as ordinary income | 8.75% |
| WI | Taxed as ordinary income | 7.65% |
| CO | Flat rate | 4.4% |
| PA | Flat rate | 3.07% |
| AZ | Flat rate | 2.5% |
| ND | Flat rate | 2.5% |
| MA | Special rate | 5.0% (8.5% for short-term) |
| NM | Taxed as ordinary | 5.9% |

*WA: No income tax, but 7% tax on capital gains > $262,000 (after 2021 legislation).

> Most states do not offer preferential rates for long-term capital gains.
> Only a handful (AZ, CO, ND, MT, SC, WI) offer any LTCG preference.

---

## Real Estate Capital Gains

### Section 121 Home Sale Exclusion

```
Exclude up to:
  $250,000 of gain (single)
  $500,000 of gain (married filing jointly)

Eligibility requirements:
  ✓ Owned the home for ≥ 2 of the last 5 years (ownership test)
  ✓ Used the home as primary residence for ≥ 2 of the last 5 years (use test)
  ✓ Not used the exclusion in the last 2 years

Example:
  Bought home: $300,000
  Sold home: $700,000
  Gain: $400,000

  Married couple: $400,000 - $500,000 exclusion = $0 taxable gain ✓
  Single filer: $400,000 - $250,000 exclusion = $150,000 taxable gain
```

### Depreciation Recapture (Rental Property)

```
When selling rental property, depreciation claimed over the years is "recaptured"
and taxed at 25% (maximum rate), NOT at LTCG rates.

Unrecaptured Section 1250 Gain:
  = Total depreciation taken during ownership
  = Taxed at 25% (max)

Remaining gain above adjusted basis:
  = Taxed at LTCG rates (0%, 15%, or 20%)

Example:
  Purchased rental: $200,000
  Total depreciation taken over 10 years: $58,000 (Section 1250)
  Adjusted basis: $200,000 - $58,000 = $142,000
  Sale price: $350,000
  Total gain: $208,000

  Depreciation recapture: $58,000 × 25% = $14,500
  LTCG on remaining gain: $150,000 × 15% = $22,500
  Total federal tax: $37,000
```

### 1031 Like-Kind Exchange

```
Allows deferral (not elimination) of capital gains by rolling proceeds
into a "like-kind" replacement property.

Rules:
  - Must identify replacement property within 45 days of sale
  - Must close on replacement within 180 days
  - Must use qualified intermediary (cannot touch the money)
  - Like-kind: Any real property for any other real property (very broad)
  - Must reinvest all proceeds and take equal or greater debt

Boot (Taxable Portion):
  If you receive cash or reduce debt: that portion is taxable
  "Boot" = anything received that is NOT like-kind property
```

---

## Crypto Capital Gains

### Crypto CGT Treatment

```
IRS Notice 2014-21: Crypto = property → CGT rules apply

Every crypto disposal is a taxable event:
  - Crypto-to-fiat sale: Capital gain/loss
  - Crypto-to-crypto trade: Capital gain/loss on disposed coin
  - Using crypto to pay for goods/services: Capital gain/loss

Cost Basis Methods (IRS allows):
  - FIFO (default if not specified)
  - HIFO (Highest In, First Out — minimizes gains)
  - Specific Identification (requires records)
```

See also: [awesome-crypto-tax-resources](../awesome-crypto-tax-resources) — dedicated crypto tax resource list.

---

## Inherited Assets & Step-Up in Basis

### Step-Up in Cost Basis

```
When you inherit an asset, your cost basis is "stepped up" to the
Fair Market Value (FMV) on the date of the decedent's death.

This eliminates the capital gain that accrued during the decedent's lifetime.

Example:
  Decedent bought stock at $10,000 in 1990.
  FMV at death: $200,000.
  You inherit it. Your new cost basis: $200,000.
  
  If you sell immediately: $0 capital gain (basis = FMV at death)
  If you sell 2 years later at $220,000: $20,000 LTCG (always long-term for inherited assets)

Inherited assets: ALWAYS treated as long-term, regardless of how long you hold them.
```

### Step-Up for Community Property States

```
In community property states (AZ, CA, ID, LA, NV, NM, TX, WA, WI):
  Both halves of community property get a step-up at death of one spouse.

Example:
  Spouses bought stock at $20,000. Current FMV: $200,000.
  Husband dies. Wife inherits.
  In community property state: Both halves step up → basis = $200,000.
  In common law state: Only husband's half steps up → basis = $110,000.
```

---

## Gifting Assets

### Gift Tax Rules (Donor's Perspective)

```
Annual Gift Tax Exclusion (2026): $19,000 per recipient
  You can give up to $19,000 to as many people as you want, tax-free.
  Gifts above this use lifetime exemption.

Lifetime Gift & Estate Tax Exemption (2026): $13,990,000 per person
  WARNING: This exemption is scheduled to be cut roughly in half on Jan 1, 2026
  when TCJA provisions expire. See TCJA section below.

Gift of Appreciated Assets (Donor):
  - No capital gains tax when you give (donor does not recognize gain)
  - Recipient takes your cost basis (carryover basis)
  - If recipient sells, they owe CGT on gain from YOUR original purchase price
```

### Gifting Appreciated Assets vs. Cash

```
Tax-efficient charitable strategy:
  Instead of: Selling stock → paying CGT → donating cash proceeds
  Better:      Donating stock directly to 501(c)(3)
  
  Result: Deduct full FMV, pay zero CGT
  
  Example:
    Stock basis: $5,000, FMV: $50,000
    Sell and donate cash: CGT on $45,000 gain + deduct $50,000 cash
    Donate stock directly: $0 CGT + deduct $50,000 FMV ← Better by ~$6,750 (at 15% LTCG)
```

---

## Collectibles & Alternative Assets

### Collectibles Capital Gains Rate: 28%

```
Assets subject to 28% maximum long-term CGT rate (Section 1(h)(4)):
  - Art, antiques, rugs, tapestries
  - Coins, stamps (but not bullion coins issued by US Mint)
  - Gems, jewelry
  - Fine wine and spirits
  - Sports memorabilia

Regular stock: 0/15/20% LTCG
Collectibles: 28% maximum (if income is below 28% bracket, actual rate may be lower)

Short-term collectibles: Ordinary income rates (10%–37%)
```

### Precious Metals

```
Physical gold and silver ETFs backed by physical metal:
  GLD, SLV, PHYS → Taxed as COLLECTIBLES at 28% max rate

Gold/silver mining stocks:
  GDX, GDXJ, individual miners → Taxed as regular stock (0/15/20%)

Futures-based commodities ETFs:
  60/40 rule: 60% long-term, 40% short-term, regardless of holding period
  (Section 1256 contracts)
```

---

## TCJA 2026 Expiration: What Changes

The Tax Cuts and Jobs Act (2017) provisions are set to expire December 31, 2025 unless Congress acts.

### Capital Gains — Mostly Unchanged

```
LTCG preferential rates were made permanent in 2013 (American Taxpayer Relief Act).
They are NOT part of TCJA and do NOT expire.

LTCG rate thresholds: Will continue to be indexed for inflation.
```

### What DOES Change (Affecting CGT Indirectly)

```
Ordinary income brackets: Revert to pre-TCJA rates (higher for most)
  → Higher ordinary income may push more LTCG into 15% or 20% brackets

Standard deduction: Cut roughly in half
  → More income becomes taxable → potentially more LTCG at higher rates

Estate/Gift exemption: Drops from ~$13.99M to ~$7M per person
  → More estates pay estate tax; urgency to use gift exemption before Dec 31, 2025

AMT exemption: Returns to lower pre-TCJA level
  → More taxpayers may owe AMT

State & Local Tax (SALT) deduction cap: $10,000 cap expires
  → High-tax state residents benefit from itemizing again
```

---

## Tax-Efficient Investing Strategies

### Asset Location (Which Account Holds Which Asset)

```
Optimal asset placement:
  Tax-Advantaged (401k/IRA) ← Hold here:
    - Bonds (interest taxed as ordinary income)
    - REITs (dividends taxed as ordinary income)
    - High-turnover active funds (frequent short-term gains)
    - International funds with no foreign tax credit benefit

  Taxable Brokerage ← Hold here:
    - US stock index funds (low turnover, qualified dividends)
    - Municipal bonds (tax-exempt interest)
    - ETFs preferred over mutual funds (lower capital gain distributions)
    - Assets you plan to donate (step-up or direct donation strategy)
```

### Qualified Dividend Rate

```
Qualified dividends: Taxed at LTCG rates (0%, 15%, 20%)
Ordinary dividends: Taxed at ordinary income rates (10%–37%)

To qualify as "qualified":
  - Paid by US corporation or qualified foreign corporation
  - Stock held for > 60 days during the 121-day period around the ex-dividend date

Most dividends from S&P 500 index funds: Qualified
REITs, money market, and some foreign dividends: Ordinary (not qualified)
```

---

## Open-Source Tools

- [Tax-Calculator (PSL)](https://github.com/PSLmodels/Tax-Calculator) — Federal tax microsimulation; models CGT scenarios with different incomes and asset mixes.
- [OpenFisca-US](https://github.com/PolicyEngine/policyengine-us) — Full tax-benefit simulation including NIIT and AMT interactions.
- [Bogleheads Tax-Efficient Fund Placement](https://www.bogleheads.org/wiki/Tax-efficient_fund_placement) — Community guide with asset-location spreadsheets.
- [cFIREsim](https://cfiresim.com/) — Retirement simulator that models CGT on withdrawal strategies.
- [Portfolio Visualizer](https://portfoliovisualizer.com/) — After-tax return analysis (limited free tier).

> For interactive capital gains tax calculation including NIIT and state tax, [TaxLogic.cc's Capital Gains Tax Calculator](https://taxlogic.cc/tools/finance/capital-gains-tax-calculator) provides combined federal + state + NIIT estimates for all income levels.

---

## Learning Resources

### Official

- [IRS Capital Gains and Losses](https://www.irs.gov/taxtopics/tc409) — Start here for official rules.
- [IRS Publication 550](https://www.irs.gov/publications/p550) — Investment income comprehensive guide.

### Practitioner Resources

- [Kitces Research on LTCG Stacking](https://www.kitces.com/blog/long-term-capital-gains-tax-rates-planning-stacking-qualified-dividends/) — Detailed analysis of how LTCG stacks on ordinary income.
- [Tax Foundation Capital Gains Data](https://taxfoundation.org/tax-basics/capital-gains-tax/) — Policy analysis and state comparisons.
- [Schwab Capital Gains Guide](https://www.schwab.com/learn/story/your-guide-to-capital-gains-taxes) — Practical investor-level overview.

### Communities

- [r/tax](https://reddit.com/r/tax) — Active CGT Q&A with CPA participants
- [r/investing](https://reddit.com/r/investing) — Tax-efficient investing discussion
- [r/Bogleheads](https://reddit.com/r/Bogleheads) — Tax-loss harvesting and asset location strategies
- [Bogleheads Wiki: Tax-Loss Harvesting](https://www.bogleheads.org/wiki/Tax_loss_harvesting) — Comprehensive community guide

---

## Contributing

See [CONTRIBUTING.md](CONTRIBUTING.md) for guidelines.

---

## Repo Info

**GitHub Topics:** `capital-gains`, `capital-gains-tax`, `tax-loss-harvesting`, `investing`, `us-tax`, `personal-finance`, `irs`, `awesome-list`

**About:** A curated list of US capital gains tax resources, formulas, IRS guidance, state CGT rates, tax-loss harvesting rules, and tax-efficient investing strategies.
