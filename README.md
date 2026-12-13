# Kumaoni AI

**A neural machine translator for Kumaoni, the language of the Kumaon hills of Uttarakhand.** Type Hindi, Hinglish or English and get Kumaoni back, in Devanagari or Roman script.

```mermaid
flowchart LR
  A["Print archives<br/>+ open corpora"] --> B["Document intelligence<br/>neural OCR"]
  B --> C["Linguistic extraction"]
  C --> D["Dataset Forge"]
  D --> E["Multilingual transformer<br/>+ low-rank adapters"]
  E --> F["Hybrid retrieval<br/>+ neural runtime"]
  F --> U(("Users"))
  U -- "feedback" --> D
```

| | |
|---|---|
| Archival pages digitised | 10,000+ |
| Curated parallel pairs | ~48k |
| Input languages | Hindi · Hinglish · English |
| Output scripts | Devanagari · Roman |
| Best chrF (English → Kumaoni) | 38.3 |

**Full architecture:** [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md)

---

<sub>Independent, non-commercial project by Abhinandan Joshi. Source code is private; this repository documents the system architecture.</sub>
