# Decision record

Name: Akidul Islam Jim
Roll: bsse1519
Repository URL: https://github.com/JimIITDU/ase-2026-assignment4-retrieval

## Baseline

```
questions 50   Recall@10 0.76   MRR 0.67   no-answer 0.60   stale 0.07   0.1 ms/query

slice              n   recall      MRR
bangla             6     1.00     0.83
bangla→english     6     0.00     0.00
banglish           5     0.60     0.50
course_code        5     1.00     0.77
date               5     0.40     0.27
english            8     1.00     1.00
permission         3     1.00     1.00
stale              3     1.00     1.00
table              4     1.00     0.88
```

## D1. Tokenizer

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| split (baseline) | 0.76 | 0.67 | none. no-answer 0.60, stale 0.07 |
| words | 0.77 | 0.67 | date recall +0.10, table MRR -0.06. no-answer fell to 0.20 |
| stem | 0.77 | 0.67 | same as words, stale 0.07 to 0.04. no-answer 0.20 |
| ngrams | 0.77 | 0.71 | bangla, course_code, date MRR up. no-answer 0.00, stale 0.13, 0.4 ms/query (4x slower) |

**I chose:** stem

**Because:** I chose stem because recall went from 0.76 to 0.77 and the stale number went down from 0.07 to 0.04. I did not choose ngrams because it returns a result even for questions with no answer (no-answer 0.00), it raised the stale number to 0.13, and it is 4 times slower.

**What it costs:** The cost is that no-answer dropped from 0.60 to 0.20, so search now gives a wrong notice for more questions that have no answer. Stem also does not help Bangla questions about English notices (still 0.00).

## D2. Chunking

(Tested on top of stem. Recall, MRR, no-answer and stale are absolute values.)

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) | 0.77 | 0.67 | no-answer 0.20, stale 0.04 |
| heading | 0.81 | 0.72 | date recall 0.50 to 0.70, banglish recall 0.60 to 0.80, bangla MRR 0.92. no-answer 0.20, stale 0.04 |
| heading + add_title | 0.81 | 0.70 | date MRR 0.65. no-answer 0.00, stale 0.07, stale-slice MRR 0.73 (was
