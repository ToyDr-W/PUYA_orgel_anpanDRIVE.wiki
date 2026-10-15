Welcome to the PUYA_orgel_anpanDRIVE wiki!

# 🧸 PUYAマイコン搭載 電子オルゴール基板 (anpanDRIVE)

安価なマイコン **PY32F002A** を使用し、高音質な音声再生とおもちゃ修理への応用を目指した電子オルゴールプロジェクトです。
本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。 

<p align="center">
<img width="30%" alt="260319_Driver (1)" src="https://github.com/user-attachments/assets/12a9d924-2967-4b76-b3e0-3d229ca70d1b" />
<img width="30%" alt="260412_DriverHandle (4)" src="https://github.com/user-attachments/assets/d385003d-e534-46a6-81f9-71ecbae70064" />
</p>

## 🛠️ プロジェクトの概要と特徴

* 16ピンの **PY32F002A** を採用し、内蔵フラッシュ容量を活かしておしゃべり音声を多数収録。
* 各種スイッチはポート節約のためマトリクス接続を採用。
* 電子オルゴール演奏と音声再生の同時鳴動（コンカレント再生）に対応。

- **直接ダウンロード**: [GitHub登録時、安定版 Source code (zip 16.1MB) ](https://github.com/ToyDr-W/CH32_MIMICRY_V006F8P6/archive/refs/tags/v1.0.0.zip)
- **開発プロジェクト**: `orgel1_4_anpanDRIVE_HANDLE\orgel_SW_F002A_16`
- **ワークスペース/プロジェクトファイル**: `PY32F002.wvproj`
<p align="center">
<a href="https://youtu.be/mQQ3cmyc7bE?si=VWwZcOPUMpR0IrBd"><img width="60%" alt="260412_DriverHandle (4)" src="https://github.com/user-attachments/assets/983585fb-b343-4eeb-98b3-796238c4788d" />
        <br>▶️ YouTubeで動作確認動画を再生する ↗
  </a>
 <br>
</p>

--------

## 📊 回路図・基板レイアウト・プロトタイプ
* **回路図・基板**: リポジトリ内の `Circuit_Schematic/` および `PCB_Layout/` フォルダを参照。
<p align="center">
<img width="60%" alt="orgel_SW_DRIVE_F002A_16_BTL" src="https://github.com/user-attachments/assets/92d9cb03-bed5-407a-852f-997d26c837c0" />
<br>
<img width="60%" alt="orgel_SW_DRIVE_F002A_16_BTL_pb" src="https://github.com/user-attachments/assets/f602cbab-bb38-49d5-92d0-29767d3a7b3f" />
<br>
<br>
👉 <a href="https://blog.canpan.info/charts/archive/506">代替基板とオリジナル回路との繋ぎ込みの手順 ↗</a>
<br>
<br>
</p>

* **事前検証**: 100均の「アメリカンパトロールカー」等を用いた仮組みテストで機能確認を徹底。
<p align="center">
  <a href="https://youtu.be/TzTDyeH1QvY?si=AUzYt9wIAXXPYaBJ"><img width="60%" alt="260330_PY_DRIVE_test (4)" src="https://github.com/user-attachments/assets/993ce7cd-1ff7-4cd5-abb4-3b8b26d7af3f" />
        <br>▶️ YouTubeで動作確認動画を再生する ↗
  </a>
 <br>
<br>
<img width="60%" alt="PY32_KIDSdriver_cost" src="https://github.com/user-attachments/assets/4d6734ed-94ab-4e9f-aea7-f51c063ea5f8" />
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
