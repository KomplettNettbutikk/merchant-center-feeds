# Merchant Center feeds

Public product feeds fetched by Google Merchant Center and ChatGPT Business
(URL sources).

## Sunn-Hest

- [`sunn-hest/kalender-feed.txt`](sunn-hest/kalender-feed.txt) — KKNEKKI Julekalender 2026 (and related calendar products as needed)
- Raw URL: https://raw.githubusercontent.com/KomplettNettbutikk/merchant-center-feeds/main/sunn-hest/kalender-feed.txt

## KomplettNettbutikk (ChatGPT Business)

OpenAI-format feed of the web shop packages and paid apps from
[komplettnettbutikk.no](https://www.komplettnettbutikk.no/).

The shop packages are Basis, Aktiv, Premium and Pluss. Their price in the feed
is the monthly price when the customer pays for 6 months. The monthly price
without that commitment is written in the description. Paid apps keep the
startup price in `price`, and the monthly fee in the description.

ChatGPT hosted URL accepts **gzip JSONL** (or CSV). Prefer the `.jsonl.gz`
link below.

| File | Use |
|------|-----|
| [`komplettnettbutikk/chatgpt-feed.jsonl.gz`](komplettnettbutikk/chatgpt-feed.jsonl.gz) | **Use this in ChatGPT** (gzip JSONL) |
| [`komplettnettbutikk/chatgpt-feed.csv`](komplettnettbutikk/chatgpt-feed.csv) | Uncompressed CSV also accepted |
| [`komplettnettbutikk/chatgpt-feed.csv.gz`](komplettnettbutikk/chatgpt-feed.csv.gz) | Gzip CSV |
| [`komplettnettbutikk/chatgpt-feed.jsonl`](komplettnettbutikk/chatgpt-feed.jsonl) | Uncompressed JSONL — ChatGPT may reject this |

Raw URLs:

```text
https://raw.githubusercontent.com/KomplettNettbutikk/merchant-center-feeds/main/komplettnettbutikk/chatgpt-feed.jsonl.gz
```

```text
https://raw.githubusercontent.com/KomplettNettbutikk/merchant-center-feeds/main/komplettnettbutikk/chatgpt-feed.csv
```

In ChatGPT Business → Add products → hosted URL, paste the **full** raw URL
(not truncated).

## Coda

Raw feeds wait on GitHub through the night,  
For merchants and for ChatGPT to cite.  
One public path, no secret gate to clear —  
The catalog arrives when asked for here.  


<!--
Local Variables:
mode: markdown
End:
-->
