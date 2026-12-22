# 貝斯／吉他指板練習

在瀏覽器裡練習記住貝斯和吉他指板音名的小遊戲。可以點指板作答，也可以開麥克風，直接用真的琴彈出答案。

**[開始玩](https://tingyuhuang.github.io/bass-fretboard-trainer/)**，免安裝，電腦和手機都能用。

*A browser game for memorising the notes on a bass or guitar neck. Tap the fretboard, or play the answer on a real instrument through your microphone. The interface is in Traditional Chinese.*

![主畫面：選玩法、樂器、調弦和練習範圍](docs/home.jpg)

## 玩法

| 玩法 | 內容 |
|---|---|
| 找位置 | 給你弦和音名，找出在哪一格。同一條弦上有兩個以上同名音時，題目會註明低音、中音或高音。可以點指板，或用麥克風彈琴作答 |
| 認音名 | 指板亮一格，說出是什麼音。可以用鍵盤 `C D E F G A B` 作答，升記號加 `Shift` |
| 找齊同音 | 把範圍內的同一個音全部找出來 |
| 看指板 | 不計分，看所有音名，或看自己各位置的正確性和反應時間 |

- 同一輪不重複出題。「找位置」和「認音名」會優先出常錯、答得慢的位置。60 秒和不限題數時，全部出過一遍後才會重來。
- 每輪結束有成績結算，可以只練答錯的題目。中途離開也會結算，標示為未完成，不列入最佳成績。
- 結算畫面可以下載成績圖，或直接分享到其他 App。瀏覽器不支援分享時，會改為複製成績文字和連結。
- 主畫面的指板可以直接點，查任何一格的音名。按住沿著弦拖動可以滑音。

<img src="docs/phone.jpg" alt="手機上的認音名玩法" width="280">

## 選項

- **樂器**：4、5、6 弦貝斯，6、7 弦吉他
- **琴格**：用拉桿選 0–24 格之間的任意範圍（至少 3 格），也可以只練某幾條弦
- **音**：只練自然音，或包含升降音（♯、♭ 或混合寫法）
- **一輪**：5 題、10 題、20 題、60 秒或不限
- **琴身顏色**：紅、夕陽漸層、黑、奶油白、金屬藍、衝浪綠、原木
- **指板外觀**：玫瑰木、楓木或黑檀木；記號可選圓點、方塊，或不顯示

### 調弦

| 樂器 | 調弦 |
|---|---|
| 6 弦吉他 | 標準、降半音、降全音、Drop D、Drop C、DADGAD、Open G、Open D、Open E |
| 7 弦吉他 | 標準（BEADGBE）、降半音、降全音、Drop A、Drop G |
| 4 弦貝斯 | 標準、降半音、降全音、Drop D、Drop C、BEAD |
| 5 弦貝斯 | 標準、降半音、降全音、Drop A、高音 C（EADGC） |
| 6 弦貝斯 | 標準、降半音、降全音 |

![看指板：標準調弦的吉他](docs/guitar.jpg)

## 用真的琴作答

1. 選「找位置」，把「作答方式」改成「彈 Bass（麥克風）」或「彈吉他（麥克風）」。
2. 開始遊戲，允許瀏覽器使用麥克風。
3. 照題目彈出單音。每次只彈一個音，並先把琴調準。

接錄音介面會比用麥克風收音穩定，可以在遊戲畫面選輸入裝置。收不到音或太容易誤判時，調整「靈敏度」。

程式只聽得出音高，分不出你彈的是哪一條弦。在別條弦上彈出同一個音高，也會算對。

音高辨識目前只用合成音測試過。用真的琴遇到問題，歡迎開 [issue](https://github.com/TingyuHuang/bass-fretboard-trainer/issues)。

## 隱私

- 麥克風的聲音只在瀏覽器裡即時分析，不錄音，也不上傳。
- 成績圖在瀏覽器裡產生。按下分享之前，不會傳給任何人。
- 設定、練習紀錄和最佳成績存在瀏覽器的 `localStorage`，不會跨裝置同步。清除瀏覽器資料時會一併消失。
- 字型從 Google Fonts 載入。

## 在本機執行

整個遊戲就是一個 `index.html`，沒有相依套件，也不需要建置。

```bash
git clone https://github.com/TingyuHuang/bass-fretboard-trainer.git
cd bass-fretboard-trainer
python3 -m http.server 8000
```

打開 <http://localhost:8000>。瀏覽器只在 `localhost` 或 HTTPS 網頁上開放麥克風。

## 技術

- 原生 HTML、CSS 和 JavaScript
- 音高辨識：Web Audio API 加 [YIN 演算法](https://doi.org/10.1121/1.1458024)
- 撥弦音色：泛音疊加合成，貝斯和吉他各一套，不使用音檔
- 推到 `main` 後由 GitHub Pages 部署

## 授權

[MIT](LICENSE)
