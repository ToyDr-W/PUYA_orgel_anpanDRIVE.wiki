Welcome to the PUYA_orgel_anpanDRIVE wiki!

# 🧸 PUYAマイコン搭載 電子オルゴール基板 (anpanDRIVE)

安価なマイコン **PY32F002A** を使用し、高音質な音声再生とおもちゃ修理への応用を目指した電子オルゴールプロジェクトです。
本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。 


## 🛠️ プロジェクトの概要と特徴

* **orgel_SW_F002A_16**: 16ピンの **PY32F002A** を採用し、内蔵フラッシュ容量を活かしておしゃべり音声を多数収録。
* **高音質と省エネ**: SYSCLK 48MHzなどの優れた設計を継承し、非稼働時は **Sleepモード**（消費電流4μA）で省電力化。

## 🛠️ 仕様・動作パラメーター
* 各種スイッチはポート節約のためマトリクス接続を採用。
* 電子オルゴール演奏と音声再生の同時鳴動（コンカレント再生）に対応。

-----

## 📊 回路図・基板レイアウト・プロトタイプ
* **回路図・基板**: リポジトリ内の `Circuit_Schematic/` および `PCB_Layout/` フォルダを参照。
<p align="center">
<img width="60%" alt="orgel_SW_DRIVE_F002A_16_BTL" src="https://github.com/user-attachments/assets/92d9cb03-bed5-407a-852f-997d26c837c0" />
<br>
<img width="60%" alt="orgel_SW_DRIVE_F002A_16_BTL_pb" src="https://github.com/user-attachments/assets/f602cbab-bb38-49d5-92d0-29767d3a7b3f" />
</p>

* **事前検証**: 100均の「アメリカンパトロールカー」等を用いた仮組みテストで機能確認を徹底。
<p align="center">
<img width="45%" alt="260330_PY_DRIVE_test (1)" src="https://github.com/user-attachments/assets/11dc0aea-4926-48d4-b4f3-a727c1e65790" />
<br>
  <a href="https://github.com/user-attachments/files/33513899/PY32_KIDSdriver_cost.pdf"><img width="60%" alt="PY32_KIDSdriver_cost" src="https://github.com/user-attachments/assets/531f01be-ed23-4edf-83a4-292e64dad820" /></a>
  <br>
  <a href="https://youtu.be/TzTDyeH1QvY?si=AUzYt9wIAXXPYaBJ"><img width="45%" alt="260330_PY_DRIVE_test (4)" src="https://github.com/user-attachments/assets/993ce7cd-1ff7-4cd5-abb4-3b8b26d7af3f" />
  <br>
       <br>▶️ YouTubeで動作確認動画を再生する
  </a>
</p>

---

## 🔄 改訂履歴 (Change Log)

<details>
<summary>クリックして詳細を展開 / Click to view details</summary>

### 📄 更新情報
- **2026/10/16*: 初版リリース。（GitHub開始時、安定版）

</details>

---

## 📄 参考文献・リンク
*※外部サイトは Ctrl（MacはCmd）キーを押しながらクリックすると別タブで開けます。*

- **開発者ブログ**: [キッズドライバー「アガツマ」ハンドルの修理（マイコン換装） - 名張市つつじが丘おもちゃ病院 ↗](https://tutujith.blog.fc2.com/blog-entry-988.html)
- **解説ブログ**: [おもちゃ修理「電子カルテ」（ToyDr.わたなべ個人ブログ） ↗](https://blog.canpan.info/charts/archive/505)
- **開発環境・基板設計ツール**: Keil MDK uVision5 / Fritzing Version 0.9.4 

---
