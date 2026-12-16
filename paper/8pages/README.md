# 8-page version

`uzblimp-8pages.pdf` is the paper with its main text trimmed to the 8-page limit of ACL Rolling Review; the
Limitations start on page 9. It is `paper/main.tex` of the main branch as of commit `e407de2` (4 December 2026),
with nine cuts in the main text and nothing else changed:

1. Section 2 (Related Work): the sentence on TatBLiMP is shortened.
2. Section 3: the sentence on converting Russian loanwords between the alphabets is removed.
3. Section 4.1: the pointer to Appendix A is shortened.
4. Section 4.2: the sentence on archaic, colloquial and regional forms is removed.
5. Section 5: the sentence on 32-bit precision is shortened.
6. Section 5: the clause on reproducing the scores of minicons is removed.
7. Section 6.1: the paragraph on data size is shortened.
8. Section 7: the sentence on what the script results mean for Uzbek NLP is removed.
9. Section 8: the summary of the findings is shortened to one sentence.

The tables, figures and bibliography are a frozen copy of those in `paper/` at that commit, so this folder compiles
on its own and does not change when `scripts/paper_tables.py` regenerates `paper/tables/`.

```bash
cd paper/8pages && pdflatex main && bibtex main && pdflatex main && pdflatex main
```
