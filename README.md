# econ3916-lab23-fedspeak
# Reading the Fed: FOMC Minutes as Data

## Objective
I used text analysis on Federal Reserve meeting minutes to measure which words set each meeting apart and how the tone of the minutes changed over time.

## Methodology
- Loaded the minutes of 243 FOMC meetings, from 2 February 2000 to 29 July 2026, from a saved copy of the HuggingFace dataset `vtasca/fomc-statements-minutes`.
- Cleaned the text: made it lowercase, kept letters only, split it into words, removed stop words and words of one or two letters, and reduced words to their dictionary form.
- Built a TF-IDF matrix of 243 documents by 5,000 terms, keeping single words and two-word pairs used in at least 5 meetings and in no more than 85% of them.
- Scored each meeting's net sentiment, (positive − negative) / total words, and uncertainty, uncertainty words / total words, with short word lists in the style of Loughran-McDonald.
- Plotted both scores over time with a 12-month rolling average, marking four events: the Lehman Brothers failure (2008), the taper remarks (2013), the emergency COVID meeting (2020), and the first rate rise of 2022.
- Wrote a function, `tfidf_score()`, that computes the TF-IDF score of any word in any document from the formula: TF (the word's share of the document's tokens) times IDF (the natural log of the number of documents divided by the number that use the word).

## Key Findings
- The top terms by average TF-IDF were `messrs`, `july`, `loan`, `january`, `october`, `september`, `august`, `march`, `june` and `april`. Eight of the ten are month names, so the strongest signal in the matrix partly shows when a meeting happened rather than what was said.
- Mean net sentiment was 0.007020, and the most negative meeting was 16 December 2008, when the Fed cut its rate to near zero.
- Net sentiment fell below zero after the Lehman failure and stayed there through 2009, but the other events did not match what I expected: uncertainty did not rise in 2013 and fell in 2020, and net sentiment stayed positive during the 2022 tightening. A word list counts words, not policy.
- My `tfidf_score()` function gave 0.01852 for "coronavirus" in the 15 March 2020 minutes and 0 for "inflation" in every meeting I checked, since every set of minutes uses it. TF-IDF picks out the topic that makes one meeting different, which a fixed word list cannot do.
