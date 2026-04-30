---
name: build-debt-simple-senior-debt
description: For building a simple senior debt facility (DSCR-sculpted) in a project finance model — covering debt capacity, drawdown, balance, repayment-period interest, sculpted principal, upfront fee, commitment fee, interest during construction, and total financing costs.
---

# Purpose

Build a **simple senior debt facility** end-to-end in a project finance model. The facility is sized by **DSCR sculpting** against project CFADS (with a switch to use an input leverage instead), drawn pro-rata against project costs, repaid through sculpted principal, and accrues construction-period interest, upfront fee, and commitment fee on the undrawn portion. All construction-period costs are aggregated into a single financing-costs line that feeds back into the project costs to be financed.

This is a single-tranche facility on a single-currency, single-margin basis. For more complex setups (hedged/unhedged blends, multiple tranches, holdco/standby, EBL, working capital facilities) extend with the relevant dedicated skill.

---

## Concept Overview

A senior debt facility in a project finance model follows this logical flow:

1. **Debt capacity** — Discount the target debt service (CFADS / target DSCR) at the facility's all-in rate to determine the maximum NPV of debt the cashflows can support.
2. **Leverage** — Compute leverage as `debt capacity / total project costs financed`, with a switch to override using an input leverage.
3. **Drawdown** — Draw debt pro-rata against project costs each period, scaled by leverage.
4. **Balance corkscrew** — Track outstanding balance: BEG + draws − sculpted principal repayments.
5. **Repayment-period interest** — Interest on the BEG balance during the repayment period (loan-life flag), at the all-in rate.
6. **Sculpted principal** — Principal repayment = target debt service − interest, sculpting the principal so that total debt service tracks CFADS at the target DSCR.
7. **Upfront fee** — One-off fee at financial close, charged on the commitment.
8. **Commitment fee** — Accrues on the undrawn commitment during construction.
9. **Interest during construction (IDC)** — Interest on the drawn balance during construction at the construction-period rate.
10. **Financing costs** — Sum of upfront fee + commitment fee + IDC; feeds back into project costs to be financed (circular).

### Circularity

This calculation has **two circular references** that the solver must resolve:

| Circular reference | Where it closes |
|--------------------|-----------------|
| Debt capacity → drawdown → balance → IDC → financing costs → project costs financed → debt capacity | Construction-period sizing loop |
| Sculpted principal depends on interest, interest depends on BEG balance, BEG balance depends on prior principal | Repayment-period sculpting loop (resolves naturally as a forward roll) |

The solver/Mastersolve macro must converge both before values are stable.

### Timeline

This calculation belongs on a **single calculation sheet** (typically the project finance / Fin sheet) running across the **full model timeline** (construction + repayment). All flags must be defined for the full timeline.

---

## Required Inputs (create on InpC sheet)

> **Note**: Variable names throughout this skill are examples. Use names that fit your model's existing conventions.

| Input | Label | Unit | Typical Value |
|-------|-------|------|---------------|
| `sd_commitment` | Senior debt commitment | $ 000s | 500,000 |
| `sd_ref_rate` | Reference rate (e.g. SAIBOR / SOFR) | % p.a. | 0.05 |
| `sd_margin_rpmt` | Senior debt margin - repayment period | % p.a. | 0.02 |
| `sd_margin_const` | Senior debt margin - construction period | % p.a. | 0.0175 |
| `sd_dcb` | Day count basis | days | 360 |
| `sd_target_dscr` | Target DSCR for sizing | ratio | 1.30 |
| `sd_upfront_fee_rt` | Upfront fee rate | % | 0.01 |
| `sd_commitment_fee_rt` | Commitment fee rate | % p.a. | 0.00875 |
| `sd_input_leverage` | Input leverage (override) | % | 0.75 |
| `sd_sizing_method` | Sizing method: 1 = calculated, 2 = input | switch | 1 |
| `sd_incl_merchant_cfads` | Include merchant revenue in CFADS for sizing (1=yes, 0=no) | flag | 0 |

### Example InpC snippet

```
## h_senior_debt_inputs: Senior debt inputs

  /// @label Senior debt commitment
  /// @unit $ 000s
  input sd_commitment = [500000]

  /// @label Reference rate
  /// @unit % p.a.
  input sd_ref_rate = [0.05]

  /// @label Senior debt margin - repayment period
  /// @unit % p.a.
  input sd_margin_rpmt = [0.02]

  /// @label Senior debt margin - construction period
  /// @unit % p.a.
  input sd_margin_const = [0.0175]

  /// @label Day count basis
  /// @unit days
  input sd_dcb = [360]

  /// @label Senior debt target DSCR
  /// @unit ratio
  input sd_target_dscr = [1.30]

  /// @label Senior debt upfront fee rate
  /// @unit %
  input sd_upfront_fee_rt = [0.01]

  /// @label Senior debt commitment fee rate
  /// @unit % p.a.
  input sd_commitment_fee_rt = [0.00875]

  /// @label Senior debt input leverage
  /// @unit %
  input sd_input_leverage = [0.75]

  /// @label Senior debt sizing method (1=calculated, 2=input)
  /// @unit switch
  input sd_sizing_method = [1]

  /// @label Include merchant revenue in CFADS for sizing
  /// @unit flag
  input sd_incl_merchant_cfads = [0]
```

---

## Required External References

Find or create these in your model. The names below are examples — match them to whatever exists.

### Project costs (Project costs section, same sheet)

| Description | Example Name | Notes |
|-------------|-------------|-------|
| Project costs to be financed (per period) | `prj_cst_financed[n]` | Includes financing costs (circular) |
| Total project costs to be financed | `tot_financed` | `SUM(prj_cst_financed[:])` |

### CFADS (Financial Statements / cashflow waterfall)

| Description | Example Name | Notes |
|-------------|-------------|-------|
| CFADS for senior debt | `cfads[n]` | Cashflow available for senior debt service |
| Merchant revenue (e.g. PWA / spot) | `merchant_rev[n]` | Optional — only if a portion is excluded from sizing |

### Timing flags (Time sheet)

| Description | Example Name | Notes |
|-------------|-------------|-------|
| Days in period | `days_in_period[n]` | Calendar days per period |
| End of construction period flag | `end_const_flag[n]` | =1 in the last construction period (used to seed discount factor =1) |
| Construction period flag | `const_period_flag[n]` | =1 during construction |
| Financial close date flag | `fin_close_flag[n]` | =1 in the financial close period |
| Loan life flag | `sd_loan_life_flag[n]` | =1 during the repayment period (post-construction, pre-maturity) |

> **Adapt for your model**: The discount factor in this skill seeds `=1` at the end-of-construction period and discounts backward through operations. Check your timeline convention — if your model discounts forward from a different point, adjust the `disc_fct` formula accordingly.

---

## Calculations

All calculations live under a top-level header `# h_senior_debt: SENIOR DEBT` on the project finance sheet.

### Part 1: Debt Capacity

The discount factor is built up to the end of construction, then `target debt service / DSCR` is discounted back to give the NPV of debt the cashflows can support.

```
# h_senior_debt: SENIOR DEBT

  ## h_debt_capacity: Debt capacity

    /// @label All-in repayment period interest rate
    /// @unit %
    calc all_in_rpmt_rate = {{sd_ref_rate}}+{{sd_margin_rpmt}}

    /// @label Period senior debt discount rate
    /// @unit rate
    calc[n] prd_disc_rt = {{all_in_rpmt_rate}}/{{sd_dcb}}*{{days_in_period[n]}}

    /// @label Senior debt discount factor
    /// @unit factor
    calc[n] disc_fct = IF({{end_const_flag[n]}}=1,1,{{disc_fct[n-1]}}/(1+{{prd_disc_rt[n]}}))

    /// @label Merchant revenue excluded from CFADS for sizing
    /// @unit $ 000s
    calc[n] merch_excl = {{merchant_rev[n]}}*(1-{{sd_incl_merchant_cfads}})

    /// @label CFADS for sizing
    /// @unit $ 000s
    calc[n] cfads_for_sizing = {{cfads[n]}}-{{merch_excl[n]}}

    /// @label Senior debt service at target ratio
    /// @unit $ 000s
    calc[n] target_debt_svc = {{cfads_for_sizing[n]}}/{{sd_target_dscr}}*{{sd_loan_life_flag[n]}}

    /// @label Debt capacity
    /// @unit $ 000s
    calc debt_capacity = SUMPRODUCT({{disc_fct[:]}},{{target_debt_svc[:]}})

    /// @label Leverage at debt capacity
    /// @unit %
    calc leverage_calc = {{debt_capacity}}/{{tot_financed}}

    /// @label Senior debt leverage
    /// @unit %
    calc leverage = INDEX(§{{leverage_calc}},{{sd_input_leverage}}§,{{sd_sizing_method}})
```

#### How debt capacity works

1. **All-in rate**: Reference rate + repayment-period margin.
2. **Period discount rate**: Annual rate × days in period / day count basis.
3. **Discount factor**: Recursive series — `=1` at end of construction, then `disc_fct[n-1] / (1 + prd_disc_rt[n])` walking back. Discounts each future debt-service amount to financial close.
4. **CFADS for sizing**: Optionally subtract merchant revenue (uncontracted, riskier cashflow). The toggle `sd_incl_merchant_cfads` switches this on/off.
5. **Target debt service**: `CFADS / target DSCR`, gated by the loan life flag (only periods where debt is outstanding contribute).
6. **Debt capacity**: `SUMPRODUCT(discount factor, target debt service)` = NPV of allowed debt service stream.
7. **Leverage**: Calculated leverage = capacity / total financed. The `INDEX` switch selects between the calculated leverage (1) and the input leverage (2).

> **Adapt for your model**: If your model has no merchant revenue, drop `merch_excl` and `sd_incl_merchant_cfads`, and use `cfads[n]` directly. If the discount factor is built differently (e.g. seeded at financial close and discounting forward), restructure the recursion accordingly.

---

### Part 2: Drawdown

Drawdowns scale project costs by the chosen leverage.

```
  ## h_drwdn: Senior debt drawdown

    /// @label Senior debt drawdown
    /// @unit $ 000s
    calc[n] sd_drawdown = {{prj_cst_financed[n]}}*{{leverage}}
```

#### How drawdowns work

Each period's drawdown is the project cost financed in that period × leverage. Because `prj_cst_financed[n]` includes financing costs (which depend on the balance), this is the entry point of the construction-period sizing loop.

> **Adapt for your model**: Some models cap drawdowns at the commitment with `MIN(...,sd_commitment-SUM(sd_drawdown[:n-1]))`. For a simple model where the commitment is set high enough to never bind, the simple form above is fine. If commitment binding matters, add the cap.

---

### Part 3: Balance Corkscrew

```
  ## h_senior_debt_1: Senior debt

    /// @label Senior debt balance BEG
    /// @unit $ 000s
    calc[n] sd_bal_beg = {{sd_bal[n-1]}}

    /// @label Senior debt balance
    /// @unit $ 000s
    calc[n] sd_bal = {{sd_bal_beg[n]}}+{{sd_drawdown[n]}}-{{sd_principal_pos[n]}}
```

#### How the balance works

Standard corkscrew: BEG passes through prior period's END (`sd_bal[n-1]`), then `sd_bal = BEG + draws − principal repayments`. The BEG line sits **immediately above** the BAL line (corkscrew rule), with no items between them.

`sd_principal_pos` is defined in Part 5 below; the balance references the positive (calculation-side) version.

---

### Part 4: Repayment-Period Interest

```
  ## h_rpmt_prd_int: Senior debt repayment period interest

    /// @label Senior debt repayment period interest POS
    /// @unit $ 000s
    calc[n] sd_int_pos = {{sd_bal_beg[n]}}*{{all_in_rpmt_rate}}/{{sd_dcb}}*{{days_in_period[n]}}*{{sd_loan_life_flag[n]}}

    /// @label Senior debt repayment period interest
    /// @unit $ 000s
    calc[n] sd_int = -1*{{sd_int_pos[n]}}
```

#### How repayment interest works

`BEG balance × all-in rate × days / day count basis`, gated by the loan life flag so that no repayment-period interest is charged before/after the operations window. Construction-period interest is calculated separately as IDC (Part 8) at a different margin.

The `_pos` version is used for sculpting (Part 5) and for the financing-costs aggregation; the negative version feeds the income statement.

---

### Part 5: Sculpted Principal Repayment

Sculpting takes the target debt service computed in Part 1 and subtracts interest to get principal — this is what makes total debt service track CFADS at the target DSCR.

```
  ## h_sculpted_principal_rpmt: Senior debt sculpted principal repayment

    /// @label Senior debt sculpted repayment POS
    /// @unit $ 000s
    calc[n] sd_principal_pos = {{target_debt_svc[n]}}-{{sd_int_pos[n]}}

    /// @label Senior debt sculpted repayment
    /// @unit $ 000s
    calc[n] sd_principal = -1*{{sd_principal_pos[n]}}
```

#### How sculpting works

By construction, `principal + interest = target debt service = CFADS / target DSCR`. So the actual DSCR in each period equals the target DSCR (subject to solver convergence and the discount factor being built at the same rate).

This calc has a circular dependency with the balance: principal feeds the balance corkscrew, the balance drives interest, and interest is subtracted from target debt service to get principal. The solver resolves this period-by-period as a forward roll.

> **Adapt for your model**: For non-sculpted facilities (e.g. equal-instalment), replace this with a fixed schedule. Sculpting is the project-finance default; equal-instalment is unusual outside corporate facilities.

---

### Part 6: Upfront Fee

```
  ## h_upfront_fee: Upfront fee

    /// @label Upfront fee
    /// @unit $ 000s
    calc[n] sd_upfront_fee = {{sd_commitment}}*{{sd_upfront_fee_rt}}*{{fin_close_flag[n]}}
```

#### How the upfront fee works

`Commitment × rate × FC date flag`. Fires once in the financial close period.

---

### Part 7: Commitment Fee

The commitment fee accrues on the undrawn commitment during construction.

```
  ## h_commitment_fee: Commitment fee

    /// @label Undrawn commitment
    /// @unit $ 000s
    calc[n] sd_undrawn = MAX({{sd_commitment}}-{{sd_bal_beg[n]}},0)

    /// @label Commitment fee
    /// @unit $ 000s
    calc[n] sd_commitment_fee = {{sd_undrawn[n]}}*{{sd_commitment_fee_rt}}*{{days_in_period[n]}}/{{sd_dcb}}*{{const_period_flag[n]}}
```

#### How the commitment fee works

`Undrawn balance × rate × days / day count basis`, only during construction. The `MAX(...,0)` guards against the BEG balance temporarily exceeding the commitment due to solver oscillation.

---

### Part 8: Interest During Construction

```
  ## h_int_dur_const: Interest during construction

    /// @label All-in construction period interest rate
    /// @unit %
    calc all_in_const_rate = {{sd_ref_rate}}+{{sd_margin_const}}

    /// @label Interest during construction
    /// @unit $ 000s
    calc[n] sd_idc = {{sd_bal_beg[n]}}*{{all_in_const_rate}}*{{days_in_period[n]}}/{{sd_dcb}}*{{const_period_flag[n]}}
```

#### How IDC works

`BEG balance × construction all-in rate × days / day count basis`, only during construction. The construction margin (`sd_margin_const`) is typically lower than the repayment margin, reflecting the lender's pre-COD risk pricing structure.

---

### Part 9: Financing Costs

Aggregate all construction-period financing items into a single line that feeds back into project costs to be financed.

```
  ## h_financing_costs: Financing costs

    /// @label Financing costs POS
    /// @unit $ 000s
    calc[n] sd_fin_costs_pos = {{sd_upfront_fee[n]}}+{{sd_commitment_fee[n]}}+{{sd_idc[n]}}

    /// @label Financing costs
    /// @unit $ 000s
    calc[n] sd_fin_costs = -1*{{sd_fin_costs_pos[n]}}
```

#### How financing costs work

`sd_fin_costs_pos` is the positive-side aggregation used in the project costs roll-up (these costs are funded by the facility itself, capitalised into the WIP asset). The negative version feeds the cash flow waterfall.

This line **closes the construction-period circular**: project costs → drawdown → balance → IDC + commitment fee + upfront fee → financing costs → project costs.

---

## Financial Statement Integration

| Output | Sign | Where it feeds | Notes |
|--------|------|----------------|-------|
| `sd_drawdown[n]` | + | Sources of funds; financing activities (CF) | Also reduces equity drawdown via `(1 − leverage)` |
| `sd_principal[n]` | − | Financing activities (CF) | Sculpted principal repayments |
| `sd_int[n]` | − | Income statement (interest expense, above PBT) | Repayment-period interest |
| `sd_bal[n]` | + | Balance sheet (non-current liabilities) | Outstanding debt |
| `sd_fin_costs[n]` | − | Cash flow waterfall (uses of funds during construction) | Sum of upfront + commitment + IDC |
| `sd_fin_costs_pos[n]` | + | Project costs to be financed | Capitalised into WIP / fixed asset base |
| `sd_upfront_fee[n]` | + | Sources & uses (uses) | Optional standalone reporting |
| `sd_commitment_fee[n]` | + | Sources & uses (uses) | Optional standalone reporting |
| `sd_idc[n]` | + | Sources & uses (uses) | Optional standalone reporting |
| `debt_capacity` | + | Metrics / sizing summary | Reporting only |
| `leverage` | + | Equity drawdown calc — `equity_draw = prj_cst × (1 − leverage)` | Drives the equity side |
| `sd_bal[n]` | + | LLCR (debt outstanding denominator) | Metrics sheet |
| `sd_drawdown[n]`, `sd_fin_costs_pos[n]` | + | Average cost of debt (XIRR) | Metrics sheet |

### Cash flow waterfall position

```
EBITDA
- Tax
- Working capital movement
= CFADS
+ sd_int                      (negative, repayment-period interest)
+ sd_principal                (negative, principal)
= Cash flow after debt service
```

### Project costs feedback

```
prj_cst_financed[n] = construction_costs[n] + sd_fin_costs_pos[n] - op_cashflow[n]
```

The `sd_fin_costs_pos[n]` term is what creates the construction-period circular.

---

## Key Requirements

| Requirement | Implementation |
|-------------|----------------|
| All inputs on InpC | Never hardcode rates, margins, DSCR, commitment in formulas |
| Facility-prefixed labels | Use "Senior debt ..." prefix on labels — model may later add SHL, mezzanine, WCF, EBL with their own interest lines |
| Sign convention | All calculations positive on this sheet; `_pos` suffix where the negative version also exists; final `-1*` flip for IS / CF feeds |
| Corkscrew layout | `sd_bal_beg` directly above `sd_bal`, BEG label ends in "BEG", BEG formula is clean pass-through `{{sd_bal[n-1]}}` |
| Discount factor seeding | `=1` at end of construction; recursion only over the loan-life window |
| Loan life flag gating | Repayment interest, target debt service, sculpted principal all gated by `sd_loan_life_flag` |
| Construction flag gating | IDC and commitment fee gated by `const_period_flag` |
| Switch for sizing method | `INDEX(§calculated, input§, switch)` — keeps both leverages visible for audit |
| Solver-resolved circulars | Construction sizing loop and sculpting forward roll both require Mastersolve to converge |
| Day-count consistency | Same `sd_dcb` for repayment interest, commitment fee, IDC; do not mix 360/365 within one facility |

---

## Verification

After pushing, grep `workspace/values.jsonl` to confirm:

- `debt_capacity` is positive and roughly `tot_financed × leverage_calc`
- `leverage` equals `leverage_calc` when `sd_sizing_method = 1`, equals `sd_input_leverage` when `=2`
- `sd_drawdown[n]` is non-zero only during construction; total drawdowns ≈ `tot_financed × leverage`
- `sd_bal[n]`: zero before financial close, peaks at end of construction, declines to zero by maturity
- `sd_int_pos[n]`: zero outside the loan-life window; declines as the balance amortises
- `sd_principal_pos[n] + sd_int_pos[n] ≈ target_debt_svc[n]` in every operating period (sculpting check)
- `target_debt_svc[n] × sd_target_dscr ≈ cfads_for_sizing[n]` in every operating period (DSCR check)
- `sd_upfront_fee[n]` non-zero only in the financial close period; total = `sd_commitment × sd_upfront_fee_rt`
- `sd_commitment_fee[n]` non-zero only during construction, decreasing as drawdowns accumulate
- `sd_idc[n]` non-zero only during construction, increasing as the balance builds
- `sd_fin_costs_pos[n] = sd_upfront_fee[n] + sd_commitment_fee[n] + sd_idc[n]` for every period
- Sum of total drawdowns − sum of total principal repayments ≈ 0 (debt fully repaid by maturity)
- Solver convergence: re-running push should produce identical values (no further drift)
