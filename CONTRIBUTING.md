# Contributing to Awesome Capital Gains Tax

Thank you for contributing! Capital gains tax rules are complex, frequently misunderstood, and have major financial consequences — accurate, well-sourced information is critical.

---

## What We Welcome

### Highest Priority

- **TCJA expiration updates (2026)** — If Congress acts (extends, modifies, or allows expiration), update the TCJA section immediately with the legislative action and effective dates.
- **Annual rate threshold updates** — IRS adjusts LTCG rate thresholds for inflation each October/November. Annual updates to the rate tables are always welcome.
- **New IRS guidance on unsettled areas** — DeFi, NFTs, crypto staking, and digital asset CGT treatment are evolving. Any new IRS notices, rulings, or final regulations should be added immediately.
- **State CGT rate changes** — State legislatures change capital gains treatment periodically (e.g., Washington's 2021 CGT on high earners). Corrections with official state source citations are welcome.
- **Court case outcomes** — Tax Court or appellate decisions that clarify CGT treatment of specific assets or transactions.
- **Formula corrections** — Any mathematical error in CGT calculations should be reported immediately with an issue, the correct formula, and the IRS citation.

### General Contributions

- New sections for asset types not yet covered (ESOP, partnership interests, Section 1231 assets)
- Code implementations in additional languages (TypeScript, R, Go)
- 1031 exchange rule clarifications and updates
- Inherited asset step-up updates (Congress has periodically proposed eliminating the step-up — note any changes)

---

## What We Don't Accept

- Strategies that misrepresent the nature of transactions to avoid taxes (legal tax minimization is fine; misrepresentation is not)
- Resources from practitioners with undisclosed conflicts of interest
- State tax data sourced from third parties rather than official state tax authorities
- Crypto tax resources that contradict current IRS guidance without noting the legal uncertainty

---

## Accuracy Standards

### Tax Law Citations

Every claim about tax treatment must cite:
- A specific IRS publication (Pub 544, Pub 550, Pub 523)
- An IRS Topic number (e.g., Topic 409)
- An IRS Form/Schedule instruction
- An IRS Notice or Revenue Ruling
- A Tax Court or appellate decision (for case law)

Practitioner opinions without IRS backing are acceptable only when clearly labeled as "tax practitioner consensus" or "IRS position unclear."

### Unsettled Areas

When CGT treatment is genuinely uncertain, use this format:

```markdown
**Current IRS Position:** [What IRS has said]
**Contested:** [What is disputed and why]
**Practical Guidance:** [What most practitioners recommend pending resolution]
**Monitor:** [Link to IRS or court docket for updates]
```

### Rate Table Updates

When updating LTCG rate thresholds:
1. Source must be the IRS Revenue Procedure (Rev. Proc. YYYY-XX) from IRS.gov
2. Update all three filing status rows simultaneously
3. Update the "Last Updated" date in the README header
4. Note if thresholds changed significantly from prior year

---

## How to Contribute

### For Urgent Updates (IRS Guidance, TCJA Changes)

1. Open an issue immediately with `[URGENT]` in the title
2. Include: Document number, effective date, what changed, IRS.gov link
3. We'll fast-track the review

### For Standard Contributions

1. Fork the repository
2. Create a branch: `git checkout -b update/2027-ltcg-thresholds`
3. Make changes with citations
4. Submit Pull Request with what changed and why

---

## Code Contribution Standards

All CGT calculation code must:
- Specify the tax year in the function docstring
- Cite the specific IRS provision (e.g., "Section 1(h)(11) for qualified dividends")
- Handle edge cases: zero gain, zero income, MFS filing status
- Include the NIIT interaction where relevant
- Show at least 2 examples — one where 0% rate applies, one at higher rates

---

## Questions?

Open an issue with the `question` label. For contested tax positions (especially around crypto, real estate, and new financial instruments), note the specific transaction type and what guidance currently exists.
