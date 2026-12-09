# pdf（PDFの作成・編集・抽出）

出典：anthropics/skills の skills/pdf（2026-11-30 に全文確認）。2026-11-30、利用者の指示で採用。要点のみを自分の言葉でまとめたもの。公式スクリプトは取り込んでいない。原文：https://github.com/anthropics/skills/blob/main/skills/pdf/SKILL.md

## 進め方
1. まず対象PDFの構造を調べる：ページ数、テキスト、表、画像、フォーム、メタデータ。
2. 用途に合った道具を選ぶ：生成は reportlab 系、結合・分割・ページ操作は pypdf、表の抽出は pdfplumber、画像化は pypdfium2、OCR は tesseract、最適化は pikepdf／Ghostscript、暗号化・復号は qpdf／pypdf。
3. PDFのバイナリを直接編集しない。PyPDF2 は非推奨（pypdf を使う）。pikepdf は専用ツールの裏側でのみ使い、自分のコードで直接は使わない。
4. レイアウト抽出に pdftotext／pdftohtml は使わない（表・段組が崩れる）。

## 検証（必須）
- 作成・編集後は、テキスト・表・フォームを抽出し直して内容を確認する。
- ページ数、内容、ファイルサイズが意図どおりか確認する。
- 画像の DPI とフォントの埋め込みに注意する（文字化け・欠落の原因になる）。

## 注意
- PDFのパスワードはファイル自体の保護用であり、アカウント認証とは別物として扱う。
