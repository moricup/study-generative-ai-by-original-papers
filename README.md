# 概要
菊田、原論文から解き明かす生成AI、技術評論社、2025 の勉強ノートです。

# セットアップ
## Python環境
uvを入れ、 `uv sync` にて環境構築。

## Hugging Faceトークン取得
（`chap-8/section-8-2.ipynb` を使用する場合のみ）

1. Hugging Faceに登録し、Read権限のトークンを取得。
2. `.env` ファイルに `HF_READ_TOKEN=hf_${YOUR_TOKEN}` を設定。
