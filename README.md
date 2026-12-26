# 《知足齋毉辯》（德本，擇善居摹刻，千葉大學附屬圖書館亥鼻分館，國書 300054999） / Chisokusai iben — Tokuhon’s Discourse on Medicine, a White-on-Black Facsimile

《知足齋毉辯》是擇善居摹刻的德本醫論，千葉大學藏本的朱紙見返題「毉辯」，正文題「毉之辯」。這本黑底白字的醫書先談飲食與腹中，再論脈象、寒熱及脾胃。文末記乙酉歲霜月，署名下有花押，對頁另有墨書題記。這些特徵可供研究日本醫學思想、醫書的摹刻與流傳以及漢字和片假名的連寫。

一冊 16 幅均可定位原圖，提供逐欄本、閱讀本、TXT、JSON、TSV、TEI XML 與 PDF。兩份獨立 AI 讀稿經逐欄回圖裁定，附校訂紀錄。疑讀另標，未經人工全文校訂。

Chisokusai iben is a Japanese medical essay attributed to Nagata Tokuhon. Chiba University Library’s copy opens with a red title leaf and reproduces cursive writing in white on black. It discusses digestion, the pulse and distinctions between heat and cold. A dated subscription, a personal mark and a handwritten inscription on the facing page document the transmission of the text.

All 16 frames link to their images. The release includes column and reading editions in TXT, JSON, TSV, TEI XML and PDF. Two independent AI readings checked against the image, with a decision log. Doubtful readings are marked. No full human collation.

**v0.2.0** · [本版下載](https://github.com/poplolioi11/chiba-300054999-chisokusai-iben/releases/tag/v0.2.0) · [書誌](https://kokusho.nijl.ac.jp/biblio/300054999) · [IIIF](https://kokusho.nijl.ac.jp/biblio/300054999/manifest) · [GitHub](https://github.com/poplolioi11/chiba-300054999-chisokusai-iben)

## 閱讀與查證 · Reading and verification



[閱讀 PDF](reading.pdf)　[純文字](reading.txt)　[逐欄本](columns.txt)　[原圖索引](frames.tsv)

全冊 16 幅。002 封面題簽首字殘損，003 右面為朱地見返。006 左面起黑地白字陰刻摹本，007 至 013 各面五欄。014 右面收文末、紀年與署名，署名下的花押另記位置，不拆為文字。左面下方兩欄墨書題記也收入閱讀本。館號、印記、貼標與透背字影見逐幅說明及版面索引。

The 16 images include a worn title slip in 002 and a red title page in 003. The facsimile reproduces handwriting in white on a black ground from the left of 006 to the right of 014. The final signature has a stylized flourish (kaō), recorded as a separate region. Two ink inscriptions appear at lower left in 014. The frame notes and region index document shelf marks, seals, labels and show-through.

〖 〗標暫讀，□ 標未辨。每欄各占一行，照錄假名和疑字，保留短欄空白，原件未加句讀，整理時亦不另加標點。 共 87 欄。先讀右面，再讀左面，各面由右向左。例「014L02」為第 014 幅左面自右起第二欄。閱讀本收 002、003、006 至 014 共 11 幅。PDF 橫排，每行左側標原欄號，換面加大行距。空白與錯落位置按原圖概略安排，請由各頁上方連結核對原圖。

The reading edition covers the 11 images with transcribed columns, 002, 003 and 006–014. Read the right side before the left and each side from right to left. The PDF displays one horizontal line per original column, with its identifier in the margin and extra space between sides. Indentation approximates the placement of shorter columns. Each page links to its source image. Both editions retain kana and tentative readings (〖 〗). A square (□) marks an illegible character. No modern punctuation has been added.

- [版面索引](regions.tsv) 列各幅的圖像區域。x、y 自左上起算，w、h 為寬及高，按 view_width、view_height 與原圖尺寸的比例換算。observed_index 為獨立版面觀察順序。邊界是估計值。
- The region index gives estimated rectangles in pixels on scaled views. It does not supply individual character coordinates.
- [small-text.tsv](small-text.tsv) 沿用系列欄位。本冊無獨立小字標記，僅列欄名。The small-text table contains its header only.

## 檔案與限制 · Files and limitations

- [book.json](book.json) 與 [columns.tsv](columns.tsv) 保存逐欄文字。[book.tei.xml](book.tei.xml) 以 pb 標幅、ab 標欄或項目、unclear 標暫讀、gap 標未辨。XML 已解析及核對字串，未作專門 TEI schema 認證。
- [uncertainty.tsv](uncertainty.tsv) 索引 22 組行內標記，offset 自欄首第 0 個 Unicode 碼位起，含編輯符號。另見 [annotations.tsv](annotations.tsv) 所列 22 則逐幅說明，兩表可重疊，不可相加為錯字數。
- [frames.tsv](frames.tsv) links each IIIF canvas and the source image used for review. SHA-256 values describe those image bytes. [statistics.json](statistics.json) counts marked spans and notes separately.
- [changes.json](changes.json) 列逐題處理與圖像定位，含保留及待核。對讀[初錄版](https://github.com/poplolioi11/chiba-300054999-chisokusai-iben/tree/v0.1.0)。 The review log records editorial decisions, including unchanged and unresolved readings.
- JSON and TSV retain the marked columns. TEI XML was parsed and checked against them without a formal TEI schema validation. The uncertainty index counts marked spans from offset zero within each column. Frame notes may overlap with those spans. Neither count measures errors.

## Methods

<p>兩份獨立 AI 讀稿分開封存，逐幅對照原圖，保留校記與疑讀。逐欄本分錄題簽、見返、正文及墨書題記。保留片假名、重文記號、合文和疑字，印記與花押見幅註。閱讀版依欄換行，未加現代標點。</p><p>Two independent AI readings were checked against the scans. Decisions and uncertainties are recorded. The transcription separates the cover label, title leaf, text and handwritten inscription. It preserves katakana, iteration marks, ligatures and uncertain readings. Frame notes record stamps and the signature mark. The reading edition follows the original columns without modern punctuation.</p>

## Notes

<p>千葉大學附屬圖書館亥鼻分館藏，DIG-CBUL-10613，74412。國書資料庫題「知足斎医弁」，著者作永田徳本，其他書目亦見長田徳本。乙酉為所摹文本署年，未用作此本刊年。第 005 幅為透字，正文自第 006 幅起。未附館方影像。</p><p>Chiba University Library, Inohana Branch, DIG-CBUL-10613, 74412. Source DOI 10.20730/300054999. The NIJL catalogue lists 知足斎医弁 under 永田徳本, also catalogued elsewhere as 長田徳本. The cyclical date in the text does not establish the printing date of this copy. Frame 005 shows bleed-through. The text begins on frame 006. No library scans are included.</p>

無人工全文雙校、專家審定或準確率測量。字形以可編碼近似形式表達。影像與私人工作檔未附，未提供完整重跑流程。Independent AI readings may share errors. No expert certification, accuracy estimate or complete reproduction workflow is provided.

## 引用和訂正 · Citation and corrections

曲宸宇（Chen-Yu Chu，GitHub [poplolioi11](https://github.com/poplolioi11)）整理。Chu, Chen-Yu (2026). *《知足齋毉辯》（德本，擇善居摹刻，千葉大學附屬圖書館亥鼻分館，國書 300054999） / Chisokusai iben — Tokuhon’s Discourse on Medicine, a White-on-Black Facsimile*. v0.2.0. GitHub. https://github.com/poplolioi11/chiba-300054999-chisokusai-iben/releases/tag/v0.2.0

請透過 [GitHub Issues](https://github.com/poplolioi11/chiba-300054999-chisokusai-iben/issues) 提供版本、幅欄、現讀、建議讀法與原圖依據。Use the version URL and column ID to report a correction. See [rights](LICENSE.md).
