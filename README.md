# Intelligent Enterprise Agentic Router

**Every message reaches the right department, with a draft reply.**

This project comes from the need to sort the messages that a company receives through one channel without a person reading and forwarding each of them. Its main value is to deliver work that is ready for review: the responsible department, the key data of the message and a first version of the answer.

The system is a multi-agent prototype that classifies incoming messages: job applications, sales enquiries, event invitations and others. Each text, PDF or image is screened, converted into structured data and returned as JSON with the responsible department and a draft e-mail. The project defines 16 agents with the OpenAI Agents SDK, validates their outputs with Pydantic and controls the order of the calls in Python. It was built for a coursework case study about a fishing company, OCEANIX Galicia S.A.

**Technologies:** Python, OpenAI Agents SDK, Pydantic, FastAPI, WebSocket, JavaScript.

**Status:** prototype from October 2025. Every agent uses `gpt-5-mini`, which OpenAI lists as [shut down on 11 December 2026](https://developers.openai.com/api/docs/deprecations). The code needs another model name before it can run, and no replacement has been tested.

## How it works

```mermaid
flowchart TD
    A["Message<br/>text, PDF or image"] --> B["Guardrails"]
    B -->|safe text| C["Intent classifier"]
    C --> D["Owner mapping"]
    D -->|job application| E["CV extractor"]
    E --> F["CV matcher"]
    F -->|match| G["Draft for HR"]
    F -->|no match| H["Draft rejection"]
    D -->|sales enquiry| I["Sales extractor"]
    I --> J["Draft sales briefing"]
    D -->|event or other| K["Draft acknowledgement"]
    G --> P["Packager<br/>one agent per route"]
    H --> P
    J --> P
    K --> P
    B -->|blocked| P
    P --> R["JSON result<br/>final_route and payload"]
```

- **Guardrails.** One prompt flags harmful content and jailbreak attempts and redacts phone numbers, addresses and national identifiers. Only this agent receives the original file; the others work with the text it returns.
- **Job applications.** The profile is scored from 0 to 100 against 12 vacancies defined in `router.py`. The prompt instructs the matcher to discard vacancies below 70; a candidate without a match receives a draft rejection.
- **Sales enquiries.** The lead receives a score and a priority from A to C.
- **Calls.** The agents run in sequence, with two model calls for a blocked message and up to seven for a job application. The web interface shows each step through a WebSocket.

## Recorded example

[`docs/example_run.txt`](docs/example_run.txt) is the console trace of one run with the sample CV in `data/`. It uses the first version of the configuration, which described a different sample company. The message was classified as `cv`, no vacancy matched and the final route was `hr_cv_reject`. It is a single example, not an evaluation.

## Getting started

Python 3.10 or later and an OpenAI API key are required. Each run is billed by OpenAI.

```bash
git clone https://github.com/alanslzrr/intelligent_enterprise_agentic_router.git
cd intelligent_enterprise_agentic_router
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
echo "OPENAI_API_KEY=your_key" > .env
```

Replace `gpt-5-mini` in `router.py` (16 occurrences) with an available model that accepts the reasoning effort and verbosity settings. Then start one of the two interfaces:

```bash
uvicorn app:app --host 127.0.0.1 --port 8000   # web interface at http://127.0.0.1:8000
python router.py                               # command line, lists the files in data/
```

The web interface accepts typed text, `.txt` and `.pdf`; images work only from the command line. The files in `data/` are fictitious samples. Drafts are written in Spanish; the prompts mix Spanish and English.

## Limitations

- Classification quality has not been measured: there is no labelled test set. There are no automated tests.
- The language model assigns the scores from a rubric in the prompt. The code checks neither the scores nor the threshold of 70, and the scores can vary between runs.
- E-mails are drafted but not sent. The acknowledgement for events and other messages is written without the content of the message.
- The web server has no authentication and does not validate upload names or file paths. It must run only on the local machine; `python app.py` listens on all network interfaces.
- Message content is sent to OpenAI, also in the traces of the SDK unless `OPENAI_AGENTS_DISABLE_TRACING=1` is set.

## Context and authorship

Developed by Alan Salazar in October 2025 for the course Tecnologías de Automatización y Robotización, Intelligent Systems Engineering degree, Universidad Intercontinental de la Empresa (UIE), Spain. The original [coursework report](docs/report.es.md) is available in Spanish.

## Licence

Released under the [MIT License](LICENSE).
