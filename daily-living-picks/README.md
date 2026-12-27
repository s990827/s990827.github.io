# 日常選物誌｜Everyday Select

繁體中文靜態生活選物網站，部署於 Cloudflare Pages，靜態原始檔保存在 GitHub repository 的 `daily-living-picks/` 子路徑。

## 本機預覽

直接用瀏覽器開啟 `index.html`。網站沒有建置步驟或套件依賴。Google Fonts 用於字體呈現，圖片為網站主視覺，不代表任何實際販售商品。

## 網站檔案

- `index.html`：網站首頁、選物原則與分類入口
- `home-living.html`、`daily-essentials.html`、`slow-moments.html`：三篇繁體中文選購指南
- `affiliate-disclosure.html`：分潤揭露與編輯原則
- `privacy.html`：目前功能的隱私說明
- `styles.css`、`script.js`：響應式呈現與行動版導覽
- `sitemap.xml`：網站頁面清單
- `hero-lifestyle.png`：原創編輯主視覺

## SEO 與維護

每頁有獨立標題、描述、canonical 和 Open Graph 資訊；首頁使用 WebSite 結構化資料，指南使用 Article 結構化資料。沒有商品價格、評分、庫存或 Product schema，直到有可查證的商品來源為止。

Cloudflare 上傳目錄為 `daily-living-picks/`，因此本目錄的 `robots.txt` 位於公開網站根目錄，允許搜尋引擎爬取並指向 sitemap。頁面 canonical 與 sitemap 採 Cloudflare 的無副檔名網址；三篇指南附有 BreadcrumbList，404.html 防止不存在的網址回傳首頁。可在 Google Search Console 提交 `https://daily-living-picks.pages.dev/sitemap.xml`。

新增任何聯盟連結時，需在推薦附近標示分潤關係，並為連結加入 `rel="sponsored"`。商品規格、價格、庫存、優惠和通路條件應記錄查核日期並定期更新。蝦皮獎勵率、活動和可分潤品類可能變動，禁止將短期條件寫成固定承諾。

## 尚待取得的營運資料

目前沒有酷澎／蝦皮的個人推廣連結、已核准帳戶資訊、實際商品候選清單或可使用的商品圖片。公開商品推薦和轉換 CTA 應在取得這些資料後再加入，避免無效連結與未查證商品資訊。
