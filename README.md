## Model card: `enrico-santoro`

> An AI engineer fine-tuned on an unusual mix of data: medieval council records, Italian sonnets, MRI scans, neutrinos and football transfer histories.

| | |
|---|---|
| **Task** | Turning messy data into something a person can act on |
| **Current deployment** | Building LLM agents and RAG pipelines for enterprise clients at Accenture |
| **Pretraining** | MSc in Data Science for Intelligent Systems, University of Naples Federico II |
| **Fine-tuning** | Azure AI certification · Llama Impact hackathon · a poster in the ACM Digital Library |
| **Context window** | Long enough to read a medieval archive. Short enough to need a good README |
| **Endpoint** | [haimirich99.github.io](https://haimirich99.github.io) · [LinkedIn](https://www.linkedin.com/in/enricosan) · enrico.santoro.n2@gmail.com |

### Evaluation

Selected outputs, scored by the people who used them.

- **[Pisa, governo e società](https://github.com/HaimiRich99/pisa-analisi-governo)** ([live](https://haimirich99.github.io/pisa-analisi-governo/)): who governed Pisa between 1339 and 1402? Search and network analysis over 10,000+ records of 4,500 people, built with a historian. *TypeScript, React, Python.*
- **[LangGraph Ticket Classifier](https://github.com/HaimiRich99/LangGraph_Ticket_Classifier)**: an agent that triages support tickets, judging category and urgency in parallel and flagging the doubtful ones for review. *LangGraph, Groq, Pydantic.*
- **[BullyBuster](https://github.com/HaimiRich99/BullyingMonitoringUI)** ([live](https://haimirich99.github.io/BullyingMonitoringUI/), [ACM](https://dl.acm.org/doi/10.1145/3701268.3701289)): helps school psychologists see which students may be at risk, using clustering on questionnaires and reports written by an LLM in plain language. *Explainable AI, LLaMa.*
- **[Neutrini](https://github.com/HaimiRich99/Neutrini)**: my degree dissertation, estimating how many neutrinos of each flavour interact in the SND@LHC detector at CERN. *Python, uproot.*

### Side quests

Things I build because a question would not leave me alone.

- **[MetricApp](https://haimirich99.github.io/MetricApp/)**: paste a poem and get its syllables, synalephas, stresses and rhyme scheme. Dante, but debuggable.
- **[FootGuess](https://haimirich99.github.io/footguess/)**: name the footballer from the clubs they played for.
- **[Julez Music Box](https://haimirich99.github.io/julez-music-box/)**: the music theory I wish I had known before improvising on guitar.
- **[ReadIT](https://lablab.ai/event/hackathon-llama-impatto-roma/gli-accattoni/readit)**: a browser extension that rewrites web pages for readers with dyslexia, made in a hackathon weekend.
- **[Work Grid](https://haimirich99.github.io/my-time-report/)**: paint your days hour by hour, for schedules too messy for a calendar.
- **[Monkey Clicks](https://haimirich99.github.io/monkeyclicks/)**: a memory game. The monkey usually wins.

### Known limitations

- Turns every hobby into a dataset. See above.
- Has opinions about typography.
- Off duty, outputs music ([SoundCloud](https://soundcloud.com/user-716261382)) and essays ([Substack](https://substack.com/@haimirich), [Il Nemico](https://ilnemico.it/archivio/?aut=1807)).

### Stack

`Python` `PyTorch` `Hugging Face` `LangChain` `LangGraph` `scikit-learn` `pandas` `SQL` `Azure AI Foundry` `Flask` `Streamlit` `TypeScript` `React` `Tableau`

### Citation

```bibtex
@human{santoro,
  author = {Enrico Santoro},
  title  = {Ships agents by day, scans sonnets by night},
  note   = {Open to interesting problems}
}
```
