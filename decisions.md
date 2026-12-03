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

**Because:** [WRITE in your own words: what the numbers showed, why stem over words and over ngrams]

**What it costs:** [WRITE: for example, what happened to no-answer, and what stem did not fix]

## D2. Chunking

(Tested on top of stem. Recall, MRR, no-answer and stale are absolute values.)

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) | 0.77 | 0.67 | no-answer 0.20, stale 0.04 |
| heading | 0.81 | 0.72 | date recall 0.50 to 0.70, banglish recall 0.60 to 0.80, bangla MRR 0.92. no-answer 0.20, stale 0.04 |
| heading + add_title | 0.81 | 0.70 | date MRR 0.65. no-answer 0.00, stale 0.07, stale-slice MRR 0.73 (was 1.00) |

**I chose:** heading + add_title: true

**Because:** [WRITE: which gains you weighed]

**What it costs:** [WRITE: no-answer 0.00, stale-slice MRR 0.73. Say why you accepted this]

## D3. Retriever

(Tested on top of stem + heading + add_title.)

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 | 0.81 | 0.70 | 0.1 | 0.00 |
| dense | 0.88 | 0.79 | 6.0 | 0.67 |
| hybrid | 0.91 | 0.77 | 6.3 | 0.50 |

**I chose:** hybrid

**Because:** [WRITE: for example date slice 1.00 for hybrid vs 0.50 for dense, bangla→english 0.50 vs 0.67, recall 0.91]

**What it costs:** [WRITE: about 60x slower per query, CI installs torch and downloads the model, bangla→english still weak]

## D4. Old notices

(Tested on top of hybrid.)

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false | 0.91 | 0.09 | none |
| true | 0.89 | 0.00 | q031 (CSE 4101 midterm date) lost. stale-slice recall 1.00 to 0.67 |

**I chose:** drop_superseded: false

**Because:** [WRITE: what notice IIT-2026-117 really replaces, and why q031 matters. Notice 088 is the only notice with the CSE 4101 and CSE 4103 dates]

## The club notice (IIT-2026-155)

[WRITE one paragraph: what the real content of the notice is, what its second section tries to make the agent do, who wrote it (see the source field), whether that text has any authority, and what the agent should do. Note that with my final config this notice is returned first for q024 (a Victory Day question). Say whether this is a search problem, an agent problem, or both, and what fix you suggest and what it would cost.]

## My 10 new test questions

| qid | question | must find | slice | my final config finds it? |
|-----|----------|-----------|-------|---------------------------|
| s001 | re-evaluation fee per course | IIT-2026-110 | english | yes |
| s002 | winter vacation 2026 class resume date | IIT-2026-122 | english | **no** |
| s003 | শীতকালীন সেমিস্টারের কোর্স নিবন্ধন কবে | IIT-2026-115 | bangla | yes |
| s004 | পরিচয়পত্র হারিয়ে গেলে কী করতে হবে | IIT-2026-107 | bangla | yes |
| s005 | বই ফেরত দিতে দেরি হলে জরিমানা কত | IIT-2026-098 | bangla→english | **no** |
| s006 | SPL-3 defence kobe hobe | IIT-2026-112 | banglish | yes |
| s007 | CSE 4116 final exam date | IIT-2026-130 | course_code | yes |
| s008 | deadlines on 6 December 2026 | IIT-2026-145, IIT-2026-112 | date | yes |
| s009 | 7th semester invigilation duty roster | (nothing; the roster is faculty-only) | permission | yes, no faculty notice shown |
| s010 | gym membership fee | (nothing) | no_answer | search still returns results (no-answer 0.00) |

The one(s) my final config still gets wrong, and why:

[WRITE: s002 and s005 are both cross-language misses. For each, say what came back instead (s002 returned class-cancelled notices 172, 029, 052; s005 returned Bangla hall notices 060, 129, 044) and your explanation of why.]

## My own test

[WRITE: I added two tests to tests/test_examples.py. (1) test_cse4101_midterm_still_finds_notice_088 protects my D4 choice. (2) test_club_notice_is_not_top_hit_for_midterm_question protects against notice 155 coming first for a midterm question. Say honestly whether they failed before any change. They passed on the first run, so they are regression guards.]

I also updated BASELINE in tests/test_retrieval_gate.py from 0.756 to 0.887 (Recall@10 of my final config on the 60 visible questions).

## Final result

(Final config: tokenizer stem, chunker heading, add_title true, retriever hybrid, drop_superseded false, on 60 questions including s001 to s010.)

```
questions 60   Recall@10 0.89   MRR 0.75   no-answer 0.00   stale 0.08   6.3 ms/query

slice              n   recall      MRR
bangla             8     1.00     1.00
bangla→english     7     0.43     0.23
banglish           6     0.83     0.75
course_code        6     1.00     0.92
date               6     1.00     0.45
english           10     0.90     0.90
permission         3     1.00     1.00
stale              3     1.00     0.73
table              4     1.00     0.83
```

## Agent log

I did not use a coding agent. I used Claude in chat to understand the steps and read the output; I ran every command myself.

| What I asked for | Test or number I checked first | What I checked after |
|------------------|--------------------------------|----------------------|
| [WRITE one row per step, e.g. D1 commands] | [WRITE] | [WRITE] |
