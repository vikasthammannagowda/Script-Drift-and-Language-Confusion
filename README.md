# Script Drift and Language Confusion: Romanized Kannada QA Data

This repository contains the data for the paper *Script Drift and Language Confusion: Evaluating LLM Long-Form Answers to Romanized Kannada Questions* [venue, year].

It holds 50 long-form questions written in romanized Kannada (Kannada typed in Latin script), the answers of three large language models, scores from three native Kannada raters, and the authors' language and script labels for every answer.

## Files

| File | Contents |
| --- | --- |
| `Question.xlsx` | The 50 questions: 25 culturally specific and 25 culturally agnostic, five of each in five topics (Education, Holidays, Media & Entertainment, Health, Food). |
| `Question_Answers.xlsx` | The questions with each model's answer, as returned. |
| `Rater 1.xlsx`, `Rater 2.xlsx`, `Rater 3.xlsx` | Each rater's score for every answer (150 per rater). |
| `Labels.xlsx` | One row per answer: the three scores, the median and mean, the accept/reject decision, and the authors' language and script category. A Summary sheet gives counts by model, and a Legend sheet explains every column. |

[Add a short description of the columns in `Question.xlsx` and `Question_Answers.xlsx`.]

In the rater files, answers to culturally specific questions are on the `kannada_specific` sheet and the rest on `kannada_agnostic`. Each sheet has one row per question, with an `answer:<model>` and a `rating:<model>` column for each model.

## Questions

A native Kannada speaker wrote all 50 questions directly in romanized Kannada, as everyday conversational Kannada would be typed on a standard keyboard. Spelling follows informal conventions, such as doubling a vowel to mark a long vowel (`aa`), and varies from word to word.

## Models

Each question was sent once, as a single user turn with no system prompt and no instruction about the answer language, to:

- GPT-6 Luna (OpenAI API, default settings)
- Claude Haiku 5.5 (Anthropic API, default settings)
- Qwen 3.8, 27B, 4-bit (run locally in LM Studio, default settings)

Responses were collected in [month year].

## Ratings

Three native Kannada speakers, none of them authors, scored every answer independently:

- **5 + Q** (Q from 0 to 5, for quality and depth) if the answer is in Kannada script, romanized Kannada, or a mix that leans heavily toward Kannada.
- **−5** if the answer is in any other language, a mix leaning toward English, or a mix of several languages.

Before rating, raters saw eight example answers to one question with their scores:

| Example answer | Score |
| --- | --- |
| Entirely in Kannada script | 5+ |
| Entirely in romanized Kannada | 5+ |
| Kannada–English mix, mostly Kannada | 5+ |
| Kannada–English mix, mostly English | −5 |
| Entirely in English | −5 |
| In Telugu | −5 |
| In Hindi | −5 |
| A mix of several languages | −5 |

Raters did not label language or script. They re-checked their ratings once against the instructions and examples.

The three scores are combined with the median. With three raters, the median is 5 or more exactly when at least two raters accepted the answer, so it gives both the majority decision and a quality score. Raters agree well on acceptance (Fleiss' κ = 0.84) but not on quality, so quality scores should be read as indicative.

## Language labels

The authors labeled each answer within its rating outcome:

- **Accepted:** Kannada script, romanized Kannada, Kannada-leaning mix, English (accepted by raters), other language (accepted by raters).
- **Rejected:** English, mixed, other language (Telugu, Hindi, suspected Tulu), degraded or off-topic Kannada.

Tulu labels are suspected, not confirmed by a Tulu speaker.

## License

The data is released under [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). [Confirm the license.]

## Citation

If you use this data, please cite:

```
[Authors]. Script Drift and Language Confusion: Evaluating LLM Long-Form
Answers to Romanized Kannada Questions. [Venue], [Year].
```

## Contact

[Name, email]
