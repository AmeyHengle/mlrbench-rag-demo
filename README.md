# RAG bridge-fact explorer

An interactive demo of where retrieval-augmented generation loses the *bridge fact* in long multilingual documents
(MLRBench Fact Chaining, bAbI QA3; 7 languages; 0k to 128k tokens).

- **Retrieval page:** the long document on the left with the story facts in bold and the three supporting facts highlighted.
  On the right: settings (language, story, context length, retriever, chunking, question vs. SF1 query, top-k), the top-k
  retrieved chunks, and the story facts in order, coloured by whether each supporting fact was retrieved
  (green: in story order, yellow: out of order, red: missed).
- **Analysis page:** (1) every chunk's similarity to the question vs. to supporting fact 1; (2) the bridge-fact rank or
  top-k hit by language and context length.
- **Guided tour:** walks through one story from 0k to 128k, from English to Hindi, and the oracle first hop.

The page is static: plain HTML and JavaScript with precomputed JSON. No server or build step.

## Current data

The demo has pilot results for one story (MLRBench id 203) in 7 languages at 6 context lengths:
- **Retrievers:** length baseline, BM25, mMPNet, mE5-base/large, BGE-M3, Qwen3-Embedding-0.6B, and BGE-M3 with the
  Jina and bge reranker.
- **Oracle first hop:** mMPNet and BGE-M3 queried with supporting fact 1.
- **Chunking:** 128-token windows and paragraphs.

Contexts follow the MLRBench exact mode (Llama-3.1 token budgets).

## Layout

```
docs/                 the website (GitHub Pages serves this folder)
  index.html          the whole app
  .nojekyll           tells GitHub Pages to serve files as they are
  data/
    meta.json         settings, methods and a rank summary for the Analysis page
    lang_<xx>.json    per language: story facts, questions, answers and the distractor texts used to rebuild contexts
    runs/<id>_<lang>_<length>.json   per context: fact positions, chunk spans and retrieval scores
```

## Publish on GitHub Pages

1. Create the repository and push (with the GitHub CLI; or create it on github.com and push):
   ```sh
   git init -b main
   git add .
   git commit -m "RAG bridge-fact explorer"
   gh repo create mlrbench-rag-demo --public --source . --push
   ```
2. Turn on Pages: **Settings → Pages → Build and deployment → Source: Deploy from a branch → Branch: `main`, folder:
   `/docs` → Save**. Or from the terminal:
   ```sh
   gh api -X POST repos/<your-user>/mlrbench-rag-demo/pages -f 'source[branch]=main' -f 'source[path]=/docs'
   ```
3. After a minute the site is at `https://<your-user>.github.io/mlrbench-rag-demo/` (shown on the same settings page).

Pages on a free GitHub account needs a public repository. Every push to `main` redeploys the site.

## Preview locally

The page loads its data with `fetch`, so opening `index.html` directly from disk does not work. Serve the folder instead:

```sh
python3 -m http.server -d docs 8000      # then open http://localhost:8000
```

## Updating the data

Replace the files in `docs/data/` with a new export that keeps the same file names and structure (`meta.json`,
`lang_<xx>.json`, `runs/*.json`). Then commit and push. The page reads its languages, lengths, stories, retrievers and
chunkings from `meta.json`, so more stories or methods need no change to `index.html`.
