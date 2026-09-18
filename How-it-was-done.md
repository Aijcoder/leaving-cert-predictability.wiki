# How it was done

Six steps, in plain terms. The [repository](https://github.com/Aijcoder/leaving-cert-predictability) has the code
for each one.

## 1. Split the papers

74 papers were cut into **3,549 leaf parts** — the smallest piece with its own marks, like `2015 Q12(b)(ii)`. Each
part's marks come from the official marking scheme, not from guessing. All 74 papers add back up to their printed
totals, which is the check that the splitting worked.

## 2. Record what you are allowed to skip

A Leaving Cert paper is not a list of compulsory questions. "Answer any five of the eight" changes everything about
what a partly-revised student can do, so each paper's instructions were turned into a structure the program can
score: which questions are compulsory, which are a choice of k from n, which sections have minimums.

## 3. Build the topic lists

38 topics for Physics, 25 for Maths, 23 for Applied Maths, taken from the syllabus headings themselves rather than
invented. They were **frozen** — fixed and fingerprinted — before any labelling, so nobody could quietly reshape
the categories once results started appearing.

## 4. Label every part

Each part was read together with its marking-scheme steps, and each scoring step assigned to a topic. Weights come
from the marks the scheme awards — if a 9-mark part gives 6 marks to a step on momentum and 3 to one on energy, the
part is 70/30, computed in code.

3,546 of the 3,549 parts got a valid label. The other three failed twice and carry no topic.

## 5. Score it honestly

For each exam year, the methods see **only earlier years**. This is enforced in the program, not by good intentions:
a method that reaches for its own year or a later one raises an error and the run stops.

## 6. Test the tester before trusting it

This is the part that matters most, and it is the step most analyses skip.

Before touching a single real paper, the whole machine was run **4,000 times on fake papers** where the truth was
known in advance. When the fake papers had no pattern at all, the method had to report a false discovery no more
than 8% of the time. When a real pattern was planted, it had to find it at least 80% of the time. Only after all
eight of those checks passed was the program allowed to see the real papers.

Those controls earned their keep: they caught two genuine defects — a confidence interval that was too narrow when
a subject has few years, and fake papers whose topic structure did not match real ones — **before** any real result
existed. Both were fixed and the controls re-run.

The analysis plan was also written down and fingerprinted before any real result, so it can be checked that the
questions were not chosen after seeing the answers.

## How reliable are the topic labels?

The labels were produced by a language model (`deepseek-v4-1-flash-260910`) reading each part together with its marking scheme; the weights are computed in code from the marks the scheme awards, not chosen by the model. To check stability, a
stratified 10% sample was relabelled from scratch and the two passes compared:

| Subject | Same main topic | Weight overlap | Sample |
|---|---|---|---|
| Physics | 0.98 | 0.98 | 181 parts |
| Maths | 0.91 | 0.91 | 133 parts |
| Maths (transitional) | 0.97 | 0.96 | 30 parts |
| Applied Maths | 1.00 | 0.99 | 30 parts |

![Label agreement](label_agreement.png)

The labels have **not** been checked against a teacher's judgement on a blind sample. Physics parts are usually
unambiguous; a Maths part that mixes algebra and geometry is a genuine judgement call, which is why Maths scores
lower here.
