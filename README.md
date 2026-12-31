# Innovation Analyzer | محلل الابتكار

<div dir="rtl">

محلل الابتكار نظام متعدد الوكلاء: تكتب فكرتك بالعربي، فيبحث عن أقرب المشاريع لها ويعطيك تقريرًا بمصادر تقدر تفتحها.
الواجهة والتقرير بالعربي، وهذا الملف بالإنجليزي.

</div>

Final project for the **Advanced Agentic AI Systems Engineering** bootcamp at SDAIA Academy, [@SDAIAAcademy](https://github.com/SDAIAAcademy).

**Team**

- Fares Sultan Albogami |, [@faresfaresfares911-max](https://github.com/faresfaresfares911-max)
- Turki Mohammed Alharbi | , [@Turki-303](https://github.com/Turki-303)

## Project Overview

**Problem:** People with a new idea cannot easily tell whether it is new, who has already built something similar, or which AI techniques fit it. Manual research is spread across papers, patents, products and open-source projects.

**Users:** Entrepreneurs, students and innovation teams.

**Solution:** The user writes an idea and gets a report with a fixed template of 10 sections. It shows up to 10 similar projects with links, the techniques each source mentions (LLM, RAG, NLP, ReAct...), the techniques that suit the idea, Saudi results, and scores tied to sources. The interface and the report are in Arabic.

**Why agents?** The work has different steps: understand, search with several tools, compare, then criticize. The number of search rounds is not known in advance, because it depends on how strong the evidence is.

**Why more than one agent?** An agent that writes an evaluation should not review itself. A separate critic catches weak claims, and splitting the tasks keeps each prompt short and each output easy to check.

## Project Structure

```
Innovation_Analyzer.ipynb   The whole project, from installation to the UI
README.md                   This file
```

## Architecture Diagram

```mermaid
flowchart LR
    U[User] --> UI[Gradio UI]
    UI --> G[Guardrails: input checks and personal data masking]
    G --> LG[LangGraph: shared state]
    LG --> A1[Understanding Agent]
    LG --> A2[Research Agent]
    LG --> A3[Evaluation Agent]
    LG --> A4[Critic Agent]
    A1 & A2 & A3 & A4 --> M[Groq: gpt-oss-120b, backup gpt-oss-20b]
    A2 --> T[OpenAlex / arXiv / Tavily / GitHub / Saudi sources]
    LG --> C[Code checks on sources and quotes]
    C --> UI
    LG --> L[Event log without the idea text]
```

## Workflow

```mermaid
flowchart TD
    S([Idea]) --> V{Valid input?}
    V -- No --> X([Stop and show the reason])
    V -- Yes --> A[Understanding Agent]
    A --> D1{Is the idea clear?}
    D1 -- No --> Q[Up to 3 questions] --> A
    D1 -- After the answers --> K[User confirms the summary] --> P
    D1 -- Yes --> P[Research Agent suggests search words]
    P --> H[User approves the search words]
    H --> R[Search with 8 tools]
    R --> B[Comparison card for each source]
    B --> D0{List pages that name products?}
    D0 -- Yes, once --> P
    D0 -- No --> E[Evaluation Agent]
    E --> N[Critic Agent]
    N --> D2{Enough evidence?}
    D2 -- No, limited rounds --> P
    D2 -- Yes --> F[Code checks] --> Z([Report])
```

**Decision points:** whether the idea is clear, whether there are product names to look up, and whether the evidence is enough.

**Reasoning pattern:** Reflection through the critic, with a ReAct-style search loop: think, search, then observe what is missing.

## Agents and Their Roles

| Agent | Its only task | It must not |
|---|---|---|
| Understanding | Extract the problem, users, method and difference, and find what is missing | Search, evaluate or guess |
| Research | Choose general search words for each tool | Judge the idea or answer from memory |
| Evaluation | Fill one card per source, then score from the cards only | Add a project or a fact that is not in a source |
| Critic | Find unsupported claims and ask for more research | Write new claims or scores |

### How We Reduce Hallucination

No model is free of mistakes, so the system does not rely on the model's word alone. Code checks the following:

1. Every agent answers in a fixed JSON format. An answer that breaks it is requested again.
2. Projects come only from search results. A source id that the search did not return is ignored.
3. Every project needs an exact quote found in its source, or it is removed from the report.
4. Only techniques written in the source are shown for a project.
5. A score without a source, or one the critic rejected, is not shown.
6. If a step or a tool fails, the top of the report says what is missing. Pages that were found but not compared are listed as such.
7. If fewer than 10 projects are found, the list is not padded.

## Search Sources

| Tool | Source |
|---|---|
| `openalex` | Scientific papers from OpenAlex |
| `arxiv` | Preprints, mostly not peer reviewed |
| `patents` | Google Patents and WIPO through Tavily |
| `market` | Products and websites, without forums, social media and personal blogs |
| `github` | Open-source projects. If the GitHub API refuses, github.com is searched through Tavily |
| `saudi_market` | Products used in Saudi Arabia, from the whole web |
| `saudi_sites` | SAIP, Monsha'at, Code (MCIT), SDAIA, KACST, the KAUST repository, MAGNiTT |
| `saudi_research` | OpenAlex papers with a Saudi institution |

To change the Saudi sites, edit the `SAUDI_SITES` list in cell 3.2.

## Evidence Quality

- List, search and category pages (such as a list of startups) are not accepted as evidence.
- A sentence with a number or an English name that its source does not mention is removed.
- Only trusted sources enter the report: the project's own website, app stores and data platforms, known news sites, government and university sites, published papers, arXiv, patents and open-source repositories. Unknown websites, blogs and self-uploaded papers are left out, and the report says how many.
- Weakly related web results are dropped. Projects that only share the field appear in a separate list and do not affect the scores.
- The model only answers yes or no: same service, same problem, same method, same users? Code decides the similarity level, and only a real product can be rated high. Papers, patents and code libraries cannot.
- General articles and studies are not counted as projects, and a weakness appears only if the source states it.
- Every suggested technique is tied to a job, so code rejects advice such as using RAG to improve routes.
- Every source has a label: official, published paper, preprint, patent, open source, media, data platform or website.

These checks reduce inaccurate information but do not remove all of it. Open the source before relying on it.

## Security & Privacy

- Input checks, and prompt injection detection in Arabic and English, for both the user's text and web pages.
- Phone numbers, emails, national IDs, IBANs and keys are masked before the text is sent to the model.
- The user approves the search words before they are sent. Names and codes taken from the idea are removed.
- The log keeps the time, tool and error type, without the idea text. It appears in step 15 of the notebook, not in the UI.
- Each analysis is kept in memory only and deleted when it ends.
- The UI is protected by a password.

**Limits:** The idea text reaches Groq, because the model runs there. Zero Data Retention can be turned on in the Groq account settings. The filters reduce attacks and leaks but do not stop all of them.

## Technologies & AI Tools Used

Python, LangGraph, LangChain Groq, `openai/gpt-oss-120b`, Tavily, OpenAlex, arXiv, GitHub API, Gradio, Pydantic, Pandas. Claude was used to help write the code.

## Installation and Setup

1. Open `Innovation_Analyzer.ipynb` in Google Colab.
2. Click the key icon 🔑, add these secrets, and turn on **Notebook access** for each one:
   - `GROQ_API_KEY` from [console.groq.com](https://console.groq.com)
   - `TAVILY_API_KEY` from [app.tavily.com](https://app.tavily.com)
   - `OPENALEX_API_KEY` from [openalex.org](https://openalex.org) (recommended)

Never write the keys in the notebook or upload them to GitHub.

## How to Run

1. Choose **Runtime → Run all**.
2. Check that cell 12.9 prints `48/48 tests passed`.
3. Open the `gradio.live` link from cell 14.10. Sign in with the username `team` and the printed password.

One analysis uses about 12 model requests, and about 20 if the search repeats twice. The free Groq limit for each model is 8,000 tokens per minute, 200,000 tokens per day and 100 requests per day, so the system may wait between steps. When the daily limit of `gpt-oss-120b` ends, the smaller `openai/gpt-oss-20b` finishes the analysis and the report says so. Check your account on the [limits page](https://console.groq.com/settings/limits).

## Testing

| Type | Examples |
|---|---|
| Normal cases | Clear idea, vague idea, idea that stays vague |
| Invalid input | Empty text, symbols only, very long text |
| Failures | Broken tools, rate limits, invalid answers, invented sources or quotes |
| Attacks | Prompt injection from the user, injection from a web page, attempts to leak the idea |

Step 12 uses a fake model and fake tools, so it tests the code and does not measure the quality of the model's answers. Step 13 tests with the real model and needs the keys.

## Future Improvements

- Read the full page instead of a snippet.
- Measure evaluation quality with a set of ideas reviewed by experts.
- Export the report as PDF.
- Run the model locally for confidential ideas.
- Connect official patent databases.
