# ShabdDarpan — Phase 1 empirical report

## Dataset and objective
Hindi Wikipedia, 20231101.hi, pinned revision c295f8620cf6f3f220912b7d6de0f98f4dc4696d. 158,516 unique articles, 4,577 exact duplicates excluded. Original article attribution in provenance.jsonl. Investigate preprocessing and lexical coverage.

## Method
UTF-8 LF export; NFC normalization; HTML-like tag, URL and citation marker removal; paragraph-aware sentence splitting; abbreviation and decimal protection; Devanagari word-form extraction without stemming or stopword removal. Raw whitespace baseline is deliberately noisy. Frequency sorting uses descending count and lexical tie-break. Coverage is minimum ranked vocabulary reaching each threshold. Word length uses both Unicode code points and extended grapheme clusters.

## Observations
- Raw tokens: 45,477,383; raw types: 1,832,362; TTR: 0.040292.
- Clean Hindi tokens: 43,143,833; types: 816,258; TTR: 0.018919.
- Raw 95% coverage requires 210,234 types; clean 95% requires 41,933.
- Clean hapax types: 474,445 (58.12% of types).
- Sentences: 2,677,917; mean Hindi words per sentence: 16.11.
- Mean code points: 4.33; mean grapheme clusters: 2.38.

## Coverage comparison
| Coverage | Raw types | Clean types |
|---|---:|---:|
| 10% | 4 | 3 |
| 25% | 21 | 14 |
| 50% | 353 | 223 |
| 75% | 3926 | 2170 |
| 90% | 40550 | 13332 |
| 95% | 210234 | 41933 |
| 99% | 1377589 | 384820 |
| 100% | 1832362 | 816258 |

## Figures
![Coverage](coverage.png)
![Rank-frequency](zipf.png)
![Vocabulary growth](vocabulary_growth.png)
![Sentence length](sentence_length.png)
![Word code points](word_codepoint_length.png)
![Word graphemes](word_grapheme_length.png)

## Inference and limitations
The coverage table quantifies the vocabulary cost of retaining rare forms. Differences between raw and clean counts reflect tokenization as well as filtering; they do not independently measure linguistic quality. TTR is sample-size dependent. A rank-frequency plot can suggest a heavy tail but is not a statistical proof of Zipf's law. Devanagari filtering is not a Hindi language identifier, and mixed-script words, numbers and named entities may be lost from the lexical corpus. The contextual sentences file retains such context for later NER. Wikipedia is encyclopedic, not representative of spoken Hindi. Exact deduplication does not remove near duplicates. Grapheme clusters are not necessarily linguistic aksharas. Heading removal and spelling correction are not guaranteed; manual review is required. Sentence boundaries are heuristic and should be checked against a manually annotated sample. Team members should inspect the top types, rare forms and sentence boundaries and record their independent observations before submission.

## Reuse in Phase 2
Split by document, not sentence, before fitting vocabularies or models. Preserve article provenance and use contextual text for NER. No model is trained in Phase 1.

## Source
https://huggingface.co/datasets/wikimedia/wikipedia — CC BY-SA 3.0 / GFDL, subject to source terms.
