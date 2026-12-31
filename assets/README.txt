抽換圖片說明
==============
分享卡六捲卡帶圖（直接覆蓋同名檔案即可，建議方形圖）：
  cassette-best-hits.jpg   精選
  cassette-unplugged.jpg   不插電
  cassette-live.jpg        現場
  cassette-concept.jpg     概念
  cassette-remix.jpg       混音
  cassette-soundtrack.jpg  原聲

首頁機器圖：
  把圖片放進這個 assets 資料夾（例如 machine.png / machine.gif / machine.mp4，約正方形；影片會自動靜音循環播放），
  再打開 index.html，搜尋 MACHINE_IMG，把路徑填進去：
  var MACHINE_IMG="assets/machine.png";
  留空則使用原本的線條機器動畫。

上傳 GitHub 時，先解壓縮，再把 index.html 和 assets 資料夾直接放在 repo 根目錄、維持同層，不要多包一層資料夾，這樣 GitHub Pages 首頁才會直接開到網站。

首頁機器兩段式影片（組合動畫 + 循環動畫）：
  把兩段影片放進 assets（例如 machine-intro.mp4、machine-loop.mp4），
  打開 index.html 搜尋 MACHINE_INTRO，填入：
  var MACHINE_INTRO="assets/machine-intro.mp4";
  var MACHINE_LOOP="assets/machine-loop.mp4";
  第一段播完才會慢慢跳文字，並自動銜接第二段循環。
  建議兩段同尺寸、同背景，第二段第一幀接第一段最後一幀，銜接最順。

分享卡整張模板模式（黑白線稿套色）：
  準備六張 1080x1920 黑線＋透明底 PNG，檔名：
  card-best-hits.png（精選）card-unplugged.png（不插電）card-live.png（現場）
  card-concept.png（概念）card-remix.png（混音）card-soundtrack.png（原聲）
  放進 assets 後，打開 index.html 搜尋 USE_CARD_TEMPLATE 改成 true。
  線條會自動套上測驗者第七題選的顏色，名字由程式疊在卡面上，
  名字位置可在 CARD_NAME_X / CARD_NAME_Y / CARD_NAME_SIZE 調整。
