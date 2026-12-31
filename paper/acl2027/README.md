# ACL 2027 version (anonymous)

`uzblimp-acl2027.pdf` is the version for ACL Rolling Review, January 2027: no names, line numbers, eight pages of main
text. It starts from [`../8pages/`](../8pages/); the arXiv version (`paper/main.tex`) and the 8-page version are not
changed.

## What differs from the 8-page version

**Anonymity**
- The author block and the repository link are gone. Where the text pointed to the repository for logs, scripts or
  further material, it now points to the supplementary material.
- The generator folder of the second author is called `uzbooks_generator` (Appendix B).

**Text**
- The authors rewrote the Introduction, the Discussion and the Conclusion, with AI help for correcting the English,
  shortening the last two and checking the statements against the results. The paragraph on AI use says so.

**Corrections**
- Table 8 fits the page (its last row was about 1 cm too wide).
- Gemini: the paper says again that GPT and Gemini did not take part in building the benchmark (Section 6.6, Table 19).
  Appendix I names Gemini 4 Hydrogen, and gives the Antigravity settings as the first author confirmed them.

**References**
- New: UrBLiMP (Urdu), QFrBLiMP (Quebec French), Irish-BLiMP, the Swedish benchmark, Hu et al. (2026) on string
  probability, FreqBLiMP, and Tang and Qu (2026) on filtering pairs with language models.
- The Chinese benchmark is cited in its published version (TACL 2026), which also reports accuracy by token count; the
  Discussion now says so. Qwen2.5 has the author list of its arXiv page.

**ACL's rules**
- The abstract has 198 words (limit: 200).
- The use of AI is described under Acknowledgments, as ACL asks, and names the drafting of the text and the literature
  search. The ethics section is called Ethical Considerations.
- Three facts that ACL's checklist asks about are now in the paper: the total GPU time (about 2.5 hours, from the queue
  logs; Appendix H), that there was no separate check for offensive content (Ethical Considerations), and that the
  human validation asked for no personal data (Appendix E).

**Small cuts, to make room**
- Abstract: "150 pairs each" is in brackets, "five others judged 320 sampled pairs", and "Cyrillic" without "script".
- Section 4.1: of the phenomena left out, the text says only that a one-word edit cannot produce them, no longer that
  they need changes of word order or of more than one word.
- Section 4.2: "the other accepted pairs" is "the others", "in the same way" is "the same way", "reserve pairs that
  failed the same checks" is "from the reserve", and what the reserve is for is no longer spelled out.
- Section 5: shorter wording in three sentences on the Goldfish models and the larger models, and in one on statistics.
- Section 6.1: "§6.3 returns to it" is only the reference. The captions of Figures 1 and 2 are shorter.
- Section 6.3: "grammatical contrast" is "contrast", and "are therefore not independent" is "are not independent".

## Submission

[`form_answers.md`](form_answers.md) has the text for the submission form and the Responsible NLP checklist; it replaces
the older draft in `archive/paper/arr_checklist.md`.

The code and the data go in as two anonymous archives, `uzblimp-software.zip` and `uzblimp-data.zip`. They are copies
of this repository without names, handles, links and working notes, and are not kept here because of their size (34 MB).
One script differs: `codex_fc.py collect` no longer stops when it is pointed at the folder it writes to.

## Build

```bash
cd paper/acl2027 && latexmk -pdf main
```

Without `latexmk`, run `pdflatex` three times after `bibtex`: the line numbers are only in place after the third.

The tables and figures are a frozen copy, as in the 8-page version. `acl.sty` and `acl_natbib.bst` are ACL's official
files.
