# heaven-sentinel

這是一個輕量靜態狀態哨兵頁面，每 60 秒探測自己站點的可用狀態並顯示標籤。

## License

MIT License — 詳見 [LICENSE](LICENSE)。

## Usage

將 `index.html` 部署到任意靜態托管服務即可使用。部署前，請修改 `index.html` 中 `<script>` 裡的 `targets` 數組，改為自己要監測的站點；頁面會每 60 秒自動探測一次並更新狀態。
