# hirokiarashi.com

Hiroki Arashi の個人サイト。[Academic Pages](https://github.com/academicpages/academicpages.github.io) テンプレート(Jekyll)で構築し、GitHub Pages でホストしています。

公開URL: <https://1984akg.github.io/hirokiarashi.com/>

ページ構成: **About(トップ)/ Research(Publications + Presentations)/ Projects / CV**

## 更新の仕方

GitHub Pages の公開元ブランチ(現在は `academic-redesign`)に push すると自動でビルド・公開されます(数分かかります)。ローカルに Ruby や Jekyll をインストールする必要はありません。

発表・論文・プロジェクトは「1件 = 1ファイル」で管理しています。ファイルを追加すると Research / Projects / CV の各ページに自動で反映されます(個別ページは生成しません)。

### ニュース(トップページ)を追加する

[_data/news.yml](_data/news.yml) の先頭に1項目足します。トップページには新しい順に6件まで表示されます。

```yaml
- date: "Dec 2026"
  text: "ここに英語で1〜2文。*斜体* や [リンク](https://example.com) も使えます。"
```

### 発表(Presentations)を追加する

`_talks/` に `YYYY-MM-DD-短い名前.md` というファイルを作ります。Research ページ(新しい順)と CV に表示されます。

```markdown
---
title: "発表タイトル(英語。日本語発表の場合は英訳)"
collection: talks
type: "Conference presentation"   # Poster / Talk / Workshop presentation など
venue: "学会・イベント名"
date: YYYY-MM-DD
location: "開催地(例: Kyoto, Japan)"
authors: "Hiroki Arashi, Taro Yamada"   # 自分の名前は自動で太字になります
language: "Japanese"                    # 日本語で発表した場合のみ(「In Japanese」と表示)
invited: true                           # 招待講演の場合のみ(「(invited)」と表示)
award: "Best Poster Award"              # 受賞した場合のみ(太字で表示)
note: "補足を1文で(任意)"
slidesurl: "https://..."                # スライドへのリンク(任意)
---
```

### 論文(Publications)を追加する

`_publications/` に `YYYY-MM-DD-短い名前.md` を作ります。

```markdown
---
title: "論文タイトル"
collection: publications
category: manuscripts   # manuscripts(雑誌論文)/ conferences(会議論文)/ abstracts(査読付き抄録)/ invited(招待記事)/ books / theses
date: YYYY-MM-DD
authors: "Hiroki Arashi, Taro Yamada"
venue: "掲載誌・学会名"
details: "36 (Supplement 5), October 2026"   # 巻号・年月など(任意)
note: "補足を1文で(任意)"
language: "Japanese"                          # 日本語の文献の場合のみ
paperurl: "https://doi.org/..."               # 論文へのリンク(任意。タイトルがリンクになります)
---
```

カテゴリの種類・見出し・並び順は `_config.yml` の `publication_category` で定義しています。

### プロジェクト(Projects)を追加する

`_portfolio/` にファイルを作ります。ファイル名の順(番号順)に表示されるため、`01-`, `02-` … の番号で並び順を管理しています。

```markdown
---
title: "プロジェクト名"
collection: portfolio
area: research        # research(「Research」に表示)/ applied(「Applied AI and education」に表示)
org: "所属・実施機関"
period: "2026 – present"
stack: ["LLM", "RAG"]   # タグ(任意)
excerpt: "一覧に表示される説明文。"
---
```

### CV を更新する

[_pages/cv.md](_pages/cv.md) を直接編集します。各項目は次の形式の箇条書きです。

```markdown
* **Apr 2026 – Present:** **機関名**, 部署 — 役職
```

Publications / Presentations の欄は `_publications/`・`_talks/` から自動生成されるので編集不要です。

### その他

- トップページの文章・Research interests: [_pages/about.md](_pages/about.md)
- 名前・写真・一言紹介・メール・各種リンク(サイドバー): `_config.yml` の `author:` セクション
- 上部ナビゲーション: `_data/navigation.yml`
- プロフィール写真の差し替え: 640px 程度の正方形画像を `images/profile.jpg` として置く(大きな元画像は公開されないよう `_config.yml` の `exclude` に入れています)
- デザインは Academic Pages テンプレートのまま(配色は `_sass/theme/`、各パーツは `_sass/layout/`)
- `assets/js/main.min.js` は未使用の Plotly を外して軽量化してあります(4.6MB → 約95KB)。`assets/js/_main.js` を変更した場合は `npm install` のあと `npm run uglify` で作り直します

`_config.yml` を変更した場合、ローカルプレビュー中はサーバーの再起動が必要です(GitHub Pages 上は push だけでOK)。

## ローカルプレビュー

Docker を使うのが簡単です(Docker Desktop を起動しておく):

```bash
docker compose up
# http://localhost:4000/hirokiarashi.com/ を開く
```

Markdown や HTML の変更は自動で再ビルドされます(`_config.yml` の変更のみ再起動が必要)。
