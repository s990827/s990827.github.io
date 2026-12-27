# 日常選物誌｜Everyday Select

繁體中文靜態生活選物網站，部署於 Cloudflare Pages，靜態原始檔保存在 GitHub repository 的 `daily-living-picks/` 子路徑。

## 本機預覽

網站沒有建置步驟或套件依賴，可由靜態伺服器提供本目錄以預覽根路徑連結。Google Fonts 用於字體呈現；首頁主視覺為情境圖片，選購文章另使用對應商品實圖，來源記錄於 `assets/products/SOURCES.md`。

## 網站檔案

- `index.html`：網站首頁、選物原則與分類入口
- `home-living.html`、`daily-essentials.html`、`slow-moments.html`：三篇繁體中文選購指南
- `affiliate-disclosure.html`：分潤揭露與編輯原則
- `privacy.html`：目前功能的隱私說明
- `styles.css`、`script.js`：響應式呈現與行動版導覽
- `sitemap.xml`：網站頁面清單
- `hero-lifestyle.png`：原創編輯主視覺

## SEO 與維護

每頁有獨立標題、描述、canonical 和 Open Graph 資訊；首頁使用 WebSite 結構化資料，指南使用 Article 結構化資料。選購文章列出具日期與條件限制的參考價；沒有即時價格、星等或庫存資料，不建立 Product、Offer 或 Review 評分結構化資料。

Cloudflare 上傳目錄為 `daily-living-picks/`，因此本目錄的 `robots.txt` 位於公開網站根目錄，允許搜尋引擎爬取並指向 sitemap。頁面 canonical 與 sitemap 採 Cloudflare 的無副檔名網址；三篇指南附有 BreadcrumbList，404.html 防止不存在的網址回傳首頁。可在 Google Search Console 提交 `https://daily-living-picks.pages.dev/sitemap.xml`。

含聯盟連結的文章在文末常見問題說明分潤關係，維持正常可讀的排版，並為連結加入 `rel="sponsored"`。商品規格、價格、庫存、優惠和通路條件應記錄查核日期並定期更新。蝦皮獎勵率、活動和可分潤品類可能變動，禁止將短期條件寫成固定承諾。

## 已加入的選購文章（2026-12-27）

新增10項選物總覽與樂扣、老媽拌麵、3M兩種包裝、風倍清共四篇筆記。五個商品按鈕使用經營者提供的酷澎短連結，加入sponsored標記，不嵌入廣告iframe。價格為有日期與條件限制的參考紀錄，不建Product/Offer/Review評分資料。分潤說明置於各篇文末FAQ並保持可讀，未新增分析追蹤器。

## 尚待取得的營運資料

已收到五個酷澎商品短連結：樂扣csf7Qv、老媽拌麵csf7Tq、3M180支csf70G、3M400支csf73M、風倍清csf6cm。其他商品與蝦皮的分潤連結尚未提供，不能自行拼接追蹤碼。未收到可用的實拍素材，不編造實測心得。

## 文章與圖片更新（2026-12-27）

- 重寫四篇商品文章與十項總覽：各篇分別回答攜帶與拆洗、每餐成本、盒裝與補充包、噴瓶相容版本等問題，減少重複模板段落。
- 加入五張真實商品圖、圖說與替代文字；3M兩種包裝並列，首頁與總覽加入縮圖。品牌料理圖明確註記為擺盤示意。
- 桌面與行動版頂端導覽移除分潤揭露入口；頁尾入口與文章末尾FAQ保持正常可讀。
- 分享圖片與Article結構化資料改用對應商品圖，未加入未經證實的實測或評分。

寫作參考為本次搜尋結果前列的選購／導購文章，不表示已驗證作者收入或固定搜尋名次。僅參考問題安排、比較方式與資訊節奏，不引用或移植其實測經驗：

- https://tw.my-best.com/114983
- https://all-in.tw/749/
- https://lexie.tw/hotnoodles/
- https://cpok.tw/7586
- https://tw.my-best.com/116362
- https://fgblog.fashionguide.com.tw/7849/posts/418492
