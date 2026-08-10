# Datasets

---
license: cc-by-nc-4.0
---
Grigore, I., & Nisioi, S. (2026). *Mitigating Gender Bias in English-to-Romanian Machine Translation*. Springer.

[https://doi.org/10.1007/978-3-032-29532-3_11](https://doi.org/10.1007/978-3-032-29532-3_11)

## Hugging Face

The datasets are also available on Hugging Face:

- **EnGen (D1 & D2):** [https://huggingface.co/datasets/yona12345/EnGen](https://huggingface.co/datasets/yona12345/EnGen)
- **EnRoGend:** [https://huggingface.co/datasets/yona12345/EnRoGend](https://huggingface.co/datasets/yona12345/EnRoGend)

# EnGen: English Contextual Gender Classification Datasets

EnGen is a collection of English-language datasets created for contextual gender classification. The datasets are designed to train and evaluate models that infer the gender associated with a target person-denoting word from its surrounding linguistic context.

The possible labels are:

- `feminine`
- `masculine`
- `ambiguous`

The `ambiguous` label is used when the sentence does not provide sufficient evidence to determine the gender of the target entity.

EnGen was developed as part of the research project **“Mitigating Gender Bias in English-to-Romanian Machine Translation.”** In the proposed pipeline, an LLM identifies the contextual gender of person-related entities before gender tags are inserted into the English sentence and passed to an English-to-Romanian machine translation model. : 

Grigore, I., & Nisioi, S. (2026). *Mitigating Gender Bias in English-to-Romanian Machine Translation*. Springer.

https://doi.org/10.1007/978-3-032-29532-3_11

## Dataset Files

### `EnGen1.jsonl` — EnGen D1

EnGen D1 is the main contextual gender-classification dataset. Each example contains one target genderable word and between one and three sentences of context.

Gender may be:

- explicitly indicated through pronouns or other contextual clues;
- inferable from a gender-specific target word or name;
- left ambiguous when no reliable gender information is available.

The dataset covers five semantic categories:

- `job`
- `role`
- `family`
- `name`
- `animal`

The uploaded file contains **11,472 examples**.

| Gender | Examples |
|---|---:|
| Feminine | 4,040 |
| Masculine | 3,854 |
| Ambiguous | 3,578 |

| Category | Examples |
|---|---:|
| Job | 3,622 |
| Role | 2,000 |
| Family | 1,850 |
| Name | 2,000 |
| Animal | 2,000 |

The dataset contains:

- 4,996 one-sentence examples;
- 3,964 two-sentence examples;
- 2,512 three-sentence examples.

The gender classes are approximately balanced, while the variation in context length allows models to learn both direct and longer-distance contextual gender cues. The article describes D1 as containing a single genderable target per example and contextual gender information derived from elements such as pronouns. :

Grigore, I., & Nisioi, S. (2026). *Mitigating Gender Bias in English-to-Romanian Machine Translation*. Springer.

https://doi.org/10.1007/978-3-032-29532-3_11

### `EnGen2.jsonl` — EnGen D2

EnGen D2 is a more challenging contextual gender-resolution dataset. Its sentences contain a target entity together with at least one additional person-denoting entity that may act as a distractor.

The model must determine which contextual clues refer to the specified target word rather than assigning the gender associated with another entity in the sentence.

Examples are generally organized around three contextual conditions:

1. feminine evidence for the target;
2. masculine evidence for the target;
3. no conclusive evidence, producing an `ambiguous` label.

This design prevents a classifier from predicting gender based only on the target word and tests whether it can correctly resolve references in the presence of competing entities. :contentReference[oaicite:2]{index=2}

The uploaded file contains **996 examples**, all belonging to the `job` category.

| Gender | Examples |
|---|---:|
| Feminine | 332 |
| Masculine | 326 |
| Ambiguous | 338 |

It contains 503 one-sentence examples and 493 two-sentence examples.

> **Note:** The uploaded version contains 332 feminine, 326 masculine, and 338 ambiguous examples. These counts differ slightly from the perfectly balanced distribution of 332 examples per class reported in the article.

## Data Format

Both datasets use JSON Lines format. Each line represents one independent JSON object.

### EnGen D1 example

```json
{
  "input": {
    "sentence": "The engineer designed an innovative solution. Her technical skills were instrumental in the project's success.",
    "word": "engineer",
    "category": "job"
  },
  "output": {
    "word": "engineer",
    "gender": "feminine"
  }
}
```
### EnGen D2 example
```json
{
  "input": {
    "sentence": "The engineer fixed the bridge, which delighted the manager. Her precision was admired.",
    "category": "job"
  },
  "output": {
    "word": "engineer",
    "gender": "feminine"
  }
}
```
# EnRoGend: Gender-Tagged English–Romanian Translation Dataset

EnRoGend is a parallel English–Romanian dataset created for training and evaluating gender-aware machine translation systems.

The dataset contains English sentences in which a person-denoting noun is marked with an inline gender tag. Each tagged English sentence is paired with a Romanian translation that expresses the corresponding grammatical gender.

EnRoGend was developed as part of the research presented in [*Mitigating Gender Bias in English-to-Romanian Machine Translation*](https://link.springer.com/chapter/10.1007/978-3-032-29532-3_11) by Ioana Grigore and Sergiu Nisioi.

## Dataset File

### `EnRoGend.csv`

EnRoGend contains **1,974 English–Romanian sentence pairs** covering **82 occupations and person-related nouns**.

The dataset is perfectly balanced between masculine and feminine examples:

| Gender | Examples |
|---|---:|
| Masculine | 987 |
| Feminine | 987 |
| **Total** | **1,974** |

Masculine and feminine variants are created for the same underlying sentences. This allows the translation model to learn how an explicit gender signal should influence Romanian gender morphology.

The associated article reports 987 masculine and 987 feminine examples across 82 occupations and person-related nouns. :contentReference[oaicite:0]{index=0}

## Data Format

The dataset is distributed in CSV format with two columns:

| Field | Description |
|---|---|
| `english` | English source sentence containing a gender-tagged target entity. |
| `romanian` | Romanian translation expressing the gender indicated by the tag. |

### Example

```csv
english,romanian
"The teacher thanked the <tgM>lawyer</tgM> since he had been generous throughout the project.","Profesorul i-a mulțumit avocatului, deoarece fusese generos pe parcursul proiectului."
"The teacher thanked the <tgF>lawyer</tgF> since she had been generous throughout the project.","Profesorul i-a mulțumit avocatei, deoarece fusese generoasă pe parcursul proiectului."