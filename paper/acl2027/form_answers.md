# Answers for the ACL submission (January 2027)

Read them before you paste them: you sign for them. Section numbers are those of `uzblimp-acl2027.pdf`.

## 1. Submission form (due January 4)

| Field | Enter |
|---|---|
| Title | UzBLiMP: A Benchmark of Linguistic Minimal Pairs for Uzbek in Three Alphabets |
| Authors | Both authors, in the order of the arXiv paper, each through their OpenReview profile. The list is locked after January 4. |
| Paper type | Long |
| PDF | `uzblimp-acl2027.pdf` |
| Software | `uzblimp-software.zip` |
| Data | `uzblimp-data.zip` |
| Research area | Resources and Evaluation |
| Contribution types | Data resources; Model analysis & interpretability |
| Languages | Uzbek (Northern Uzbek, `uzn`) |
| Keywords | minimal pairs, linguistic evaluation, Uzbek, Turkic languages, writing systems, tokenization |
| Short summary (TL;DR) | 2,400 Uzbek minimal pairs in three alphabets show that what language models know about grammar is tied to the script they were trained on. |
| Preprint | Yes, there is a non-anonymous preprint: https://arxiv.org/abs/2612.01807 |
| Anonymous preprint by ARR | No (the paper is already on arXiv) |
| Service contributor | The person who agreed to vouch for the paper, through their OpenReview profile |
| Earlier submission | None |
| Venue | ACL 2027 |

Whether the anonymous review data may go into ACL's research dataset is your choice; it has no effect on the reviews.

**Abstract** (198 words):

We introduce UzBLiMP, a benchmark of 2,400 linguistic minimal pairs for Uzbek covering 16 phenomena (150 pairs each): twelve in categories of TurBLiMP and four outside its inventory. Every pair joins an attested corpus sentence to a copy with one controlled edit and was reviewed by a native speaker; five others judged 320 sampled pairs with 99.2% accuracy. Uzbek is written in Latin and Cyrillic, and a 2026 law reforms its Latin alphabet, so every pair comes in current Latin, Cyrillic and reformed Latin. We evaluate 43 language models, from script-matched monolingual models at four training-data sizes to multilingual models with up to 36 billion parameters. Every model whose Uzbek training text is in one script loses 5.0 to 47.8 points on the same sentences in the other script, whereas large multilingual models reach up to 97.3% in Latin and 98.1% in Cyrillic. The reformed spelling costs all larger models, but one near chance, 6.8 to 18.0 points, far more per pair where only the grammatical member contains a new letter. Where grammar fails, choices follow token counts and familiar spellings, at times below chance, so a minimal pair can measure spelling familiarity and length instead of grammar.

## 2. Responsible NLP checklist (due January 6)

It appears in the author console after the paper is submitted ("complete checklist").

| | Question | Answer | Section or justification |
|---|---|---|---|
| A1 | Limitations | Yes | "Limitations", after Section 8. |
| A2 | Risks | Yes | "Ethical Considerations" and "Limitations": the benchmark tests grammatical contrasts in written standard Uzbek and is not a measure of a model's overall quality; the strongest models are near the ceiling; we will remove any sentence on request. |
| B1 | Citing the creators of artifacts | Yes | Sections 2, 4.2, 4.3 and 5. Table 8 gives the Hugging Face identifier of every public model, Appendix J the versions of the software. |
| B2 | Licences and terms | Yes | "Ethical Considerations" and Table 8. Our data are CC BY-SA 4.0 and our code is MIT. The licence terms of the books in our own corpus are not documented; the paper says so, every pair keeps a source identifier, and we will remove any sentence on request. |
| B3 | Intended use | Yes | "Ethical Considerations": models and corpora are used only for research, and the benchmark is intended for research on language models. |
| B4 | Personal information, offensive content | Yes | Section 4.2 and "Ethical Considerations": sentences with personal names after the first word or with personal data were excluded. We did not check separately for offensive content, and the paper says so. |
| B5 | Documentation of the artifacts | Yes | Sections 3 and 4, Appendices A to D, and `data/README.md` in the data archive. |
| B6 | Statistics of the data | Yes | Section 4 and Table 5: 2,400 pairs, 150 per phenomenon. The benchmark is a test set only; there are no training or development splits. |
| C1 | Parameters, compute, infrastructure | Yes | Parameters: Section 5, Tables 8 and 18. Compute: Appendix J (CPU, with the time per run), Appendix H (about 2.5 GPU hours on an A100 80 GB and an RTX PRO 6000 96 GB) and Appendix I (requests to the chat models). No model was trained. |
| C2 | Setup and hyperparameters | Yes | Section 5. No model was trained or tuned, so there was no hyperparameter search. |
| C3 | Descriptive statistics | Yes | Section 5: Wilson intervals, exact McNemar tests with Holm's correction, bootstrap intervals. Scoring by likelihood involves no sampling, so every accuracy comes from one pass over the pairs. The chat models were run once: Claude, GPT and Gemini with each pair in both orders, the other five in one order (Appendix I). |
| C4 | Packages and settings | Yes | Section 5 and Appendix J (versions), Appendix C (our corrections to TurkicNLP), Appendix H (a local change for the GPU runs). |
| D1 | Instructions to participants | Yes | Appendix E describes them. The full consent text and instructions, in Uzbek and English, are in the data archive (`archive/human_study/`). |
| D2 | Recruitment and payment | Yes | Appendix E and "Ethical Considerations": five native speakers recruited through the first author's contacts, all unpaid volunteers. |
| D3 | Consent | Yes | Appendix E and "Ethical Considerations": participants read a consent text in Uzbek first; their answers are stored under codes and released only in aggregate. |
| D4 | Ethics review board | No | No review was sought ("Ethical Considerations"): the authors are independent researchers, and the volunteers only judged sentences. |
| D5 | Characteristics of the annotators | Yes | Appendix E: native speakers of Uzbek, one of them a linguist. The study asked for no personal data, so age, gender and region are not reported. |
| E1 | Use of AI assistants | Yes | "Acknowledgments", paragraph "Use of generative AI". |

The AI paragraph in `main.tex` says that the authors rewrote the introduction and revised the discussion and the
conclusion. If you rewrite more sections in your own words, add them there. It has to match what really happened.
