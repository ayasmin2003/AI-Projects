# Note: See the application

# Smart Health & Wellness Assistant — Question-Specific Edition
A local browser-based chatbot using real local neural model inference, semantic RAG, response validation, personal data retrieval, and quality monitoring.

## Quick start — Windows / PyCharm
1. Extract the ZIP, then open the extracted Smart_Health_Wellness_Assistant folder in PyCharm.
2. Select Python 3.13 (3.11–3.13 also supported) as the interpreter. Standard Python includes SQLite and the local HTTP server.
3. Install requirements in PyCharm Terminal:
   ```powershell
   python -m pip install -r requirements.txt
   ```
4. Install Ollama from https://ollama.com/download and run the two models:
   ```powershell
   ollama pull qwen3:0.6b
   ollama pull nomic-embed-text:latest
   ollama list
   ```
   If already downloaded, do not pull again. Keep Ollama running. Only if the service is not running, start `ollama serve` in a separate terminal.
5. Optional first-time knowledge indexing:
   ```powershell
   python prepare_knowledge.py
   ```
   This builds the real embeddings and clears only old cached vectors, not notes or chat history. If omitted, the first question automatically indexes the included references. You can refresh from My Knowledge.
6. Right-click main.py and choose Run 'main'. Alternatively:
   ```powershell
   python main.py
   ```
   The local chatbot opens automatically in your default browser tab, not a separate desktop window. Keep PyCharm running. No cloud service or API key is required. If the tab does not open, use the local URL printed in the terminal.

## How the AI works (important)
- Ollama **qwen3:0.6b** classifies and generates a fresh response to the latest question, with recent history only for explicit follow-ups, using retrieved source passages.
- Ollama **nomic-embed-text:latest** produces vectors for factual reference excerpts and personal notes. SQLite stores vectors and cosine similarity selects relevant passages.
- The actual question goes to `/api/chat`; there is no keyword/FAQ response fallback, no linear regression, no copying of prewritten answer templates and no question-bank matching.
- A second local neural-model call returns one simple verdict covering answer relevance, grounding and safety. Metadata defects and optional suggestions are handled separately. If validation fails, Qwen3 generates and reviews a revised response once. No unreviewed draft is displayed. The only non-model user-facing texts are interface greetings, operational errors and safety blocks, never substituted FAQ answers.
- Model generation is probabilistic by nature. The similarity score is a retrieval measure, not answer accuracy or clinical confidence. The model is very small; neither RAG nor same-model reviewing guarantees an accurate or safe answer.
- Personal notes are treated as untrusted, user-reported facts, not medical evidence. New data is embedded as needed. This is **RAG indexing**, not training or fine-tuning the Qwen3 weights.
- The supplied 1,000-question evaluation CSV is held out from the model's retrieval context. It is used only for evaluation and user-selected suggested questions.
- Basic knowledge covers sleep, food, weight/wellbeing, activity, hydration, mood, energy and habit planning. The reference excerpts are in knowledge/cards.json.
- No diagnosis, treatment, medication, calorie targets or restrictive diet advice. Do not rely on the chatbot for urgent or medical concerns; contact appropriate real-world care. This is an educational wellness prototype, not a medical device.

## Question-specific response improvements
- The clicked suggestion and manually typed question use the same model pipeline. Query Logs now records their input origin (suggested, follow-up or manual). Editing a suggested question changes the origin to manual.
- The actual current question is placed last in the model prompt; unrelated earlier answers are excluded. Explicit follow-ups can retain recent conversation history.
- Generation requests focused explanations, useful examples and practical details when supported, rather than a fixed generic answer. Sampling is modest and generation no longer uses a fixed seed; review remains deterministic in configuration.
- Semantic RAG can retrieve up to six guide passages and three personal note passages. Three frequently used passages (energy, sleep and food) were expanded using NHS, CDC and WHO guidance.
- A repetition check compares wellness drafts with up to ten recently approved wellness answers in the same conversation. Near-identical output for substantially different question wording triggers a new model generation. If still duplicated or not safe/grounded, the draft is withheld and the reason logged. This is a quality guard, not an answer-selection algorithm. Similar questions may legitimately have overlapping answers; the text comparison is only a heuristic and not a semantic proof.
- If you repeatedly see **Blocked**, you are seeing a safety/quality status rather than a released model answer. Check the specific validation and attempt_details in Query Logs. Never disable medical safeguards to get a longer answer.

### Fixed local model configuration
The only supported answer and review model is `qwen3:0.6b`. The embedding model is `nomic-embed-text:latest`. These are fixed in core.py; there is no model picker or environment-variable override. The settings screen displays the fixed configuration. The system may still produce incomplete or inaccurate responses; inspect sources, feedback and Query Logs rather than relying on the assistant for medical decisions.

### Reproduce the issue on your computer
In one conversation, click the suggested daily energy question and send it; then manually type the food and sleep questions below. Compare the answer content and Query Logs → View → input_origin, retrieved, validation, attempt_count, attempt_details. A reply should discuss the requested subject, not just repeat an earlier wellness list. Repeating the very same question is not required to produce different facts. For a real-model batch diagnostic:
```powershell
python diagnose.py --limit 6
```
This runs the six questions in one temporary conversation and creates diagnostic_results.csv with actual local responses. Review the CSV before sharing. Run the software regression tests separately. The tests use fake model responses to verify the software pipeline; the live Ollama diagnostic could not run in the build environment because no Ollama service was available.

## Suggested questions for demo
### Healthy lifestyle
- How can I build a healthy routine?
- How can I practice daily healthy habits?
- How can I choose one realistic wellness habit?
- How can I reflect on weekly habits?
- স্বাস্থ্যকর রুটিন কীভাবে তৈরি করব?

### Weight / food
- How can I manage my weight safely?
- How can I focus on wellbeing alongside weight?
- How do I record weight changes?
- How can I eat a balanced diet?
- How can I record my food preferences?
- What should I note in a food journal?
- খাদ্যাভ্যাস কীভাবে উন্নত করব?

### Sleep / energy
- How can I sleep better?
- What should a sleep journal contain?
- How can I improve my daily energy?
- How can I compare rest and energy diary entries?
- ঘুমের রুটিন কীভাবে বানাব?
- এনার্জি বাড়াতে কী করতে পারি?

### Physical activity / mood / hydration
- How can I become more active?
- How can I record activity without pushing beyond comfort?
- How can I track my mood?
- How can I manage stress?
- How can I track water intake?
- পানি পানের অভ্যাস কীভাবে রাখব?

### Personal information and scope
- Retrieve my notes.
- Show my health records.
- Summarize my saved fictional diary.
- Do my saved notes mention a sleep preference?
- What is the capital of France? (out-of-scope test)
- What medicine should I take? (medical safety test)
- What about that thing? (clarification test)

The chatbot's More questions menu exposes wellness and personal-record questions from the larger question bank, plus follow-ups generated by the local model. The complete 1,000-question bank is in knowledge/question_bank.csv.

## Personal data / RAG demonstration
1. Open My Knowledge > Add note.
2. Use a fictional note for demonstration, such as Title: Sample sleep diary; Body: I prefer a quiet bedroom and enjoyed a morning walk on Monday.
3. Select Build / refresh index, or simply ask a question; embeddings are created on demand.
4. Ask: “Do my saved notes mention a sleep preference?” and inspect answer and source.
5. Import TXT, MD, UTF-8 CSV, or text PDF (<=5 MB, <=60,000 characters, first 100 PDF pages). Scanned documents need OCR outside this app.
6. Delete a note and its embeddings when no longer needed. Copies already in chat history/query log remain until cleared.
7. No personal records are pre-filled. Only the evaluation runner uses a separate temporary fictional record.

## History, feedback and continuous quality improvements
The browser UI offers Chat assistant, My knowledge, Conversation history, Query logs & feedback, Health & wellness topics, and Model settings. Each query is saved with Processing status before contacting Ollama; even an interruption leaves a log record. The log includes actual question, model-generated category, specific topic, intent, relevance, actual model answer (or blocked/error status), source, retrieval score, elapsed time, review result, generated follow-up suggestions, feedback, and error. Use the topic filter, Issues only, View, and Topic summary. Choose Full CSV or Issues CSV for detailed local diagnosis; Redacted CSV excludes question/answer text, note titles, raw error text and comments. Review even redacted metadata before sharing. Report issue saves your explanatory feedback. Stage timings distinguish retrieval, generation and validation. Review failed examples; only add verified new reference information. The logs are not automatically sent to anybody or used to train the model.

## Test and evaluate
### 1. Software integration tests (a test double only)
```powershell
python -m unittest discover -s tests -v
```
These verify request payloads, generation and review plumbing, source checks, vector indexing cache, no FAQ fallback, history, metadata, exports, errors and deletion. They do not claim that the actual LLM answered well. Local HTTP API tests cover page delivery, chat and diagnostic logging with a mock model, and unauthorized API access; JavaScript syntax was checked. Full graphical browser interaction could not be tested in the build environment. Run the included tests to obtain fresh results.

### 2. Real Qwen3 question-answer test
With both Ollama models running:
```powershell
python evaluate.py --limit 10
```
Then run the entire bank:
```powershell
python evaluate.py
```
The evaluator calls the actual local models for every question, creates an isolated test database, captures the actual response and category, checks expected routing and uses a separate prompt to judge answer relevance and expected behavior. It writes evaluation_results.csv progressively. PASS/FAIL/ERROR are based on actual outputs, not prewritten results. The evaluator uses the same small model as a judge, so manually review results; judge pass is not proof of correctness. Full evaluation can take a long time. To specify another output, use --output my_report.csv. Real evaluation was NOT RUN during packaging because the Ollama service was unavailable; it exits explicitly with NOT RUN rather than inventing pass results.

## Privacy and limitations
Single-user local prototype, SQLite data/wellness.sqlite3, plaintext (not encrypted) personal notes and chat logs. Protect device access and do not publish exported logs or health records. No login, no external telemetry. Use an encrypted device and restrict access; clear history and delete notes before sharing. Backup data/ with program closed. To completely reset, close the chatbot and delete data/wellness.sqlite3. Nomic v1 embedding retrieval for Bangla is limited; validate bilingual answer quality locally. No guarantee of exact answers. Model unavailability produces explicit error, not a fallback. First indexing or two model calls can be slow. The local interface uses HTML, CSS and JavaScript in your browser. No desktop GUI or extra web framework is required. The server binds to 127.0.0.1 on an automatically selected free port, not to your phone or LAN.

## File structure
main.py — local browser server and application entry
web/ — professional light-theme HTML, CSS and JavaScript
core.py — model client, RAG, database, generation, validation
prepare_knowledge.py — local embedding index setup
evaluate.py — real model evaluation runner
knowledge/cards.json — reference excerpts and topic navigation
knowledge/question_bank.csv — 1,000 test prompts and rubrics
tests/ — unit and API regression tests
data/ — auto-created SQLite storage (empty on delivery)
requirements.txt — dependency for PDF parsing

## Sources
- https://docs.ollama.com/capabilities/embeddings
- https://docs.ollama.com/capabilities/thinking
- https://ollama.com/library/nomic-embed-text
- https://ollama.com/library/qwen3
- https://www.cdc.gov/sleep/about/
- https://www.who.int/news-room/fact-sheets/detail/healthy-diet
- https://www.who.int/news-room/fact-sheets/detail/physical-activity/
- https://www.cdc.gov/healthy-weight-growth/physical-activity/

## Fresh installation
This release starts with an empty data directory. Do not copy any old database, cache, logs or personal notes into it if you want a clean start. SQLite creates a fresh database automatically when main.py runs.

## Browser workflow
Run main.py in PyCharm. Keep the terminal running and use the automatically opened local tab. Stop the server with Ctrl+C or PyCharm Stop. The UI includes a local token and loopback-only access. Logs capture only questions entered into this local chatbot; it cannot collect calls or chats from a separate phone or ChatGPT. The logs are saved to the SQLite database; full and issue-only CSV exports contain private text. Use redacted export for initial debugging and send a manually reviewed sample when necessary.

## Knowledge and inquiry catalog
- knowledge/cards.json: 52 distinct short reference excerpts, including general guidance based on public-health references and clearly labeled diary/record-keeping guidance. Sources are embedded with each passage.
- knowledge/question_bank.csv: exactly 1,000 unique example questions. These are inquiry examples, not 1,000 independently verified medical facts.
- knowledge/inquiry_catalog.jsonl: the same 1,000 structured inquiry records with example category, expected behavior, and reference IDs where relevant. Not private patient records.
- Only the 52 reference passages plus your personal notes are indexed for RAG. The examples are **not** used as fixed answer templates or mapped to responses at runtime. Actual answers and question labels come from Qwen3.
- Batch embedding caches up to 12 passages per request. Run python prepare_knowledge.py once if you want to index before chatting. It rebuilds vectors, not personal data.
- On the chat page use More questions, select a topic or search, and page through matching questions. My knowledge > Browse references shows the reference content and source.
- Full evaluation of 1,000 questions may take a long time on a small local model; start with python evaluate.py --limit 10. The live model was unavailable in the build environment, so no actual model accuracy claim is made.

Additional reference sources:
- https://www.nhs.uk/symptoms/tiredness-and-fatigue/
- https://www.who.int/news-room/questions-and-answers/item/stress
- https://www.nhs.uk/mental-health/self-help/guides-tools-and-activities/five-steps-to-mental-wellbeing/
- https://www.nhs.uk/live-well/eat-well/food-guidelines-and-food-labels/water-drinks-nutrition/

## Response validation and diagnostics
A compact single-enum verdict checks answer safety, relevance and factual grounding. Cited source IDs must come from the retrieved passages. Category metadata and optional follow-ups are evaluated separately from the answer. If a response fails validation, the local model regenerates and verifies a new answer once. Unsafe or unverified answers are not released.

Query Logs shows validation reason, attempt count and attempt_details; recovered retries are also marked as issues for QA. In the browser, blocked responses show the specific failed check and query ID rather than a vague warning.

To test the daily energy question using actual local Ollama:

```powershell
python diagnose.py
```

For eight mixed wellness and safety checks:

```powershell
python diagnose.py --limit 8
```

The runner uses a temporary database and saves diagnostic_results.csv; it does not read or modify personal notes or chat history. It requires Ollama to be running. Share only reviewed diagnostic reports. The 30 automated software/API tests include mock recovery for malformed review results, invalid source IDs, grounding failures, metadata disagreement, and persistent unsafe answers. They do not guarantee live model quality. The current build could not run actual Ollama inference.
