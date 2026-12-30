# ELEVATE-AIML-Task-3
Movie review sentiment analysis (IMDB): Task 2 baseline vs BiLSTM vs DistilBERT.
All models use the same 2,000 test reviews.

## Comparison
| Model | Accuracy | Precision | Recall | F1 | Train time (s) | Size (MB) | Predict (ms/review) |
|---|---|---|---|---|---|---|---|
| Task 2 baseline | 0.8725 | 0.8634 | 0.885 | 0.8741 | 17.25 | 0.93 | 1.07 |
| LSTM | 0.7715 | 0.7588 | 0.796 | 0.7770 | 21.47 | 10.99 | 3.55 |
| DistilBERT | 0.9065 | 0.9230 | 0.887 | 0.9046 | 501.67 | 268.55 | 223.35 |

## LSTM training curves
![curves](lstm_curves.png)

## Strengths and weaknesses
- **Task 2 baseline:** tiny and very fast, but less accurate than DistilBERT.
- **LSTM:** small and reads word order, but the least accurate here (only 9,000 training reviews, no pre-training).
- **DistilBERT:** most accurate, but large, slow on CPU and reads only the first 256 tokens.

## Which model I would use
I would choose DistilBERT where accuracy matters most: it scored 90.65% (F1 0.905), about 3.4 points above the baseline. The cost is that it is much bigger (269 MB vs 0.9 MB) and slower on CPU (223 ms vs 1 ms per review). For a low-budget or high-traffic app, I would use the TF-IDF baseline, which still scores 87.25%.

## Error analysis (DistilBERT)
| # | Reason |
|---|---|
| 1 | Positive, but much of it is plot and trivia, with phrases like "bad guy" and "aren't correct". |
| 2 | Long, factual review. The criticism is indirect and mixed with words like "interesting" and "fascinating". |
| 3 | Mostly neutral plot summary, with some praise ("decent visual effects", "best") despite the negative label. |
| 4 | Opens with negatives ("hard to find a bad", "lack of interest") before "Was I wrong!". Long, so the end is cut off. |
| 5 | Mixed opinion: praises atmosphere and acting but complains about a "major flaw". |
| 6 | Unusual food talk and an ending caveat ("not the perfect movie for vegetarians") may have confused it. |
| 7 | Praise written with negative words: "cheapie", "dumb", "cruddy", "ineptly". |
| 8 | Very long with lots of plot. The clear negative verdict is at the end, beyond the 256-token limit. |
| 9 | Lukewarm, mixed verdict ("it's okay"), and the conclusion is cut off by the length limit. |
| 10 | Positive, but uses slang ("howl" means laugh) and negative words like "axed" and "flop". |

## Saved models
Google Drive: https://drive.google.com/drive/folders/1snOq8_UlPIv0SHEzPNDOgzRXS6PW8R6i?usp=sharing

## How to run
Open the notebook in Google Colab, select a T4 GPU and run all cells. Libraries are listed in `requirements.txt`.
