# 岩通アイネット 公式ブランド素材（公開配信用）

岩通アイネット株式会社の企業ロゴ、および「IT Infrastructure Standardization」「ICT Infrastructure Implementation」のプロダクトロゴの、公開配信用の写しである。HTML等から公開URLで参照するために置く。

- 正本：`iwatsu-inet/iwatsu-inet-design-system`（非公開）、ブランチ `design-system-v2.1-visual-language`。対応するcommitとファイルごとのGit blobは `manifest.json` に記録する。本リポジトリのファイルは、正本と同一のバイト列である。
- 公開の判断：都知事、2026-12-26（外部公開を承認）。決定記録：Design System `90_evidence/decisions/2026-12-26-brand-assets-public-hosting.md`（`HD-DESIGN-20261226-BRAND-ASSETS-PUBLIC-HOSTING`）。
- 権利：公開は利用許諾ではない。著作権・商標その他の権利は岩通アイネット株式会社に帰属する。All rights reserved. 当社および当社が認めた制作物以外での使用を許諾しない。

## 使い方の規則（要点）

規則の正本は Design System にある。ここに書くのは要点だけである。

- ファイルを変更・再生成・描き直ししない。SVGの図形データを書き写さない。参照は下のURLで行う。
- 背景・パターン・装飾に使わない。プロダクトロゴを企業ロゴの代わりにしない。評価・認証を思わせる表現と並べない。
- Standardization は規則19、Implementation は規則20に従う。2つを並べるときは、同じ版・同じ高さにそろえ、資料の主題を先に置き、組み合わせた新しいマークを作らない。
- 光沢版は画面の資料だけに使う。印刷・メール・小サイズは平坦版を使う。濃色の地には白抜き版だけを使う。

## 参照URL

commitを固定したURLを使う。`<commit>` には本リポジトリのcommit SHAを入れる。

```
https://cdn.jsdelivr.net/gh/iwatsu-inet/iwatsu-inet-brand-assets@<commit>/<path>
```

例：`.../implementation/wordmark_ICT_impl_full_color_gloss.svg`

ファイルの一覧と正本との対応は `manifest.json` を見る。

## 更新

正本が変わったときは、正本から同一バイトで写し、`manifest.json` を更新する。旧版のファイルは commit 履歴に残し、上書きでの差し替えを前提としない。
