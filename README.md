# 《四万温泉入浴中心得》（1881，千葉大學附屬圖書館亥鼻分館 62849～46） / Shima onsen nyūyokuchū kokoroe — A guide to bathing and lodging at Shima Hot Springs, Japan

《四万温泉入浴中心得》是田村茂三郎於明治十四年（1881）刊行的日本湯治指南，現藏千葉大學附屬圖書館亥鼻分館（62849～46）。這張單頁印本列出泉名與泉質，說明當時旅客如何安排入浴、飲食和休息，並附客房、膳食及交通費表。讀者可由此研究明治時期的健康教育與溫泉旅行開銷。

資料涵蓋全張四層，提供原欄本、閱讀本、疑讀定位及影像連結，格式含 TXT、JSON、TSV 和 TEI XML。兩份獨立 AI 讀稿經逐欄回圖裁定，附訂正表。未經人工全文校訂。

Shima onsen nyūyokuchū kokoroe is an 1881 Japanese hot spring guide issued by 田村茂三郎 and held by Chiba University Library, Inohana Library (62849–46). A single sheet brings together spring names, mineral composition, advice to bathers and tables of prices for lodging, meals and transport. It documents health education and the cost of spa travel in Meiji Japan.

All four bands of the sheet are covered by a column transcription, a reading edition, locations of uncertain readings and image links in TXT, JSON, TSV and TEI XML. Two separate AI readings were checked against the source image. A change list is included. No full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25417726) · [系列 DOI](https://doi.org/10.5281/zenodo.25417600) · [館藏目錄](https://kokusho.nijl.ac.jp/biblio/300055936) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055936/manifest) · [館方原圖](https://kokusho.nijl.ac.jp/api/iiif/300055936/v4/CBUL/CBUL-50102/CBUL-50102-00001.tif/full/5412,/0/default.jpg)

## 如何閱讀 · Reading the sheet

[閱讀 PDF](reading.pdf)　[連讀文字](reading.txt)　[逐欄本](columns.txt)　[振假名](glosses.tsv)　[費用表](fees.tsv)

印面分四層，逐層從右向左，直欄自上而下。上層含泉名、泉質與入浴須知。第二層續述日常起居。第三層列當時的病名與旅客須知，末條跨到第四層，接續價目及刊記。文字是歷史記錄，不作療效或現代醫療建議。

〖 〗表示暫讀，□ 表示殘缺或未辨，〔 〕為小字，｜分隔雙行。保留原件的歷史用語，未加現代標點。 全形空格用於區隔欄中不同項目。段落、層名與定位碼為編輯所加。正文不穿插振假名，另表依層、欄、同欄先後及所附原字定位。振假名可能有連綿或共訓，未能完全辨明。缺號不保證缺損字數。

閱讀版將 T1-03 至 T1-06 的地名上格連讀，下格另列湯名。T4-22 與 T4-23 亦依上下格分讀。逐欄本與 TEI 保留實體分欄。T3-26 末字「渡」接 T4-01「し置き」。本版修正初錄 README 的 Notes 顯示，逐欄附註見 annotations.tsv。changes.json 的正文位置先去除〖〗再從零計算，帶 -ruby 的項目記整欄旁訓。

例如 T4-07 是第四層自右起第七個轉錄單位。表格大標題自成單位，同一豎列上下數格可合錄一欄。費用表摘錄貸室、寢具、旅籠及中飯、交通各組，共 28 格。第 4 層第 11 欄及末段另有條件與註記，請與表格並讀。「同」照原印保留，不推算現值或換算單位。泉質數字的行列對應和小數記號仍須核圖。

The four bands run from top to bottom. Within each band, read columns from right to left. The reading edition joins headings across T1-03–04 and T1-05–06 and groups T4-22–23 by table cell. The final word in T3-26 continues at T4-01. In changes.json, offsets exclude tentative brackets, and -ruby refers to the full gloss list for the column. One table heading can form a unit, and vertically aligned cells may share a column ID. The reading edition joins columns without inserting glosses. Consult the separate gloss index for kana readings in sequence. 〖 〗 marks a tentative reading, □ an unreadable position, and 〔 〕 small script, with ｜ separating parallel lines. Unresolved glosses and damaged type remain. The price extract preserves ditto marks and excludes surcharges and conditional notes. Use the full fourth band for context.

## 檔案 · Files

- [book.json](book.json) / [columns.tsv](columns.tsv) — 109 個轉錄單位，含題名與表格。The JSON retains band notes and separate glosses.
- [book.tei.xml](book.tei.xml) — TEI XML, pb for the source image, div for a band, ab for a unit, hi for small text, unclear and gap for uncertainty. Text round-trip checked. No claim of schema certification.
- [frames.tsv](frames.tsv) — IIIF canvas, source image and SHA-256. [glosses.json](glosses.json) gives the separate gloss layer.
- [uncertainty.tsv](uncertainty.tsv) — 60 組正文行內標記。Offsets count Unicode code points from zero including markers. [annotations.tsv](annotations.tsv) records layout and additional notes. Counts overlap and do not measure error.
- [changes.json](changes.json) 列校訂及存疑，含未改字的判斷。 [初錄版](https://github.com/poplolioi11/chiba-300055936-shima-onsen/tree/v0.1.0) 保留供比較。

## Methods

<p>分別據全幅及分區影像讀錄，封存兩稿後逐欄比對，再回查原圖的字形、數字及表格位置。每層由右向左編欄。振假名與正文分列，細小字及紙損處有未定讀法。</p><p>Two isolated AI readings were frozen before comparison. Text, figures and table positions were then checked against the scan. Columns run right to left within each band. Legible phonetic glosses are indexed separately. Faint print and damage limit some readings.</p>

## Notes

<p>「四万温泉入浴中心得」（千葉大学附属図書館所蔵・提供）を翻刻・編集。 館方影像未附。原件的病名與療效說法僅供歷史研究。</p><p>Source DOI 10.20730/300055936. Transcribed and edited from the image provided by Chiba University Library. No source image is distributed. Historical claims are preserved for research only.</p>

未經人工全文雙校、專家審定或準確率量測。影像、專用程式與私人工作紀錄未附。AI readings can share errors. No full reproduction workflow or accuracy measurement is supplied.

## 引用與訂正 · Citation and corrections

曲宸宇整理。Chu, Chen-Yu (2026). *《四万温泉入浴中心得》（1881，千葉大學附屬圖書館亥鼻分館 62849～46） / Shima onsen nyūyokuchū kokoroe — A guide to bathing and lodging at Shima Hot Springs, Japan*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25417726

訂正請附版本、層欄碼、現讀、擬讀及原圖依據。Please report corrections via [GitHub Issues](https://github.com/poplolioi11/chiba-300055936-shima-onsen/issues). See [LICENSE.md](LICENSE.md).
