Welcome to the PUYA_orgel_anpanDRIVE wiki!

# 🧸 PUYAマイコン搭載 電子オルゴール基板 (anpanDRIVE)

安価なマイコン **PY32F002A** を使用し、高音質な音声再生とおもちゃ修理への応用を目指した電子オルゴールプロジェクトです。
本プロジェクトは、名張市つつじが丘おもちゃ病院 院長Dr.大泉さま をはじめとする先達の修理事例やノウハウをリサーチし、その成果を共有・発展させる精神に基づき、糸魚川で活動する私（おもちゃクリニックゆりかご 代表ToyDr.わたなべ）の責任で公開しています。 

<p align="center">
<img width="60%" alt="260319_Driver (1)" src="https://github.com/user-attachments/assets/12a9d924-2967-4b76-b3e0-3d229ca70d1b" />
</p>

## 🛠️ プロジェクトの概要と特徴

> 💬 **オリジナル [開発元のブログ ↗](https://tutujith.blog.fc2.com/blog-entry-91.html) から引用**  
> 「おもちゃに使われているＩＣやマイコンが壊れている場合は修理を諦めてしまうことが多いと思うが、つつじが丘おもちゃ病院ではＰＩＣ、ＡＶＲ、ＳＴＭ３２、Ｒ８Ｃ、ＣＨ３２Ｖ等の廉価な１チップマイコンを使って、その代替品を作っている。」

* 16ピンの **PY32F002A** を採用し、内蔵フラッシュ容量を活かしておしゃべり音声を多数収録。
* 各種スイッチはポート節約のためマトリクス接続を採用。
* 電子オルゴール演奏と音声再生の同時鳴動（コンカレント再生）に対応。

- **直接ダウンロード**: [GitHub登録時、安定版 Source code (zip 16.1MB) ](https://github.com/ToyDr-W/CH32_MIMICRY_V006F8P6/archive/refs/tags/v1.0.0.zip)
- **開発プロジェクト**: `orgel1_4_anpanDRIVE_HANDLE\orgel_SW_F002A_16`
- **ワークスペース/プロジェクトファイル**: `PY32F002.wvproj`
<p align="center">
<a href="https://youtu.be/mQQ3cmyc7bE?si=VWwZcOPUMpR0IrBd"><img width="60%" alt="260412_DriverHandle (4)" src="https://github.com/user-attachments/assets/d385003d-e534-46a6-81f9-71ecbae70064" />
        <br>▶️ YouTubeで動作確認動画を再生する ↗
  </a>
 <br>
</p>

---

## 📂 リポジトリの構成

本リポジトリには、開発元である `orgel1_4` パッケージをベースとした以下のプログラムおよび設計データが格納されています。

| フォルダ・ファイル名 | 内容 |
| :--- | :--- |
| `orgel1_4_anpanDRIVE_HANDLE/` | マイコン用のソースコード / ファームウェア |
| `Circuit_Schematic/` | 電子回路図データ |
| `PCB_Layout/` | 基板レイアウト（ユニバーサル基板） |
| `image/` | プロジェクトに関する画像・写真素材 |

---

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
---
# 🧸 PUYA MCU-Powered Electronic Music Box Board (anpanDRIVE)

This is an electronic music box project aimed at achieving high-quality audio playback and practical application in toy repairs using the affordable PY32F002A microcontroller.
Based on research into the repair case studies and expertise shared by pioneers—most notably Dr. Oizumi, the Director of the Nabari-shi Tsutsujigaoka Toy Hospital—this project is published under the responsibility of myself (ToyDr. Watanabe, Representative of Toy Clinic Cradle based in Itoigawa), with the spirit of sharing and further developing these achievements.

## 🛠 Project Overview & Features

* Utilizes the 16-pin PY32F002A, leveraging its built-in flash memory capacity to include a wide variety of voice and speech clips.
* Employs a matrix connection style for various switches to minimize I/O port usage.
* Supports concurrent playback, allowing the electronic music box melody and built-in audio effects to play simultaneously.

* Direct Download: Stable Version Source Code (zip 16.1MB) available upon GitHub registration
* Development Project: orgel[1](https://github.com/ToyDr-W/PUYA_orgel_anpanDRIVE/wiki#:~:text=%E7%9B%B4%E6%8E%A5%E3%83%80%E3%82%A6%E3%83%B3%E3%83%AD%E3%83%BC%E3%83%89:%20GitHub%E7%99%BB%E9%8C%B2%E6%99%82%E3%80%81%E5%AE%89%E5%AE%9A%E7%89%88%20Source%20code%20(zip%2016.1MB)_4_anpanDRIVE_HANDLE\orgel_SW_F002A_16
* Workspace/Project File: PY32F002.wvproj

▶ [Watch the operation test video on YouTube ↗](https://youtu.be/mQQ3cmyc7bE?si=VWwZcOPUMpR0IrBd)

## 📊 Circuit Schematics, Board Layout & Prototypes

* Schematics & Boards: Please refer to the Circuit_Schematic/ and PCB_Layout/ folders within the repository.

👉 [Wiring procedures connecting the alternative board to the original circuit ↗](https://blog.canpan.info/charts/archive/506)

* Pre-verification: Thorough functionality checks were conducted through temporary assembly tests using 100-yen shop toys like the "American Patrol Car".

▶ <a href="https://youtu.be/TzTDyeH1QvY?si=AUzYt9wIAXXPYaBJ">Watch the operation test video on YouTube ↗</a>

## 🔄 Change Log

### 📄 Update Information

* 2026/10/16: Initial release (Stable version at GitHub launch).

## 📄 References & Links

※ External sites can be opened in a new tab by holding down the Ctrl key (Cmd key on Mac) while clicking.
* Developer's Blog: [Repairing the Kids' Driver "Agatsuma" Steering Wheel (Microcontroller Replacement) - Nabari city Tsutsujigaoka Toy Hospital ↗](https://tutujith.blog.fc2.com/blog-entry-988.html)
* Explanatory Blog: [Toy Repair "Electronic Medical Records" (ToyDr. Watanabe's Personal Blog) ↗](https://blog.canpan.info/charts/archive/505)
* Development Environments & PCB Design Tools: Keil MDK uVision5 / Fritzing Version 0.9.4