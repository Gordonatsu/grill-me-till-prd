---
name: inference-control-review
description: Test whether "anonymised" or aggregated data really protects people — re-identification, database reconstruction, active attacks, rich and location data, when differential privacy helps. Use before publishing datasets, "can we share this".
---

# Inference Control Review

Lots of people want to believe you can turn sensitive personal data into an industrial raw material by stripping off overt identifiers such as names. This only works in some well-defined special cases, such as a national census — where there is a solid theory in the form of differential privacy. In most cases the data is too rich and re-identification is easy.

Constant hype about big data and machine learning makes the education task harder, just as those technologies make anonymity harder still.

## 1. Establish what is being claimed

Ask precisely: anonymised, de-identified, pseudonymised, aggregated, or differentially private? These are different claims with different failure modes. "We removed the names" is not a claim about re-identification.

Then ask what the attacker is assumed to know. Every inference-control claim is relative to a threat model. If the model is "an attacker with no side information", say so, and say what happens when that assumption fails — because it will.

## 2. Check for reconstruction, not just re-identification

The stronger attack is not "I can find Alice in the table" but "I can reconstruct the table".

If queries on a database each return an approximation to a linear function of private bits, then as long as the error is small enough, the number of queries needed to reconstruct the database does not grow too quickly. Reconstruction attacks are linear algebra: rather than crafting targeted tracker queries, an attacker makes many random queries and solves the system.

A census worked example makes the scale concrete. The 2010 edited microdata file held 44 bits of confidential data per resident — 1.7Gb in total — but the published microdata summaries contained far more than that. Writing everything out gives several billion simultaneous equations, which can in principle be solved for the confidential data. In practice, census staff got all the variables right about 38% of the time, covering a bit under 20% of the population, using four servers for a month.

**Review question:** how much does the published output reveal in total, compared with the confidential data it is derived from? If the output is larger than the secret, reconstruction is a linear-algebra problem, not a matter of luck.

## 3. Check for active and tracker attacks

Classical statistical disclosure control assumed a passive analyst running pre-approved queries. Assume instead an attacker who chooses queries adaptively, issues many of them, and can insert or modify records if the system allows writes.

- Can a user issue arbitrarily many queries, or is there a budget?
- Can a user influence the data — by adding a record, or by being one of the subjects?
- Does the system notice a series of queries that together target one individual?

## 4. Treat rich, preference, location and social data as hostile

Re-identification gets easier as data gets richer. Medical data with dates and geography, preference and search data, location traces and social graphs have all been shown to single out individuals at high rates.

- Are quasi-identifiers present — dates, postcodes, ages, rare categories, device identifiers?
- Does any single field have a long tail? Rare values identify.
- Is the dataset linkable to something already public?

**A rule of thumb:** if any individual in the dataset is unique on the combination of published fields, the dataset is not anonymous.

## 5. If differential privacy is proposed, check it is really applied

Differential privacy bounds how much any one individual's contribution can change the output. Noise is calibrated to the sensitivity of the data, and the mechanisms compose, so the accounting is tractable. It limits disclosure even against an adversary with unbounded computational power and copious side information — the statistical equivalent of the one-time pad.

Check:

- **Is there an actual privacy budget?** Small values give strong privacy; a large one is close to publishing raw data. The value is a policy choice, not a technical default.
- **Is the budget tracked across queries?** Composition is the whole point. A mechanism that answers unlimited queries within one budget is not differentially private.
- **Is it applied to everything, or to one table among many?** The census lesson is that piecemeal suppression does not work: the old approach only protected households that happened to be swapped, and publishing exact block-level counts was a real vulnerability. Partial application leaves the same hole.
- **Are the consequences accepted?** Numbers will not add up. Published tribal membership figures will not sum to the published total. That has to be explained to the public rather than quietly fixed.
- **Is it worth it?** Differential privacy is a real cost in accuracy. The census analysis suggested a budget value around 4 to 6 on an economic trade-off between better statistics and identity theft. If the data is low-sensitivity and the audience is internal, the cost may not be justified.

## 6. Be honest about the gap between law and practice

Policymakers, marketers and medical researchers want so hard to believe anonymity is a magic solution that it is difficult to disabuse them. Privacy-preserving federated machine learning is the latest magic potion; it may work in edge cases, but there is a real risk it turns out to be a variant of the snake oil sold about anonymisation for forty years.

If the honest answer is "this dataset cannot be shared safely", say that, and say what would have to change — less richness, a real budget, a different audience, or a different question.

## Output

State the claim being made, the threat model it assumes, the fields that carry re-identification risk, whether reconstruction is feasible, whether a privacy budget exists and is enforced, and the residual risk in plain words. If the data cannot be made safe for the intended use, say so rather than proposing a mitigation that only narrows the gap.
