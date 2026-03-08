# ODA SOP (Weekly)

## Goal
Minimize physical store trips by combining weekly dinner shopping and ongoing household needs into one Oda order.

## Sources of truth
- Dinner planning + recipes: Food Google Sheets
- Ongoing household items: `shared/handleliste.md`
- Weekly combined order list: create/update dedicated sheet tab for the current week

## Weekly cadence
- Saturday: proactively ask Peter + Elise for constraints and wishes.
- Then generate final weekly order list.

## Saturday intake questions (fixed)
1. Any guest meals next week?
2. Any days you eat away from home?
3. Any special meal wishes?
4. Any must-buy household/apotek/baby items not yet in handleliste?

## Build flow
1. Read approved dinner plan for next week from Food flow.
2. Expand ingredients per dinner.
3. Merge with ongoing `shared/handleliste.md` items.
4. De-duplicate and normalize names.
5. Map each line to Oda URL from Sheets where possible.
6. Mark unresolved lines (search fallback needed).

## Oda execution flow (stability first)
- Add items in batches of max 10.
- After each batch, verify cart count and continue.
- Prefer direct product URLs.
- Use search fallback only when URL missing.

## Final pre-check before asking to pay
- expected unique items vs cart unique items
- list of missing items
- obvious duplicates to review
- final delivery slot
- final total

## Checkout rule
Only press final payment step after explicit user confirmation.
