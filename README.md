# 《四万温泉入浴中心得》（1881，千葉大學附屬圖書館亥鼻分館 62849～46） / Shima onsen nyūyokuchū kokoroe — A guide to bathing and lodging at Shima Hot Springs, Japan

《四万温泉入浴中心得》是田村茂三郎於明治十四年（1881）刊行的日本湯治指南，現藏千葉大學附屬圖書館亥鼻分館（62849～46）。這張單頁印本列出泉名與泉質，說明當時旅客如何安排入浴、飲食和休息，並附客房、膳食及交通費表。讀者可由此研究明治時期的健康教育與溫泉旅行開銷。

資料涵蓋全張四層，提供原欄本、閱讀本、疑讀定位及影像連結，格式含 TXT、JSON、TSV 和 TEI XML。AI 初錄，尚未逐欄回圖覆核。未經人工全文校訂。

Shima onsen nyūyokuchū kokoroe is an 1881 Japanese hot spring guide issued by 田村茂三郎 and held by Chiba University Library, Inohana Library (62849–46). A single sheet brings together spring names, mineral composition, advice to bathers and tables of prices for lodging, meals and transport. It documents health education and the cost of spa travel in Meiji Japan.

All four bands of the sheet are covered by a column transcription, a reading edition, locations of uncertain readings and image links in TXT, JSON, TSV and TEI XML. Initial AI transcription, pending image review. No full human collation.

**v0.1.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25417601) · [系列 DOI](https://doi.org/10.5281/zenodo.25417600) · [館藏目錄](https://kokusho.nijl.ac.jp/biblio/300055936) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300055936/manifest) · [館方原圖](https://kokusho.nijl.ac.jp/api/iiif/300055936/v4/CBUL/CBUL-50102/CBUL-50102-00001.tif/full/5412,/0/default.jpg)

## 如何閱讀 · Reading the sheet

[閱讀 PDF](reading.pdf)　[連讀文字](reading.txt)　[逐欄本](columns.txt)　[振假名](glosses.tsv)　[費用表](fees.tsv)

印面分四層，逐層從右向左，直欄自上而下。上層含泉名、泉質與入浴須知。第二層續述日常起居。第三層列當時的病名與旅客須知，末條跨到第四層，接續價目及刊記。文字是歷史記錄，不作療效或現代醫療建議。

〖 〗表示暫讀，□ 表示殘缺或未辨，〔 〕為小字，｜分隔雙行。保留原件的歷史用語，未加現代標點。 全形空格用於區隔欄中不同項目。段落、層名與定位碼為編輯所加。正文不穿插振假名，另表依層、欄、同欄先後及所附原字定位。振假名可能有連綿或共訓，未能完全辨明。缺號不保證缺損字數。

例如 T4-07 是第四層自右起第七個轉錄單位。表格大標題自成單位，同一豎列上下數格可合錄一欄。費用表摘錄貸室、寢具、旅籠及中飯、交通各組，共 28 格。第 4 層第 11 欄及末段另有條件與註記，請與表格並讀。「同」照原印保留，不推算現值或換算單位。泉質數字的行列對應和小數記號仍須核圖。

The four bands run from top to bottom. Within each band, read columns from right to left. One table heading can form a unit, and vertically aligned cells may share a column ID. The reading edition joins columns without inserting glosses. Consult the separate gloss index for kana readings in sequence. 〖 〗 marks a tentative reading, □ an unreadable position, and 〔 〕 small script, with ｜ separating parallel lines. Unresolved glosses and damaged type remain. The price extract preserves ditto marks and excludes surcharges and conditional notes. Use the full fourth band for context.

## 檔案 · Files

- [book.json](book.json) / [columns.tsv](columns.tsv) — 109 個轉錄單位，含題名與表格。The JSON retains band notes and separate glosses.
- [book.tei.xml](book.tei.xml) — TEI XML, pb for the source image, div for a band, ab for a unit, hi for small text, unclear and gap for uncertainty. Text round-trip checked. No claim of schema certification.
- [frames.tsv](frames.tsv) — IIIF canvas, source image and SHA-256. [glosses.json](glosses.json) gives the separate gloss layer.
- [uncertainty.tsv](uncertainty.tsv) — 23 組正文行內標記。Offsets count Unicode code points from zero including markers. [annotations.tsv](annotations.tsv) records layout and additional notes. Counts overlap and do not measure error.
- 初錄版尚未回圖覆核。

## Methods

<p>依原件四層版面逐欄初錄。每層由右向左編欄。振假名與正文分列，細小字及紙損處有未定讀法。</p><p>The initial AI transcription follows the four printed bands. Columns run right to left within each band. Legible phonetic glosses are indexed separately. Faint print and damage limit some readings.</p>

## Notes

[[1, 'layout', '單張第一層，右起題名、湯名分格、成分及入浴注意。湯名上格地名分兩豎欄，下格分列湯名。成分下列讀數有雙行細字，個別數字介於兩欄之間。左端印色較淡，多處細小振假名未另錄。'], [1, 'annotation', '3 湯名首字形近監，或為鹽之略字，旁訓しほ待核。'], [1, 'annotation', '9 リ後長畫斷續，暫讀リートル。'], [1, 'annotation', '10 食上有墨痕。10、11、14、17 數值雙行按右先左後，首數後斜點以、記。'], [1, 'annotation', '11 首假名形近カ，亦可能ナ。右行首字形近コ或ク。'], [1, 'annotation', '12–14 兩組數值跨相鄰欄，暫以中心位置置於12、14，13下未見獨立數值，配屬待核。'], [1, 'annotation', '14 兒似作児，左旁有小點。'], [1, 'annotation', '18 マンカン末カ未見明確濁點，跟字下半漫漶。'], [1, 'annotation', '22–24 浴泉、華氏、度之より及害ひ等處字跡淡，需對圖複核。'], [2, 'layout', '第二層為通欄直書，各條首記一，部分欄下留白。右上第二欄下段紙缺一塊，近底緣有橫摺，左方淡印、細筆處間有磨損。'], [2, 'annotation', '1 少壮或少壯，右旁訓音較淡。'], [2, 'annotation', '2 入下紙缺，候選浴，原位留□。4 過下或ス、す。'], [2, 'annotation', '6–8 直ち浴せざれバ、慣、泉の性等牽連草字未定。'], [2, 'annotation', '9 壱形亦可能壹。10–11 入、せん事なり草書，待核。'], [2, 'annotation', '13–14 皆よろしからバ、居所、脱さゞる等暫依形切分，待核。'], [2, 'annotation', '15–16 拾丁後或より、よリ。道前有細筆，逍遥前或為を、或或別字，未定。'], [2, 'annotation', '18 退屈、睡意、耽眠均存疑，旁見くらし、ねむり等。'], [2, 'annotation', '20 汎或沐、酒，旁似しゅしよく。21–22 下帶、等洗ひて、濁す需核。'], [2, 'annotation', '23 話し雜又小或諸雜又小，末字貼近摺痕。24 唄、のこと形不明。'], [2, 'annotation', '25 隣房後字跡及補紙處未定，候選迷惑、造習，致間ひ亦疑。26 違ひ或悖ひ。'], [3, 'layout', '第三層右半接列病名，繼內服心得；中左有兩豎線夾「注意」，再列條文。底緣及左端墨色淺。病名間以全形空格分開。'], [3, 'annotation', '1 應或應、感。2 病字左附小字の類，附屬位置未定；淋痛或林痛，末四字音譯字待核。'], [3, 'annotation', '3 脱舊性疾或脱疽性疾、脱臼性疾，知覺下未見續字。4 痿痺亦作痿痹或萎痺。'], [3, 'annotation', '5–6 題首似搾、挹、奉，次欄首或本、此，服量前連寫草體須核。'], [3, 'annotation', '7 慎しみ、濫り或猥り。9 衂血下二字似まり，或衂す、衂あり。11 神字後或室、至。'], [3, 'annotation', '12–13 匁字及數值需回圖，空心或空腹。14 分時間連文未改。'], [3, 'annotation', '17 金銀或旅客，末或預け置、預けべし。18–20 漬物、其外、外店、求字暫判。'], [3, 'annotation', '21–24 自分、辨、行届、報すべき事草字需核。'], [3, 'annotation', '25–26 販賣主、世話方、定价、價格以字前後字跡斑駁，价形僅暫記。'], [4, 'layout', '第四層先承接上層注意末條，後接多組價目，第一格表題由右至左，表身逐欄自上而下。旅費表起首一格全藍，末欄細字兩行。左端為地名、年代與署名，紙緣留白。'], [4, 'annotation', '1–4 無札、御客、濫賣、あらを速ス、御知處草字未定。4 御旁似つげ，或諸。'], [4, 'annotation', '6 壹亦可能壱。11 來れハ亦可能來リハ。12 蒲或布。13–16 弐字及リン依印字暫記。'], [4, 'annotation', '21 焚形似林火。22–23 頭格跨兩豎欄，壱人ヨリ後細字似三或僅墨點，存□。'], [4, 'annotation', '24 江似丘、へ。25 疋字形近足，挺旁模糊。28–30 地名沢、入ス川、大ツカ需核。'], [4, 'annotation', '31 ヤグラ壱ツ、タキイ二錢以下及金二十錢マシ小字不清，二錢或二歲。'], [4, 'annotation', '32 万或萬。33 茂、板亦可能茂、版。']]

未經人工全文雙校、專家審定或準確率量測。影像、專用程式與私人工作紀錄未附。AI readings can share errors. No full reproduction workflow or accuracy measurement is supplied.

## 引用與訂正 · Citation and corrections

曲宸宇整理。Chu, Chen-Yu (2026). *《四万温泉入浴中心得》（1881，千葉大學附屬圖書館亥鼻分館 62849～46） / Shima onsen nyūyokuchū kokoroe — A guide to bathing and lodging at Shima Hot Springs, Japan*. v0.1.0. Zenodo. https://doi.org/10.5281/zenodo.25417601

訂正請附版本、層欄碼、現讀、擬讀及原圖依據。Please report corrections via [GitHub Issues](https://github.com/poplolioi11/chiba-300055936-shima-onsen/issues). See [LICENSE.md](LICENSE.md).
