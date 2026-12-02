# API docs search

Given a question, this tool searches Markdown documentation and quotes the top-ranked passage with its file and section heading. I wrote a small set of fictional API docs to compare how well three search methods find the right section.

## Quickstart

Requires Python 3.12 or later.

```bash
python -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
python -m pip install -e .
python -m ragdocs index --docs data/sample_docs --backend bm25
python -m ragdocs ask "How do I paginate list endpoints?"
```

Point `--docs` at any directory of Markdown files. The other backends are `tfidf` and `embed`. The embedding backend downloads its model on first use. With `OPENAI_API_KEY` set, `ask --mode generative` sends the question and retrieved passages to the configured endpoint to draft a cited answer.

## The sample corpus

The [sample docs](data/sample_docs/) cover a fictional billing API in 15 pages. I wrote the [30 benchmark questions](eval/questions.jsonl) for those docs and marked one answer section per question.

Embeddings ranked the marked section first on 23 of 30 questions, BM25 on 19, and TF-IDF on 16. The embedding numbers are from a saved run. The [evaluation results](eval/results.md) include the per-question ranks and the paired comparisons. To rerun the two baselines, use `python eval/run_eval.py --backends tfidf bm25`.
