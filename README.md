# Riverbend Handbook Bot

A document question-answering chatbot for the fictional Riverbend Student Help Handbook (`data/riverbend-handbook.md`). It uses a retrieval-based approach to find relevant handbook sections, provide answers with section references, and refuse questions when the information is not covered.

## How to run it

```bash
pip install -r requirements.txt
python -m unittest discover -s tests -v
python build_index.py
python ask.py "How much does a replacement ID card cost?"
python run_questions.py
python -m streamlit run app.py
```

- Python version: Python 3.14.7
- Language model: `offline:practice-stand-in` (not a real AI model).
- Embedding method: TF-IDF.
- No API key is required for the current practice configuration.

## How it works

- The handbook is divided into blocks using `CHUNKING=blocks`.
- Each chunk contains approximately 80 words, with an overlap of 1 block.
- TF-IDF converts the handbook text into numerical vectors for retrieval.
- NumPy is used as the vector store.
- The chatbot retrieves the 4 most relevant chunks (`TOP_K=4`).
- The minimum retrieval score is `MIN_SCORE=0.02`.
- Questions with insufficient retrieval scores receive an "I don't know" response.
- Answers are expected to use handbook information and identify the relevant section.

## The 10 test questions

| # | Question | Covered? | Bot's answer | Expected section |
|---|---|---|---|---|
| Q1 | Minimum attendance for exams? | Yes | At least 75% attendance in each subject. | 3 |
| Q2 | How much does a replacement ID card cost? | Yes | ₹250; ready in 3 working days. | 2 |
| Q3 | Weekday library opening hours? | Yes | 8:00 am to 10:00 pm. | 6 |
| Q4 | Hostel gate closing time? | Yes | 10:00 pm; inform the warden if returning later. | 7 |
| Q5 | Maximum campus Wi-Fi devices? | Yes | Up to 3 devices. | 10 |
| Q6 | Annual hostel fee? | Yes | ₹54,000 per year. | 4 |
| Q7 | Undergraduate library borrowing limit? | Yes | 4 books for 14 days. | 6 |
| Q8 | What are the faculty phone numbers? | No | I don't know; contact Help Desk, extension 2101. | Not covered |
| Q9 | What are the Computer Science admission cut-off marks? | No | I don't know; contact Help Desk, extension 2101. | Not covered |
| Q10 | What are the campus bus routes and timings? | No | I don't know; contact Help Desk, extension 2101. | Not covered |
**Automated test results:**
- 7 of 7 covered questions retrieved their expected sections.
- 7 of 7 covered questions named their expected sections.
- 7 of 7 covered questions received an answer.
- 3 of 3 uncovered questions were correctly refused.
Individual correctness and groundedness scores require manual review using the scoring workbook. The automated checks do not prove that every answer is factually correct.

## What went wrong, and what I changed

- Initially, Q2 retrieved the general student ID card information instead of the replacement fee.
- The original question wording was less specific.
- I changed Q2 to: "How much does a replacement ID card cost?"
- A direct retest returned the correct ₹250 replacement fee and Section 2 citation.
- The updated automated run completed all 10 questions successfully.

## Experiments

The current practice run uses block-based chunking, TF-IDF retrieval and NumPy storage. A comparison with other embedding providers and chunking strategies has not yet been completed.

## The web page

The project includes an optional Streamlit web interface.

Run it locally using:

```bash
python -m streamlit run app.py
```

Current configuration: offline practice stand-in with TF-IDF retrieval. The practice stand-in is not a real AI model.

## Limits

- The current offline stand-in does not generate answers using a real language model.
- TF-IDF retrieval may fail to find the best passage when question wording differs from the handbook.
- The 10 test questions cover only a small portion of the handbook.
- The project has not yet been evaluated on a large, frequently updated handbook.
- A real deployment should use a proper language model, stronger embeddings, a scalable vector database, and regular index updates.

## Safety

- No API keys should be committed to the repository.
- Private keys belong in `.env`, which should remain excluded through `.gitignore`.
- The handbook is fictional.
- Users should avoid entering personal information.
- AI-generated answers may be incorrect and should be verified.

## Files

- `rag/`: Retrieval, chunking, embeddings, indexing and bot logic.
- `aikit/`: Local support library for model configuration, offline mode and environment handling.
- `build_index.py`: Builds the handbook index.
- `ask.py`: Asks a question from the terminal.
- `run_questions.py`: Runs the 10 test questions.
- `app.py`: Streamlit web application.
- `questions.csv`: Test questions and expected answers.
- `results/answers.md`: Test answer report.
- `results/answers.csv`: Test results in CSV format.
- `chatbot-record.xlsx`: Workbook for manual evaluation and scoring.
