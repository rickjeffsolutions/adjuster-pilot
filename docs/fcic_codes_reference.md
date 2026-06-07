# FCIC Crop & Damage Codes — Loss Worksheet Reference

**Last updated by me:** sometime in November, pulled from the 2019 USDA/RMA Actuarial Data Master (ADM) PDF. If something's wrong blame the PDF, it was 340 pages and half of it was footer.

> ⚠️ NOTE: these codes change every crop year. RMA publishes updates in the spring. I have not checked if anything changed since 2022. Fernanda said she'd verify but that was like 6 months ago. See #441.

---

## Crop Codes (Type 90 — most common for field crops)

These are the ones we actually use in `auto_populate_worksheet.py`. The full list is in the ADM but honestly nobody uses the exotic ones.

| Crop Code | Crop Name | Notes |
|-----------|-----------|-------|
| 0041 | Corn | includes popcorn, sweet corn handled separately |
| 0081 | Soybeans | |
| 0011 | Wheat | winter wheat only — spring wheat is 0014, don't mix these up |
| 0014 | Spring Wheat | see above. caused a 3-week headache in Bismarck, ND cluster |
| 0021 | Cotton | upland only, extra-long staple is 0023 |
| 0023 | ELS Cotton | |
| 0051 | Grain Sorghum | aka milo, some adjusters still write "milo" on paper forms |
| 0091 | Barley | |
| 0182 | Sunflowers | oil type |
| 0188 | Sunflowers (NSO) | non-oil / confectionery. yes they have different codes. no I don't know why |
| 0463 | Canola | also rapeseed, code is the same |
| 0212 | Oats | |
| 0071 | Tobacco | flue-cured |
| 0072 | Tobacco | burley — TODO: double-check with Dmitri that we're parsing 71 vs 72 correctly in the intake form |
| 0016 | Durum Wheat | |
| 0092 | Dry Beans | navy, black, pinto — all grouped here which seems wrong to me |
| 0235 | Potatoes | |
| 0102 | Sugarbeets | |
| 0152 | Peanuts | runner type |
| 0155 | Peanuts | virginia type. there are four types total. we only handle runner and virginia right now |
| 0171 | Rice | long grain |
| 0176 | Rice | medium/short grain |
| 0801 | Apples | |
| 0802 | Grapes | table grapes |
| 0805 | Peaches | |
| 0832 | Almonds | |
| 0836 | Walnuts | |
| 0848 | Citrus | Valencia oranges, navels are different I think?? need to verify |

---

## Damage / Loss Cause Codes

Pulled from Section 6 of the 2019 ADM. These go in the `cause_of_loss` field on the worksheet. **Do not invent codes.** I found a claim where someone put "999" for "other" and it bounced from the IRS system for 40 days. 40 days.

| Code | Cause | Notes |
|------|-------|-------|
| 01 | Drought | most common one. if moisture deficit is <25% of normal use 01 |
| 02 | Excess Moisture / Rainfall | |
| 03 | Hail | |
| 04 | Wind | includes downbursts, derechos |
| 05 | Flood | riverine flooding specifically |
| 06 | Hurricane / Tropical Depression | |
| 07 | Tornado | |
| 08 | Freeze / Frost | use for temp events, not the same as winter kill |
| 09 | Snow / Ice | |
| 10 | Fire | wildfire — structure fire is NOT covered, adjuster has to note this |
| 11 | Lightning | direct strike damage |
| 13 | Insects | only if the policy has insect coverage! check before populating |
| 14 | Plant Disease | |
| 15 | Wildlife / Animal Damage | deer, elk, geese, etc. we had a claim once that was geese. an entire section. geese |
| 18 | Failure of Irrigation Supply | |
| 21 | Earthquake | |
| 22 | Volcanic Eruption | included this for completeness, we've never had one, I hope we never do |
| 23 | Avalanche | |
| 27 | Excessive Heat | distinct from drought — high temps without moisture deficit |
| 34 | Winter Kill | |
| 38 | Decline | multi-year loss in perennial crops |
| 58 | Other (Documented) | this is the approved "other" — NOT 999. NOT 000. 58. |

---

## Practice / Type Codes

These qualify the crop code. Not always required but the worksheet throws a warning if they're missing for certain crops. I hardcoded the common ones in `fcic_validator.py` around line 847 but it's not comprehensive.

| Practice Code | Meaning |
|---------------|---------|
| 002 | Irrigated |
| 003 | Non-Irrigated (Dryland) |
| 053 | Organic |
| 097 | High Risk — do not auto-approve, flag for supervisor |

---

## Unit Structure Codes

Honestly these are the most confusing part of the whole system. The FCIC documentation is not helpful. This is my best understanding after talking to three different adjusters and reading the same paragraph eight times.

| Code | Type | What It Means |
|------|------|---------------|
| 00 | Basic Unit | one FSN (farm serial number), one operator. simple. |
| 01 | Optional Unit | same FSN but split by section, township, range. requires election |
| 02 | Enterprise Unit | aggregated across FSNs — common for large operations |
| 03 | Whole Farm Unit | everything. the whole farm. |
| 10 | Special Unit — Irrigated | when irrigated acres are separated from dryland |

> спасайся кто может if you get a claim with enterprise units and multiple crop types. I'm serious. call Fernanda.

---

## Notes on Auto-Population Logic

The `auto_populate_worksheet()` function in `loss_worksheet.py` uses these codes to fill sections 1 through 7 of the RMA-approved form. Section 8 (adjuster certification) is never auto-populated — legal said no and honestly fine by me.

Known issues (as of whenever I last touched this):
- Cause code 38 (Decline) doesn't work right with perennial crops that have a multi-year APH. JIRA-8827. blocked since March 14. no ETA.
- The crop code for medium grain rice (0176) keeps getting overwritten with 0171 if the adjuster edits the form after auto-pop runs. Rafaela noticed this. TODO fix before next season, it's embarrassing.
- Practice code 053 (Organic) triggers a premium recalculation that sometimes fails silently. We know. CR-2291. 不要问我为什么.

---

## Where to get the real codes

- RMA Actuarial Data Master (ADM): https://www.rma.usda.gov/en/Information-Tools/Summary-of-Business/Actuarial-Data-Master
- FCIC Crop Insurance Handbook (CIH): look for the most recent crop year edition
- Ask someone at the USDA Risk Management Agency if you need something exotic. They're actually pretty helpful. Surprisingly.

---

*this doc is not a substitute for reading the actual FCIC publications. I am one person and I wrote most of this between 11pm and 2am in a Bismarck hotel while the heat wasn't working.*