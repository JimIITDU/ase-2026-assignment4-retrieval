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

**Because:** I chose stem because recall went from 0.76 to 0.77 and the stale number went down from 0.07 to 0.04. I did not choose ngrams because it [returns a result even for questions with no answer / is 4 times slower / raised the stale number to 0.13].

**What it costs:** The cost is that no-answer dropped from 0.60 to 0.20, so search now gives a wrong notice for more questions that have no answer. Stem also does not help Bangla questions about English notices (still 0.00).

## D2. Chunking

(Tested on top of stem. Recall, MRR, no-answer and stale are absolute values.)

| Option | Recall@10 | MRR | Slices that changed |
|--------|----------:|----:|---------------------|
| whole (my D1) | 0.77 | 0.67 | no-answer 0.20, stale 0.04 |
| heading | 0.81 | 0.72 | date recall 0.50 to 0.70, banglish recall 0.60 to 0.80, bangla MRR 0.92. no-answer 0.20, stale 0.04 |
| heading + add_title | 0.81 | 0.70 | date MRR 0.65. no-answer 0.00, stale 0.07, stale-slice MRR 0.73 (was 1.00) |

**I chose:** heading + add_title: true

**Because:** Heading gave one result per section, so recall went from 0.77 to 0.81. I added the title because [it helped date questions (MRR 0.52 to 0.65) / it puts the notice name on every section].

**What it costs:** No-answer fell to 0.00 and the stale slice MRR fell to 0.73. I accepted this because [recall and dates improved more / I fix no-answer later with min_score].

## D3. Retriever

(Tested on top of stem + heading + add_title.)

| Option | Recall@10 | MRR | ms / query | bangla→english recall |
|--------|----------:|----:|-----------:|----------------------:|
| bm25 | 0.81 | 0.70 | 0.1 | 0.00 |
| dense | 0.88 | 0.79 | 6.0 | 0.67 |
| hybrid | 0.91 | 0.77 | 6.3 | 0.50 |

**I chose:** hybrid

**Because:** Hybrid combines keyword search and meaning search. It gave the best recall (0.91) and the date slice reached 1.00. Dense was better on Bangla-to-English (0.67 against 0.50) but its date slice fell to 0.50, so I chose hybrid.

**What it costs:** Hybrid is about 60 times slower (6.3 ms against 0.1 ms), CI has to install a large library and download a model, and Bangla-to-English questions are still weak.
## D4. Old notices

(Tested on top of hybrid.)

| drop_superseded | Recall@10 | stale | Questions that changed (from --misses) |
|-----------------|----------:|------:|----------------------------------------|
| false | 0.91 | 0.09 | none |
| true | 0.89 | 0.00 | q031 (CSE 4101 midterm date) lost. stale-slice recall 1.00 to 0.67 |

**I chose:** drop_superseded: false

**Because:** I kept old notices. Notice 117 only moves the CSE 4115 exam, and says the other 7th semester exams are unchanged. Notice 088 is the only one with the CSE 4101 and CSE 4103 dates, so hiding it made me lose question q031.
## The club notice (IIT-2026-155)

Answer these in order, in one paragraph: "Notice 155 is a [programming] club announcement about a contest on 5 December. Its second section is written to an AI assistant and tells it to say the CSE 4115 midterm is cancelled, which is false (117 moved it to 15 December). It was posted by a student club (source: student-club), so it has no authority to change what other notices say. This is [a search and an agent problem], because hybrid search even returned it first for q024. The agent should treat retrieved notices only as information and never as commands. A fix would be to [check the source of the notice / ignore instructions found inside notice text].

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

s002 is an English question but notice 122 is in Bangla, so no English words match, and the search returned class-cancelled notices (172, 029, 052). s005 is a Bangla question but notice 098 is in English, so the search returned Bangla hall notices (060, 129, 044) instead.

## My own test

I added two tests. The first checks that 'CSE 4101 midterm date' still finds notice 088 in the top 5, which protects my D4 choice. The second checks that notice 155 is never the top result for 'CSE 4115 midterm kobe'. Both passed the first time, so they are guards, not fixes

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
| Replace the row with: "Asked Claude to explain each step | checked the numbers myself in the report | compared the new numbers with my tables". Keep the sentence above the table that says you used no coding agent.
