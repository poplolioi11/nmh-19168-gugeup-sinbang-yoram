# 《救急新方要覽》구급신방 요람（韓國國立韓文博物館藏袖珍抄本，한구 6989） / Gugeup sinbang yoram — A Korean Pocket Manuscript on Emergency Care in Hangul and Hanja

《救急新方要覽》（구급신방 요람）是韓國國立韓文博物館所藏的袖珍抄本，節錄《救急新方》，抄者與年代未詳。全書折裝，兩面書寫，以漢字標示病目，舊諺文與漢字夾寫。食積、頭痛及婦人門等題與朱記，可供比較民間醫書的摘抄方式、分類與韓語用字。

舊諺文連筆密集，保留大量暫讀與未辨字。引用前請對照原圖。全冊 92 幅附原圖連結，提供逐欄及閱讀用 TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐幅回圖裁定，附校訂紀錄。未經韓語史專家審定或人工全文校訂。

Gugeup sinbang yoram (구급신방 요람) is an undated Korean pocket manuscript at the National Hangeul Museum. An anonymous copyist abridged Gugeup sinbang on both sides of an accordion book. Red marks, headings in Hanja and passages in historical Hangul document how a reader arranged material on ailments including headaches and women’s health.

Many cursive Hangul readings are tentative or unresolved. Please check the images before quoting. The dataset links all 92 frames to their scans. It includes column and reading texts, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the scans, with a decision log. No expert review or full human collation.

**v0.2.0** · [本版 DOI](https://doi.org/10.5281/zenodo.25426401) · [系列 DOI](https://doi.org/10.5281/zenodo.25425401) · [書誌](https://archives.hangeul.go.kr/ko/M000000605/archv/ot/view?rcrdId=19168) · [館藏資料](https://archives.hangeul.go.kr/ko/M000000605/api/archv/ot/view?rcrdId=19168) · [GitHub](https://github.com/poplolioi11/nmh-19168-gugeup-sinbang-yoram)

## 閱讀與查證 · Reading and verification

[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

**舊諺文行草多處難辨。請先查逐欄本中的暫讀符號，再按幅號核對原圖。**

- 封面的書題與第 2 幅的朱書收在幅註。第 3 幅直接起正文，第 47 幅另有小題，第 48 幅續錄另一面。
- 第 68 至 91 幅的透印倒序對應第 26 至 3 幅。將一面左右翻轉後，比對直欄墨痕和朱點位置，逐對核查。可用 frames.tsv 的 mirrored_frame 欄來回定位。鄰折露出的重疊欄字只在所屬幅轉錄。
- 舊諺文連筆密集，多處音節與分字尚有疑問。引用前請核對原圖。〖 〗表示暫讀，□ 表示未辨，〔 〕內為小字，｜分隔雙行。閱讀本用括號合讀小字。保留舊諺文，不轉寫為現代韓語，不補現代標點。 共 692 個轉錄單位。例「003R01」是第三幅從右起第一欄。閱讀版分段僅供定位，請用能顯示古韓文字母的字型閱讀 TXT。

The writing on the covers and in red on frame 002 is described in the image notes. Read the main columns on 003–067 from right to left within each fold. Adjacent strips and reversed show-through are excluded from the running text. The mirrored_frame column pairs frames 068–091 with 026–003 in reverse order. Each pair was checked by comparing the mirrored ink patterns and red marks. Use a font with historical Hangul support.

- [分區索引](regions.tsv) 以每幅縮覽圖左上為原點，x、y、w、h 為估計像素座標及寬高。按 view_width、view_height 及原圖比例換算。分區可疊合。
- [small-text.tsv](small-text.tsv) 列 8 段小字。start、end 為逐欄 Unicode 碼位，從零起算，含括號，終點不含。
## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、hi 標小字、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 1493 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 1478 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links the museum record and each source image. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。起點從零起算，定位字串不含〖〗。 [初錄版](../v0.1.0/README.md)

## Methods

<p>分開保存兩份 AI 讀稿，逐幅核對原圖、記錄異讀與裁定。每折按直欄自右至左。保留舊諺文，不改寫為現代韓語。另註朱記與封面，排除相鄰折頁的重疊文字和反向透印。</p><p>Two separately recorded AI readings were compared with the scans, with differences and decisions documented. Columns run from right to left within each panel. Historical Hangul is retained. Cover writing and red marks are noted separately. Text showing through the sheet and overlapping edges is excluded.</p>

## Notes

<p>국립한글박물관 소장, 구급신방 요람(수진본), 한구 6989, OT2018-S013-F01-T0381. 공공누리 제1유형(출처표시). 원본을 전사하고 편집함. 館方著錄 44 折 88 面，影像序列共 92 幅，含封面及背透等。僅供歷史研究，不附館方影像。</p><p>National Hangeul Museum, Hangu 6989. Korea Open Government License Type 1 (attribution). The catalogue counts 44 folds and 88 sides. The 92 photographs also document the covers. No scans are redistributed. For historical research only.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu）整理。Chu, Chen-Yu (2026). *《救急新方要覽》구급신방 요람（韓國國立韓文博物館藏袖珍抄本，한구 6989） / Gugeup sinbang yoram — A Korean Pocket Manuscript on Emergency Care in Hangul and Hanja*. v0.2.0. Zenodo. https://doi.org/10.5281/zenodo.25426401

請透過 [GitHub Issues](https://github.com/poplolioi11/nmh-19168-gugeup-sinbang-yoram/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version DOI and column ID to report a correction. See [rights](LICENSE.md).
