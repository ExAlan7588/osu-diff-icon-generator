[English](README.md) | **繁體中文**

# osu! 難度圖示產生器

**[開啟產生器 →](https://exalan7588.github.io/osu-diff-icon-generator/)**

單一 HTML 檔、可離線使用的網頁工具，能為四種模式（osu!、osu!taiko、osu!catch、osu!mania）產生 osu! 難度圖示。圖形採用官方 osu-web 向量字形，顏色採用官方星等漸層公式，並包含灰色 `NA`（無難度）圖示。

![預覽](docs/screenshot-zh.png)

## 功能

- **四種遊戲模式** — osu!、osu!taiko、osu!catch、osu!mania。
- **三種來源** — 星等（自製漸層）、等第（官方 wiki 圖示）或 **hiderikzki 圖示**（預先繪製、已託管的 16／32 px 圖示，0.1★ 步進）。
- **來源：星等** — 直接輸入星數（0.00–9.00+）、拖動滑桿，或**在光譜條上點擊／拖曳**。顏色依 osu-web `getDiffColour()`；`< 0.1★` 顯示灰色 `#AAAAAA` NA 圖示，`≥ 9★` 為黑色 `#000000`。下載的 PNG 若要在論壇使用需自行上傳圖床。
- **來源：等第** — Easy / Normal / Hard / Insane / Expert / Expert+ / NA，一鍵選取；連結使用官方 16×16 wiki PNG。
- **來源：hiderikzki 圖示** — 0.1–9.0 以 0.1★ 為步進，來自 [hiderikzki/osu-difficulty-icons](https://github.com/hiderikzki/osu-difficulty-icons)（GPL-3.0），提供 16 px 或 32 px（`@2x`）。圖示直接從他們的 GitHub 熱連結，複製的 BBCode／網址免圖床即可貼論壇。（沒有灰色 NA；需要 NA 請切到「等第」來源。）
- **自訂顏色覆蓋** — 任意 HEX 顏色（僅自製來源）。
- **輸出** — 16 / 32 / 64 / 128 / 256 / 512 px 透明 PNG（hiderikzki 來源：16 / 32 px），或一次下載全部七個等第的 ZIP（自製來源）。
- **論壇輔助** — 複製 BBCode 或圖片網址：等第／NA 使用官方 wiki 連結，hiderikzki 來源使用其 raw GitHub 連結；自製星等漸層圖示沒有官方連結。
- **雙語介面** — 繁體中文／English 切換，設定存在 `localStorage`。
- **零依賴** — 不需建置、不追蹤；自製來源可離線使用，hiderikzki 來源僅向 GitHub 讀取圖示。

## 使用方式

- **線上使用：**<https://exalan7588.github.io/osu-diff-icon-generator/>
- **離線使用：**下載 [`index.html`](index.html) 後用瀏覽器開啟（雙擊即可）。
- **貼到 osu! 論壇：**等第／NA 圖示與 hiderikzki 來源可直接複製 BBCode／網址；由「星等」來源產生的圖示需先上傳圖床（或改用 hiderikzki 來源取得已託管的星等漸層圖示）。

## 等第顏色與區間

| 等第 | 顏色 | 星數區間 |
| --- | --- | --- |
| Easy | `#4EBFFF` | 0.0 – 1.99★ |
| Normal | `#66FF91` | 2.0 – 2.69★ |
| Hard | `#F7E85D` | 2.7 – 3.99★ |
| Insane | `#FF7E68` | 4.0 – 5.29★ |
| Expert | `#FE3C71` | 5.3 – 6.49★ |
| Expert+ | `#6662DD` | 6.5★ 以上 |
| NA（無難度） | `#AAAAAA` | `< 0.1★`（以及未評定地圖） |

星等顏色依 osu-web `getDiffColour()`：domain `[0.1, 1.25, 2, 2.5, 3.3, 4.2, 4.9, 5.8, 6.7, 7.7, 9]`、色停點 `#4290FB`、`#4FC0FF`、`#4FFFD5`、`#7CFF4F`、`#F6F05C`、`#FF8068`、`#FF4E6F`、`#C645B8`、`#6563DE`、`#18158E`、`#000000`，以 gamma 2.2 在 RGB 空間內插。`< 0.1★` → `#AAAAAA`、`≥ 9★` → `#000000`。

## 部署到 GitHub Pages

本倉庫直接從 `main` 分支根目錄發佈，入口為 `index.html`。

若要在其他 fork 上重新啟用：**Settings → Pages → Build and deployment** → Source 選 **Deploy from a branch** → Branch **`main`** / **`/ (root)`**。

## 來源

- [beatmap-helper.ts](https://github.com/ppy/osu-web/blob/master/resources/js/utils/beatmap-helper.ts) — `getDiffColour()` 公式（osu-web）
- [extra.svg](https://github.com/ppy/osu-web/blob/master/resources/fonts/extra/extra.svg) — `mode-osu`、`mode-taiko`、`mode-ctb`、`mode-mania` 向量字形（osu-web）
- [spectrum.svg](https://github.com/ppy/osu-wiki/blob/master/wiki/shared/star-rating/spectrum.svg) — 星等光譜參考（osu! wiki）
- [wiki diff PNG](https://github.com/ppy/osu-wiki/tree/master/wiki/shared/diff) — 官方 16×16 等第圖示（osu! wiki）
- [osu-resources](https://github.com/ppy/osu-resources) — osu! 美術素材
- [hiderikzki/osu-difficulty-icons](https://github.com/hiderikzki/osu-difficulty-icons) — 可選的 hiderikzki 來源預製星等漸層圖示（從 GitHub 熱連結，GPL-3.0）

## AI 開發聲明

本專案在 AI 協助下開發：程式碼、圖示繪製、顏色換算邏輯、介面文字與 README 主要由 AI 程式代理起草，並由倉庫擁有者檢視後發佈。

## 授權

- 本倉庫**原創程式碼**（`index.html` 中的介面、canvas 繪製與輸出邏輯）採用 [MIT License](LICENSE)。
- **內嵌的第三方素材不屬於 MIT：**
  - osu! 圖示字形（`mode-*`）來自 [ppy/osu-web](https://github.com/ppy/osu-web) — AGPL-3.0-or-later。
  - 等第顏色、星等色表／光譜與官方 16×16 圖示來自 [osu! wiki](https://github.com/ppy/osu-wiki) 與 [ppy/osu-resources](https://github.com/ppy/osu-resources) — [CC BY-NC 4.0](https://creativecommons.org/licenses/by-nc/4.0/)，需標示來源、非商業使用。
  - hiderikzki 圖示未包含在本倉庫中；頁面僅在執行時連結／讀取 [hiderikzki/osu-difficulty-icons](https://github.com/hiderikzki/osu-difficulty-icons)（GPL-3.0）。
- osu! 為 ppy Pty Ltd 的商標；本工具為粉絲製作，與 ppy 無關亦未經背書。
