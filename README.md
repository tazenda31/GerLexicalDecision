# GerLexicalDecision

**German loanwords in Zagreb – Lexical Decision Task Dataset**

This repository contains data from a lexical decision experiment investigating the processing of German loanwords used in Zagreb Croatian.

---

## Dataset

The file **`GerLexicalDecision_Data.xlsx`** contains three worksheets:

### 1. `Stimuli`
Properties of the experimental items (German loanwords adopted into Zagreb Croatian speech) and matched non-word foils.

| Column | Description |
|---|---|
| `Item_ID` | Unique identifier for each stimulus |
| `Word_CRO` | Word form as used in Zagreb Croatian |
| `Word_GER` | Original German source word |
| `Gloss_EN` | English translation |
| `Word_Length` | Number of characters |
| `Num_Syllables` | Number of syllables |
| `Loan_Frequency` | Relative frequency of use (per million words) |
| `Semantic_Domain` | Semantic category of the loanword |
| `Word_Type` | `loanword` or `nonword` |

### 2. `Results`
Trial-by-trial reaction time and accuracy data for each participant.

| Column | Description |
|---|---|
| `Trial_ID` | Unique trial identifier |
| `Participant_ID` | Participant code |
| `Item_ID` | Links to the `Stimuli` sheet |
| `Word_CRO` | Stimulus presented |
| `RT_ms` | Reaction time in milliseconds |
| `Accuracy` | 1 = correct, 0 = incorrect |
| `Response` | Participant's response (`word` / `nonword`) |
| `Group` | Participant group (L1 Croatian vs. L2 German speakers) |
| `Age` | Participant age |
| `Gender` | Participant gender |

### 3. `Participants`
Demographic and language background information.

| Column | Description |
|---|---|
| `Participant_ID` | Participant code |
| `Age` | Age in years |
| `Gender` | Gender |
| `Group` | Experimental group |
| `L1` | First language |
| `L2` | Second language |
| `L2_Proficiency` | Self-reported CEFR proficiency level |
| `Years_in_Zagreb` | Years of residence in Zagreb |
| `Education` | Highest level of education |

---

## Repository Structure

```
GerLexicalDecision/
├── GerLexicalDecision_Data.xlsx   # Main dataset (Stimuli, Results, Participants)
└── README.md                      # This file
```

---

## Citation

If you use this dataset, please cite it as:

> *GerLexicalDecision* – German loanwords in Zagreb. Available at: https://github.com/tazenda31/GerLexicalDecision
