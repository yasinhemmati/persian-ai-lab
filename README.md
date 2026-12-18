# Persian AI Evaluation Lab
**Yasin Hemmati · Persian editor and English language teacher**

How much can a single word change an answer? This interactive portfolio explores how Persian spelling, tone, context and factual accuracy affect an AI response.

[Open the portfolio PDF](Persian-Evaluation.pdf) · [Evaluation rubric](Method.pdf) · [Résumé](Yasin-Hemmati-CV.pdf) · [LinkedIn](https://www.linkedin.com/in/yasinhemmati/)

## Try a comparison

Open the website and choose an exercise in the evaluation lab. Pick a response before revealing the draft assessment. You can also record a different verdict and export your reasoning as JSON.

| Case | What to look for |
| --- | --- |
| FA-01 | A missing Persian half-space in می‌بینمت |
| FA-16 | The difference between optional and prohibited |
| FA-31 | Why “I don’t buy it” can express disbelief |
| FA-49 | How a denominator changes a reported pass rate |

## Dataset and limits

The [JSON](cases.json) and [CSV](cases.csv) files contain 50 constructed pairs across proofreading, response evaluation, preference ranking, translation, localization and evidence checks. Each includes two responses, a suggested preference, an explanation, a severity label and ratings across six dimensions.

These AI-assisted practice examples and draft judgments are pending personal review. They are not client work or an empirical benchmark. Each pair includes a reference answer rated 5 across the rubric by design.

## Local use

Open index.html in a browser. The static site needs no build or API keys. Review notes stay in browser storage and can be exported. A shared browser profile may expose saved notes to other users.

The website loads cases.js for offline use. Keep it synchronized with the JSON and CSV when editing the examples. Font license notices are included alongside the corresponding assets.
