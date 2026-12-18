<!--
  手順書テンプレート(全ボード共通)
  - このファイルをコピーして、ボードごとのフォルダに保存してから書き始める。
  - 章の番号と名前は変えない。該当しない章は消さずに「本ボードでは作成しない(理由:〜)」と書く。
  - ボード独自の内容は、第9章以降に追加章として書く。
  - このコメントはプレビューには表示されない。消さずに残してよい。
-->

# 【ESP32_WROOM_32E】開発手順書

| 項目 | 内容 |
|---|---|
| 対象ボード | ESP32_WROOM_32E |
| 開発言語 | C言語 |
| IDE・ツール | VSCode ver1.146.0 |
| | ESP-IDF Extension ver2.3.0 | 
| | ESP-IDF Installation Maneger ver0.21.1 |
| | CP210x Windows Drivers ver6.7.6 |
| SDK・ライブラリ | ESP-IDF ver6.1 |
| 開発PCのOS | Windows 11 26H2 |
| 最終検証日 | 2026/12/03 |

## 改版履歴

| 版 | 日付 | 担当者 | 内容 |
|---|---|---|---|
| 0.1 | 2026/11/13 | 奥村幸之丞 | 新規作成 |
| 0.2 | 2026/11/20 | 奥村幸之丞 | 第0章を追加 |
| 0.3 | 2026/11/24 | 永山善規 | 第5章を追加 |
| 0.4 | 2026/11/24 | 奥村幸之丞 | 第1章を追加 |
| 0.5 | 2026/11/25 | 永山善規 | 第3章を追加 |
| 0.6 | 2026/11/25 | 永山善規 | 第7章を追加 |
| 0.7 | 2026/11/25 | 永山善規 | 第8章を追加 |
| 0.8 | 2026/11/26 | 奥村幸之丞 | 第2章を追加 |
| 0.9 | 2026/11/26 | 奥村幸之丞 | 第4章を追加、第5章を修正 |
| 0.10 | 2026/11/30 | 奥村幸之丞 | 全体の体裁修正 |
| 0.11 | 2026/11/30 | 奥村幸之丞, 永山善規 | 第0,1,2,3,4章を修正 |
| 0.12 | 2026/12/02 | 永山善規 | 第0,1,2章を修正 |
| 0.13 | 2026/12/03 | 永山善規 | 第3,5章を修正 |
| 0.14 | 2026/12/03 | 奥村幸之丞, 永山善規 | 第3,5章を修正 |
| 1.0 | 2026/12/04 | 奥村幸之丞 | 初版作成 |
| 1.1 | 2026/12/18 | 永山善規 | 第0,1,2,5章を修正(フィードバック) |
---

## 0. 概要

### 0.1 この手順書でできること
<!-- 読者がこの手順書を最後まで進めると何ができるようになるかを書く -->
本手順書は、ESP32-WROOM-32Eを用いた組み込み開発を行う研修生向けに作成しており、次ができることを目的としている。
- ESP32-WROOM-32Eの接続方法とプロジェクト作成
- ESP32-WROOM-32Eを用いたプログラムの動作の確認

> 注意: ESP32-WROOM-32Eを用いた組み込み開発で不明点があった場合、本手順書の[トラブルシューティング](#7-トラブルシューティング)を参照する。

### 0.2 必要な機材
必要な機材を次の表に示す。

| 品名 | 数量 | 備考 |
|---|---|---|
| ESP32-DevKitC V4 (ESP32-WROOM-32E) | 1台 | 開発するマイコン本体 ブレッドボード上に配線済み |
| USBケーブル (micro-B、データ通信対応) | 1本 | 給電・書込み・モニタ用 |
| ブレッドボード | 1式 | LED・ボタンの配線をする |
| LED・抵抗 (330Ω 程度) | 1組 | 題材1・2・4・5・6で使用 ブレッドボード上に配線済み |
| タクトスイッチ | 1個 | 題材2・3・5・6で使用 ブレッドボード上に配線済み |
<!--| ESP-PROG (JTAGデバッガ) | 1セット | デバッグ用 | -->
<!-- |ジャンパワイヤ | 1式 | JTAGの配線 | -->

### 0.3 前提知識・事前準備
<!-- 既存の Git/GitHub 運用・Redmine 運用を参考に、前提とする知識と準備を書く -->
#### 開発の前提条件
開発にあたって次に示す内容を確認しておくこと。
- 開発は[技術資料](http://hst-saba:3000/675802efc7569e701fb1c2ee)に記載された手順に沿って進める。  
- ツールやドライバのバージョンはメンバー間で統一する。 (本手順書に記載のバージョンと一致させる必要はない)

#### 開発対象マイコンの概要
ESP32-WROOM-32Eとは
Espressif Systems社のWi-Fi・Bluetooth通信機能を内蔵したIoT向けマイコンモジュールである。  
デュアルコアCPUを搭載しており、GPIOやUART、SPI、I2Cなどの豊富な周辺機能を利用できる。  
FreeRTOSを利用したマルチタスク処理に対応しており、センサー制御や無線通信など、さまざまな組み込みシステムの開発に使用される。  

#### 用語解説
- マイコン  
マイコン(Microcontroller Unit, MCU) とは、CPU・メモリ・入出力(I/O)などを1つのICに集積した小型コンピュータのこと。  
家電や自動車などの電子機器を制御するために使われる。  

- GPIO  
GPIO(General Purpose Input/Output) とは、汎用的に使用できる入出力ポートのこと。  
センサの値やスイッチのオンオフを入力信号として伝えたり、LEDを光らせる出力信号を伝えたりすることができる。  
プログラム上でピンの番号を指定して利用する。

- UART  
UART(Universal Asynchronous Receiver/Transmitter) とは、データを1ビットずつ順番に送受信するシリアル通信方式のこと。  
マイコンとPCや他の電子機器との間で、データの送受信に使用される。  
ESP32では、プログラムの書き込みやログの確認などに利用される。  

- JTAG  
JTAG(Joint Test Action Group) とは、マイコンなどの内部状態を確認したり、プログラムのデバッグを行ったりするためのインターフェース規格のこと。  
ブレークポイントの設定やステップ実行、変数の確認などに使用される。  
ESP32では、専用のJTAGデバッガ(例：ESP-PROG)を接続することで、プログラムの実行状態を確認できる。  

---

## 1. 開発環境構築

### 1.1 ツールのインストール
本節ではVSCode、ESP-IDF拡張機能、ESP-IDF本体のインストール手順を示す。<br>
また、インストールするツールの概要は次に示す。<br>
- VSCode  
VSCode(Visual Studio Code) は、Microsoftが提供する無料のコードエディタである。  
このエディタを用いて、プログラムの作成、編集、実行を効率化できる。  

- ESP-IDF拡張機能  
ESP-IDF拡張機能(ESP-IDF Extension) は、VSCodeでESP32などのESP-IDF対応デバイスの開発を容易にするためのツールである。  
VSCode内でESP-IDFのSDKを簡単にセットアップし、プロジェクトを作成することができる。  

- ESP-IDF本体  
ESP-IDF(Espressif IoT Development Framework) は、ESP32向けの開発フレームワークである。  
ESP32シリーズのマイコンを使った開発を統一的に行える環境を提供している。  

#### 1.1.1 VSCode インストール手順
本項ではVSCodeのインストール手順を示す。<br>
1. VSCode公式の[ダウンロードページ](https://code.visualstudio.com/download)へアクセスし、Windows向けインストーラをダウンロードする。<br>
<img src="./images/E1_vscode_download.png" width="500" height="" alt="VSCodeインストーラ_ダウンロード手順"><br><br>

1. ダウンロードしたインストーラ(例：VSCodeUserSetup-x64-1.147.exe) を実行する。<br>
1. 「同意する」にチェックを入れて「次へ」を押下する。<br>
<img src="./images/E1_vscode_install.png" width="500" height="" alt="VSCode_インストール手順1"><br><br>

1. インストール先を指定して「次へ」を押下する。<br>
<img src="./images/E1_vscode_install2.png" width="500" height="" alt="VSCode_インストール手順2"><br><br>

1. 「次へ」を押下する。<br>
<img src="./images/E1_vscode_install3.png" width="500" height="" alt="VSCode_インストール手順3"><br><br>

1. 「次へ」を押下する。<br>
<img src="./images/E1_vscode_install4.png" width="500" height="" alt="VSCode_インストール手順4"><br><br>

1. 「次へ」を押下する。<br>
<img src="./images/E1_vscode_install5.png" width="500" height="" alt="VSCode_インストール手順5"><br><br>

1. 「インストール」を押下する。<br>
<img src="./images/E1_vscode_install6.png" width="500" height="" alt="VSCode_インストール手順6"><br><br>

    > 確認: 「完了」の画面が出れば成功<br>
<img src="./images/E1_vscode_install7.png" width="500" height="" alt="VSCode_インストール手順7"><br>

#### 1.1.2 ESP-IDF Extension インストール手順
本項ではVSCodeの拡張機能であるESP-IDF Extensionのインストール手順を示す。<br>
1. 画像の赤枠で示した箇所を押下してVSCodeの拡張機能を開く。<br>
<img src="./images/E1_ESP-IDFextension_install_2.png" width="500" height="" alt="ESP-IDF_Extension_インストール手順1"><br><br>

1. 画像の赤枠で示したウィンドウにESP-IDFと入力し検索する。<br>
<img src="./images/E1_ESP-IDFextension_install2.png" width="500" height="" alt="ESP-IDF_Extension_インストール手順2"><br><br>

1. Installボタンを押下してインストールする。<br>
<img src="./images/E1_ESP-IDFextension_install3.png" width="500" height="" alt="ESP-IDF_Extension_インストール手順3"><br><br>

    > 確認: 赤枠で示したアイコンが表示されればインストール成功<br>
<img src="./images/E1_ESP-IDFextension_install4.png" width="500" height="" alt="ESP-IDF_Extension_インストール手順4"><br><br>

#### 1.1.3 ESP-IDF 本体インストール手順
本項ではESP-IDFのインストレーションマネージャーのダウンロードからESP-IDF本体のインストールまでの手順を示す。<br>
1. Espressifの[公式ダウンロードページ](https://dl.espressif.com/dl/eim/)にアクセスする。<br>

1. 画像の赤枠で示したDownloadボタンを押下して`eim-gui-windows-x64.exe`(ESP-IDF Installation Maneger) をダウンロードする。<br>
<img src="./images/E1_ESP-eim_download.png" width="500" height="" alt="EIM_download手順"><br><br>

1. `eim-gui-windows-x64.exe`(ESP-IDF Installation Maneger) を実行する。<br>

1. Start Installationを押下する。<br>
<img src="./images/E1_ESP-IDF_install1.png" width="500" height="" alt="Start_Installation"><br><br>

1. Start Easy Installationを押下する。<br>
<img src="./images/E1_ESP-IDF_install2.png" width="500" height="" alt="Easy_Installation"><br><br>

1. インストールするESP-IDFのバージョン(例：V6.1.1) を選択する。<br>
    > 注意: インストールするバージョンにより、画像と実際のファイル容量が異なる場合もあるが問題ない。
<img src="./images/E1_ESP-IDF_install3.png" width="500" height="" alt="Version_select"><br><br>

1. Start Installationを押下する。<br>
<img src="./images/E1_ESP-IDF_install4.png" width="500" height="" alt="Start_Installation2"><br><br>

1. インストールを待つ。(15分～30分程度)<br>
<img src="./images/E1_ESP-IDF_install5.png" width="500" height="" alt="Wait_Installation"><br><br>

    > 確認: インストール完了画面が出れば成功<br>
    > 注意: インストール失敗画面が出た場合、インストールするESP-IDFのバージョンを一つ下げて、再度インストールする。<br>
<img src="./images/E1_ESP-IDF_install6.png" width="500" height="" alt="Complete_Installation"><br>

### 1.2 ドライバのインストール
本節では、CP210x Windows Driversのインストール手順を示す。<br>
また、インストールするドライバの概要は次に示す。<br>
- CP210x Windows Drivers  
CP210x Windows Driversは、USB接続のCP210xシリーズデバイスを仮想COMポートとしてPCで使用するドライバである。  
CP210xシリーズは、USB と UART でシリアル通信を行えるようにするデバイスである。  

#### CP210x Windows Drivers インストール手順
本項ではCP210xのドライバのインストール手順を示す。
1. [ドライバダウンロードページ](https://www.silabs.com/software-and-tools/usb-to-uart-bridge-vcp-drivers?tab=downloads)へアクセスする。<br>
1. CP210x Windows Driversを押下する。(zipファイルがダウンロードされる)<br>
<img src="./images/E1_CP210xDrivers_install1.png" width="500" height="" alt="Driver_Installation"><br><br>

1. ダウンロードしたzipファイルを任意の場所に解凍する。<br>
1. `CP210xVCPInstaller_x64.exe`を実行する。<br>
1. 「次へ」を押下する。<br>
<img src="./images/E1_CP210xDrivers_install2.png" width="500" height="" alt="Driver_Installation2"><br><br>

1. 「同意します」にチェックを入れて「次へ」を押下する。<br>
<img src="./images/E1_CP210xDrivers_install3.png" width="500" height="" alt="Driver_Installation3"><br><br>

    > 確認: 完了画面が表示されれば成功<br>
<img src="./images/E1_CP210xDrivers_install4.png" width="500" height="" alt="Driver_Installation4"><br>


### 1.3 インストールできたことの確認
本節ではツールとドライバがインストールできたことを確認する。<br>
次の2点の確認をもってインストール完了とする。
> 確認: VSCodeのコマンドパレットからESP-IDF: New projectを選択して、画面上部にインストールしたバージョンのESP-IDFが出れば成功<br>
<img src="./images/E1_check_install_IDF.png" width="500" height="" alt="check_Install"><br>

> 確認: マイコンをPCと接続したときデバイスマネージャーでCOMx(例：COM5)としてポートが表示されれば成功<br>
<img src="./images/E1_check_install_Driver.png" width="500" height="" alt="check_Install2"><br>

## 2. シリアルターミナルの使い方
<!-- 本章ではシリアルターミナルの使い方とログの出力方法を説明する。 -->
シリアルターミナルとは、RS‑232/UART などのシリアルポートを通じて機器と通信し、送受信データを表示・操作するためのソフトウェアである。<br>
本章では、本手順書でインストールしたVSCodeをシリアルターミナルとして使う。<br>

### 2.1 使用するツールと接続方法
使用するツール：VSCode(ESP-IDF Extension)<br>
接続方法：マイコンとPCをUSB接続する。<br>

### 2.2 通信設定(ポート、ボーレートなど)
ポート：マイコンとPCをUSB接続後、デバイスマネージャーの"ポート（COMとLPT）"の項目に追加表示されるポート番号(例：COM3)<br>
ボーレート：ESP-IDFにより自動設定されるため設定は不要。<br>

### 2.3 動作確認
サンプルプログラムをマイコンに書き込んで実行し、シリアルターミナルの出力を確認する。<br>
次に手順を示す。<br>
1. VSCodeをアクティブにして、`ctrl + shift + P`コマンド(または「F1」キー押下)でコマンドパレットを開く。<br>

1. コマンドパレットに`ESP-IDF: New Project`を入力し、赤枠で囲んだ`ESP-IDF: New Project`を押下する。<br>
<img src="./images/E1_ESP-IDF_New_Project2_2.png" width="300" height="" alt="New_Project"><br><br>

1. ESP-IDFのバージョンを選択する。<br>
<img src="./images/E1_ESP-IDF_ver_select_2.png" width="300" height="" alt="ESP-IDF_ver.select"><br><br>

1. ESP-IDF Examples > get-started > hello_worldと押下して進む。<br>
<img src="./images/E1_ESP-IDF_hello1_2.png" width="300" height="" alt="hello1"><br><br>

1. 右上のCreate project using template hello_worldを押下する。<br>
<img src="./images/E1_ESP-IDF_hello2_2.png" width="300" height="" alt="hello2"><br><br>

1. Choose ESP-IDF Target (IDF_TARGET)をesp32にする。<br>
他の項目はデフォルトのままでよい。<br>
<img src="./images/E1_ESP-IDF_hello3.png" width="300" height="" alt="hello3"><br><br>

1. 右下のCreate Projectを押下する。<br>
<img src="./images/E1_ESP-IDF_hello9.png" width="300" height="" alt="hello9"><br><br>

1. Open Projectを押下する。<br>
<img src="./images/E1_ESP-IDF_hello4.png" width="300" height="" alt="hello4"><br><br>

1. 画面下部の星マークを押下する。<br>
<img src="./images/E1_ESP-IDF_hello11.png" width="500" height="" alt="hello5"><br><br>

1. 画面上部のUARTを押下する。<br>
<img src="./images/E1_ESP-IDF_hello12.png" width="500" height="" alt="hello6"><br><br>

1. 画面下部のプラグマークを押下する。<br>
<img src="./images/E1_ESP-IDF_hello5_2.png" width="500" height="" alt="hello5"><br><br>

1. 画面上部のCOMx Silicon Labsを押下する。<br>
<img src="./images/E1_ESP-IDF_hello6_2.png" width="500" height="" alt="hello6"><br><br>

1. 画面下部の炎マーク(Build, Flash and Monitor)を押下する。<br>
<img src="./images/E1_ESP-IDF_hello7_2.png" width="500" height="" alt="hello7"><br><br>

    > 確認: ビルドと書込みを待ち、ターミナルに`Hello world!`が出力されれば成功<br>
    > 注意: このとき自動でプログラムがリスタートされ続けるが、期待通りの挙動<br>
    > 注意: リスタートされ続ける処理を停止する場合、Ctrl + ] を押下<br>
<img src="./images/E1_ESP-IDF_hello10.png" width="500" height="" alt="hello10"><br><br>

1. 期待通りの動作を確認後、VSCodeをクローズする。<br>

## 3. プロジェクト作成
本章は新規プロジェクトの作成と、プロジェクトの構成について説明する。<br>
プロジェクトフォルダとファイルを含めたフォルダ構成は自動生成される為、事前作成は不要である。<br>

### 3.1 新規プロジェクトの作成
新規プロジェクトは、次の手順で作成される。<br>
1. VSCodeをアクティブにして、`ctrl + shift + P`コマンド(または「F1」キー押下)でコマンドパレットを開く。<br>
1. コマンドパレットに`ESP-IDF: New Project`を入力し、赤枠で囲んだ`ESP-IDF: New Project`を押下する。<br>
<img src="./images/E1_ESP-IDF_New_Project2_2.png" width="500" height="" alt="setting1"><br><br>

1. ESP-IDFのバージョンを選択する。<br>
<img src="./images/E1_ESP-IDF_ver_select_2.png" width="500" height="" alt="setting2"><br><br>

1. 「New Project」タブ内にある”ESP-IDF Templates”を押下し、"sample_project"を2回押下する。<br>
<img src="./images/E1_3.3.png" width="500" height="" alt="setting3"><br><br>

1. 「New Project」タブ内に表示された「Create project using template sample_project」を押下する。<br>
<img src="./images/E1_3.4.png" width="500" height="" alt="setting4"><br><br>

1. 「New Project」タブ内で画面が更新されたら、設定内容を確認し、画面下側にある「Create Project」を押下する。<br>
「Project Name」は任意の名称を付け、「Enter Project directory」の項目は任意のパスを設定する。その他の項目はデフォルトで設定する。<br>
    > 注意: 任意の名称と任意のパスに2バイトコードの文字(例：全角文字)は使用しない。
<img src="./images/E1_3.5.png" width="500" height="" alt="setting5"><br><br>

1. 「New Project」タブ内で画面が更新されたら、「Open Project」を押下する。<br>
<img src="./images/E1_3.6.png" width="500" height="" alt="setting6"><br><br>

    > 確認: プロジェクトが開けば成功<br>
<img src="./images/E1_3.9.png" width="500" height="" alt="setting8"><br>

### 3.2 プロジェクトの構成(フォルダ・ファイルの役割)
新規プロジェクトを作成すると、次のフォルダとファイルが自動生成される。<br>
```C
sample_project
│  .gitignore               // Git のバージョン管理から不要なファイルを除外するためのリストを定義
│  CMakeLists.txt           // プロジェクト全体の CMake 設定
│  
├─.devcontainer             // VSCode の Dev Containers 拡張機能の設定
│    devcontainer.json      // Dev Container 環境の設定
│    Dockerfile             // Dockerイメージを作るための設定
│      
├─.vscode                   // VSCode の ESP-IDF 拡張機能が生成する設定
│    c_cpp_properties.json  // IntelliSense 設定
│    launch.json            // デバッグ設定
│    settings.json          // ESP-IDFパスやPython設定
│    
└─main
     CMakeLists.txt         // mainディレクトリ用の CMake 設定
     main.c                 // アプリのメインコード
```

<!-- プロジェクト構成は次に示す。<br>
- 左ペイン（エクスプローラー）  
オープンしたプロジェクトフォルダとその配下にあるフォルダやファイルなどをツリー形式で表示する。  
- 右ペイン（エクスプローラーで選択したファイル（例：main.c））  
エクスプローラーで選択したファイルを開き、ファイルの確認または修正を行う。   -->

## 4. コーディング・ビルド・書込み(RTOSなし)
<!-- 各題材の節は「作るもの → 配線 → プログラム → ビルドと書込み → 動作確認」の順で書く -->
本マイコンはRTOSの使用を前提としているため、この章は記載なしとする。<br>
本章で実施予定であった題材1~4は5章で実施する。<br>

## 5. コーディング・ビルド・書込み(FreeRTOS)
本章では、FreeRTOSを使用したコーディング・ビルド・書込みの手順を題材を用いて示す。<br>
また、本章の題材では、main.cにプログラムを追記して、ビルドと動作確認を行う。動作確認後はVSCodeをクローズする。
#### FreeRTOSとは
FreeRTOSとは、組み込みシステム向けに設計された軽量・オープンソースのRTOS(Real-Time Operating System)である。<br>
また、RTOSとは、決められた期限内に処理を完了することを保証する組込み向けOSである。<br>
FreeRTOSを導入することにより、次の利点がある。
- マルチタスク管理、割り込み処理など、組み込み開発に必要な機能を利用できる。
- 複数の処理(通信、表示更新など)を並列に実行できる。

#### コーディング時の注意
コーディング時に main.c 以外の .c ファイルを作成した場合は、main ディレクトリ内の CMakeLists.txt にビルド対象のソースファイルとして追記する必要がある。<br>
なおVSCode上でファイルを新規作成した際に自動で追記される場合もあるため、CMakeLists.txt の記述を確認すること。<br>

#### ビルド時の注意
画面下部の炎マーク(Build, Flash and Monitor)を押下してビルドする前に、次を確認する。
- 画面下部の星マークに"UART"の文字列がない場合、星マークを押下して、画面上部のUARTを押下する。
- 画面下部のプラグマークに”detect”の文字列がある場合、プラグマークを押下して、画面上部のCOMx Silicon Labsを押下する。

### 5.1 FreeRTOSの導入・設定
FreeRTOSは、本手順書の「1.1 ツールのインストール」でインストールしたESP-IDF(Espressif IoT Development Framework)に組み込まれている。

#### 5.1.1 FreeRTOSの導入
FreeRTOSは本手順書の「1.1 ツールのインストール」で既に導入されている為、対応しない。

#### 5.1.2 FreeRTOSの設定変更
本研修ではFreeRTOSの設定を初期状態のまま手順実施するため、設定の変更は不要とする。<br>

ただし、別の機会でFreeRTOSの設定を変更する場合を考慮して、設定方法と設定手順を次に示す。<br>
##### FreeRTOSの設定方法
FreeRTOSの設定は、VSCode内で表示するプロジェクトの設定画面(menuconfig)で行う。<br>
(FreeRTOSの設定変更は、既に用意されている機能の有効と無効を決定するのみの為、マウスクリックやEnterキー押下で設定を切り替えることができる。)<br>

##### FreeRTOSの設定手順
1. VSCodeをアクティブにして、「F1」キーを押下する。
1. VSCodeの画面上部で「ESP-IDF:Open Classic Menuconfig Terminal」の項目を押下する。
1. Windows PowerShellが自動実行される為、自動終了するまで待機する。
1. プロジェクトの設定画面(menuconfig)が、VSCode内に表示されたら、"Component config"を選択する。
1. プロジェクトの設定画面の表示が更新されたら、"FreeRTOS"を選択する。
1. FreeRTOSの設定内容が表示される。

### 5.2　題材1:LED点滅
#### 5.2.1 作るもの
本題材ではブレッドボード上の外付けLEDを0.5秒ごとに点滅させるプログラムを作成する。

#### 5.2.2 配線
事前に配線済みのマイコンを使用する為、新たに配線をする必要はない。<br>
配線の詳細を次に示す。<br>
LEDのピン：GPIO25<br>
LEDのつなぎ方：GPIO25 → 抵抗 → LED の長い足 → 短い足 → GND<br>
<img src="./images/E1_wiring.png" width="" height=""><br>

#### 5.2.3 プログラム
LEDを点滅させるプログラムを次に示す。<br>
```C
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"
#include "esp_log.h"

#define LED_GPIO    25   // LEDピン番号

void app_main(void)
{
    bool led_on = false;

    // LED GPIO設定
    gpio_config_t io_conf = 
    {
        .pin_bit_mask = (1ULL << LED_GPIO),
        .mode = GPIO_MODE_OUTPUT,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .pull_up_en = GPIO_PULLUP_DISABLE,
        .intr_type = GPIO_INTR_DISABLE,
    };
    gpio_config(&io_conf);

    while (1) 
    {
        // LEDの状態を切り替え
        led_on = !led_on;
        gpio_set_level(LED_GPIO, led_on ? 1 : 0);
        // ログ出力(デバッグ用)
        ESP_LOGI("LED", "LED %s", led_on ? "ON" : "OFF");
        // 0.5秒待機
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}
```
#### 5.2.4 ビルドと書込み
1. 画面下部の炎マーク(Build, Flash and Monitor)を押下する。<br>
<img src="./images/E1_ESP-IDF_hello7.png" width="300" height="" alt="hello7"><br><br>

    > 確認 :画面右下にFlash Doneが表示されれば成功。<br>
<img src="./images/E1_flash_done.png" width="300" height="" alt="flash_done"><br><br>


#### 5.2.5 動作確認
> 確認: 次の2点が確認できれば成功
> - LEDが点滅することを確認する。
> - ターミナルにLED: LED ONと、 LED: LED OFF が交互に出力されることを確認する。

### 5.3　題材2:ボタン入力
#### 5.3.1 作るもの
本題材ではボタンを押している間だけLEDを点灯するプログラムを作成する。
#### 5.3.2 配線
事前に配線済みのマイコンを使用する為、新たに配線をする必要はない。<br>
配線の詳細を次に示す。<br>
LEDのピン：GPIO25<br>
ボタンのピン：GPIO26<br>

LEDのつなぎ方：GPIO25 → 抵抗 → LED の長い足 → 短い足 → GND<br>
ボタンのつなぎ方：GPIO26 → タクトスイッチ → GND<br>
<img src="./images/E1_wiring.png" width="" height=""><br>

#### 5.3.3 プログラム
ボタン押下時にLEDを点灯させるプログラムを次に示す。<br>
```C
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"
#include "esp_log.h"

#define LED_GPIO    25
#define BUTTON_GPIO 26

static const char *TAG = "LED_CONTROL";

void app_main(void)
{
    int led_state = 0;
    int new_led_state = 0;
    int button_state = 0;

    // LEDを出力モードに設定
    gpio_reset_pin(LED_GPIO);
    gpio_set_direction(LED_GPIO, GPIO_MODE_OUTPUT);

    // ボタンを入力モードに設定
    gpio_reset_pin(BUTTON_GPIO);
    gpio_set_direction(BUTTON_GPIO, GPIO_MODE_INPUT);

    // 内部プルアップ抵抗を有効化
    gpio_set_pull_mode(BUTTON_GPIO, GPIO_PULLUP_ONLY);

    // LED初期状態
    gpio_set_level(LED_GPIO, 0);

    while (1) {
        // ボタンの状態を取得
        button_state = gpio_get_level(BUTTON_GPIO);

        // ボタンが押下されている場合(LOW)
        new_led_state = (button_state == 0) ? 1 : 0;

        // LEDの状態が変化した場合
        if (led_state != new_led_state) {
            led_state = new_led_state;

            gpio_set_level(LED_GPIO, led_state);

            if (led_state == 1) {
                ESP_LOGI(TAG, "LED ON");
            } else {
                ESP_LOGI(TAG, "LED OFF");
            }
        }

        vTaskDelay(pdMS_TO_TICKS(10));
    }
}
```
#### 5.3.4 ビルドと書込み
1. 画面下部の炎マーク(Build, Flash and Monitor)を押下する。<br>
<img src="./images/E1_ESP-IDF_hello7.png" width="300" height="" alt="hello7"><br><br>

    > 確認: 画面右下にFlash Doneが表示されれば成功。<br>
<img src="./images/E1_flash_done.png" width="300" height="" alt="flash_done"><br><br>

#### 5.3.5 動作確認
> 確認: 次の3点が確認できれば成功
> - ボタンを押下したときターミナルにLED_CONTROL: LED ONが出力されることを確認する。
> - ボタンを離したときターミナルにLED_CONTROL: LED OFFが出力されることを確認する。
> - ボタン押下中にLEDが点灯し、離すと消灯することを確認する。

### 5.4　題材3:UART出力
#### 5.4.1 作るもの
ボタンを押下した回数をターミナルに出力するプログラムを作成する。<br>

#### 5.4.2 配線
事前に配線済みのマイコンを使用する為、新たに配線をする必要はない。<br>
配線の詳細を次に示す。<br>
ボタンのピン：GPIO26<br>
ボタンのつなぎ方：GPIO26 → タクトスイッチ → GND<br>
<img src="./images/E1_wiring.png" width="" height=""><br>

#### 5.4.3 プログラム
ボタンの押下回数をターミナルに出力するプログラムを次に示す。<br>
```C
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"
#include "esp_log.h"

#define BUTTON_GPIO 26

static const char *TAG = "BUTTON";

void app_main(void)
{
    int button_count = 0;
    int previous_button_state = 1;
    int button_state = 0;

    // ボタンを入力モードに設定
    gpio_reset_pin(BUTTON_GPIO);
    gpio_set_direction(BUTTON_GPIO, GPIO_MODE_INPUT);

    // 内部プルアップ抵抗を有効化
    gpio_set_pull_mode(BUTTON_GPIO, GPIO_PULLUP_ONLY);

    while (1) {
        // ボタンの状態を取得
        button_state = gpio_get_level(BUTTON_GPIO);

        // ボタンが押下された瞬間(HIGH → LOW)
        if (previous_button_state == 1 && button_state == 0) {
            button_count++;

            ESP_LOGI(TAG, "Button count: %d", button_count);
        }

        // ボタンの状態を保存
        previous_button_state = button_state;

        // 30ms待機
        vTaskDelay(pdMS_TO_TICKS(30));
    }
}
```
#### 5.4.4 ビルドと書込み
1. 画面下部の炎マーク(Build, Flash and Monitor)を押下する。<br>
<img src="./images/E1_ESP-IDF_hello7.png" width="300" height="" alt="hello7"><br><br>

    > 確認: 画面右下にFlash Doneが表示されれば成功。<br>
<img src="./images/E1_flash_done.png" width="300" height="" alt="flash_done"><br><br>

#### 5.4.5 動作確認
> 確認: ボタンを押下したとき次のようにカウントがターミナルに出力されれば成功<br>
> - BUTTON: Button count: 1
> - BUTTON: Button count: 2
> - BUTTON: Button count: 3 …

### 5.5　題材4:タイマ割込み
#### 5.5.1 作るもの
タイマの割込みでLEDを点滅させるプログラムを作成する。<br>

#### 5.5.2 配線
配線は[題材1](#522-配線)と同様。
#### 5.5.3 プログラム
タイマ割込みでLEDを点滅させるプログラムを次に示す。<br>
```C
#include <stdio.h>
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"
#include "esp_timer.h"
#include "esp_log.h"

#define LED_GPIO    25  // LEDピン番号
static const char *TAG = "LED_TIMER";

static bool led_on = false; // LED状態を保持

// タイマーコールバック
static void led_timer_callback(void *arg) 
{
    // LEDの状態を切り替え
    led_on = !led_on;
    gpio_set_level(LED_GPIO, led_on);
    // ログ出力
    ESP_LOGI(TAG, "LED %s", led_on ? "ON" : "OFF");
}

void app_main(void)
{
    // LED GPIO設定
    gpio_config_t io_conf = 
    {
        .pin_bit_mask = (1ULL << LED_GPIO),
        .mode = GPIO_MODE_OUTPUT,
        .pull_up_en = GPIO_PULLUP_DISABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE
    };
    gpio_config(&io_conf);

    // タイマーハンドル
    esp_timer_handle_t led_timer;

    // タイマー設定値
    esp_timer_create_args_t timer_args = 
    {
        .callback = &led_timer_callback,
        .arg = NULL,
        .name = "led_timer"
    };

    // タイマー作成
    esp_err_t ret = esp_timer_create(&timer_args, &led_timer);
    if (ret != ESP_OK) 
    {
        ESP_LOGE(TAG, "Failed to create timer: %s", esp_err_to_name(ret));
        return;
    }

    // タイマー開始(500ms = 500000μs)
    ret = esp_timer_start_periodic(led_timer, 500000);
    if (ret != ESP_OK) 
    {
        ESP_LOGE(TAG, "Failed to start timer: %s", esp_err_to_name(ret));
        return;
    }

    while (true) 
    {
        vTaskDelay(pdMS_TO_TICKS(1000));
    }
}
```
#### 5.5.4 ビルドと書込み
1. 画面下部の炎マーク(Build, Flash and Monitor)を押下する。<br>
<img src="./images/E1_ESP-IDF_hello7.png" width="300" height="" alt="hello7"><br><br>

    > 確認: 画面右下にFlash Doneが表示されれば成功。<br>
<img src="./images/E1_flash_done.png" width="300" height="" alt="flash_done"><br><br>

#### 5.5.5 動作確認
> 確認: 次の2点が確認できれば成功
> - LEDが点滅することを確認する。
> - ターミナルに LED: LED ON と LED: LED OFF が交互に出力されることを確認する。

### 5.6 題材5:複数タスク
#### 5.6.1 作るもの
本章では、ボード内にある外付けの LED とボタンを用いて、LEDタスクとボタンタスクを動かすプログラムを作成する。<br>
タスクの作成は、API関数のxTaskCreate()を使用する。

##### xTaskCreate()の概要
xTaskCreate()で設定する引数の意味を次に示す。
```C
BaseType_t xTaskCreate(
  TaskFunction_t pvTaskCode,   // タスクとして実行する関数名
  const char * const pcName,   // デバッグ用に表示するタスク名
  const uint32_t usStackDepth, // タスクに割り当てるスタックの大きさ
  void *pvParameters,          // タスクに渡す引数(不要ならばNULL)
  UBaseType_t uxPriority,      // タスクの優先度(数値が大きいほど高優先度)
  TaskHandle_t *pvCreatedTask  // タスクを動かすコアを指定(不要ならばNULL)
);
```

#### 5.6.2 配線
配線は[題材2](#532-配線)と同様。<br>

#### 5.6.3 プログラム
複数タスク(LEDタスクとボタンタスク)を用いたプログラムを次に示す。
```C
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "driver/gpio.h"
#include "esp_log.h"

#define LED_GPIO    25  // LEDピン番号
#define BUTTON_GPIO 26  // ボタンピン番号

void led_task(void *);      // LED制御タスク
void button_task(void *);   // ボタン監視タスク

static bool led_on = false; // LED状態管理
static const char *TAG = "CORE_INFO";

void app_main(void)
{
    // LED GPIO設定
    gpio_config_t io_conf = 
    {
        .pin_bit_mask = (1ULL << LED_GPIO),
        .mode = GPIO_MODE_OUTPUT,
        .pull_up_en = GPIO_PULLUP_DISABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_DISABLE
    };
    gpio_config(&io_conf);

    // ボタン GPIO設定(入力 + プルアップ)
    io_conf.pin_bit_mask = (1ULL << BUTTON_GPIO);
    io_conf.mode = GPIO_MODE_INPUT;
    io_conf.pull_up_en = GPIO_PULLUP_ENABLE;
    gpio_config(&io_conf);

    // タスク起動
    xTaskCreate(led_task, "LED Task", 2048, NULL, 5, 0);
    xTaskCreate(button_task, "Button Task", 2048, NULL, 5, 0);
}

void led_task(void *pvParameters) 
{
    while (1) 
    {
        // GPIOピンの出力レベルを設定(0->Low, 1->High)
        gpio_set_level(LED_GPIO, led_on ? 1 : 0);
        // Delay(500ms)
        vTaskDelay(pdMS_TO_TICKS(500));
    }
}

void button_task(void *pvParameters) 
{
    while (1) 
    {
        // GPIOピンの出力レベルを取得
        if (gpio_get_level(BUTTON_GPIO) == 0) 
        { 
            // 押下検出(押下されたらLED状態切り替え)
            led_on = !led_on;
            ESP_LOGI("BUTTON", "LED state changed: %d", led_on);
            // チャタリング(スイッチやボタンなどの接点が安定する前に短時間でON/OFFを繰り返す現象)防止
            vTaskDelay(pdMS_TO_TICKS(300));
        }
        // Delay(50ms)
        vTaskDelay(pdMS_TO_TICKS(50));
    }
}
```

#### 5.6.4 ビルドと書込み
1. 画面下部の炎マーク(Build, Flash and Monitor)を押下する。<br>
<img src="./images/E1_ESP-IDF_hello7.png" width="300" height="" alt="hello7"><br><br>

    > 確認: 画面右下にFlash Doneが表示されれば成功。<br>
<img src="./images/E1_flash_done.png" width="300" height="" alt="flash_done"><br><br>


#### 5.6.5 動作確認
> 確認: 次の3点が確認できれば成功
> - マイコンボードのボタンを押下することで、LEDの点灯と消灯が切り替わることを確認する。
<!-- > - マイコンボードのボタンを押下し続けることで、LEDの表示が点滅することを確認する。 -->
> - マイコンボードのボタンを押下することで、VSCodeのターミナルに次の2点が交互に出力されることを確認する。
>   * BUTTON: LED state changed: 1
>   * BUTTON: LED state changed: 0

### 5.7 題材6:タスク間通信
#### 5.7.1 作るもの
本章では、ボード内にある外付けの LED とボタンを用いて、キューで LED の点滅の速さを切り替えるプログラムを作成する。<br>
キューとはタスクの間でデータを交換するための仕組みである。<br>
キューの作成は、API関数のxQueueCreate()関数を使用する。<br>
また、キューの送信と受信は、API関数のxQueueSend()関数とxQueueReceive()関数を使用する。

##### xQueueCreate()の概要
xQueueCreate()で設定する引数の意味を次に示す。
```C
QueueHandle_t xQueueCreate( 
  UBaseType_t uxQueueLength,  // キューが収容可能なアイテムの最大数
  UBaseType_t uxItemSize      // キューの各項目が必要とするバイト数
);
```

##### xQueueSend()の概要
xQueueSend()で設定する引数の意味を次に示す。
```C
BaseType_t xQueueSend(
  QueueHandle_t xQueue,       // キューのハンドル
  const void *pvItemToQueue,  // 送信データのポインタ
  TickType_t xTicksToWait     // キューが満杯の場合の待ち時間
);
```

##### xQueueReceive()の概要
xQueueReceive()で設定する引数の意味を次に示す。
```C
BaseType_t xQueueReceive(
  QueueHandle_t xQueue,       // キューのハンドル
  void *pvBuffer,             // 受信データのポインタ
  TickType_t xTicksToWait     // キューが空の場合の待ち時間
);
```

#### 5.7.2 配線
配線は[題材2](#532-配線)と同様。<br>

#### 5.7.3 プログラム
キューを用いたタスク間通信のプログラムを次に示す。
```C
#include "freertos/FreeRTOS.h"
#include "freertos/task.h"
#include "freertos/queue.h"
#include "driver/gpio.h"
#include "esp_log.h"

#define LED_GPIO    25  // LEDピン番号
#define BUTTON_GPIO 26  // ボタンピン番号

static QueueHandle_t speed_queue;       // キューのハンドル
static const char *TAG = "BlinkQueue";  // ログ出力タグ

void button_task(void *);   // ボタンタスク
void led_task(void *);      // LEDタスク

void app_main(void) 
{
    // LED GPIO設定
    gpio_config_t io_conf = 
    {
        .pin_bit_mask = (1ULL << LED_GPIO),
        .mode = GPIO_MODE_OUTPUT,
        .pull_up_en = GPIO_PULLUP_DISABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_DISABLE
    };
    gpio_config(&io_conf);

    // ボタン GPIO設定
    gpio_config_t btn_conf = 
    {
        .pin_bit_mask = (1ULL << BUTTON_GPIO),
        .mode = GPIO_MODE_INPUT,
        .pull_up_en = GPIO_PULLUP_ENABLE,
        .pull_down_en = GPIO_PULLDOWN_DISABLE,
        .intr_type = GPIO_INTR_DISABLE
    };
    gpio_config(&btn_conf);

    // キュー作成
    speed_queue = xQueueCreate(5, sizeof(int));
    if (speed_queue == NULL) 
    {
        ESP_LOGE(TAG, "Failed to create queue");
        return;
    }

    // タスク作成
    xTaskCreate(button_task, "button_task", 2048, NULL, 5, NULL);
    xTaskCreate(led_task, "led_task", 2048, NULL, 5, NULL);
}

void button_task(void *pvParameters) 
{
    int speeds[] = {100, 300, 700}; // 点滅周期(ms)
    int index = 0;                  // 位置情報

    while (1) 
    {
        // ボタン押下検知
        if (gpio_get_level(BUTTON_GPIO) == 0) 
        {
            index = (index + 1) % 3;
            int new_speed = speeds[index];
            ESP_LOGI(TAG, "Button pressed, new speed: %d ms", new_speed);

            // キューに送信が失敗
            if (xQueueSend(speed_queue, &new_speed, pdMS_TO_TICKS(100)) != pdTRUE) 
            {
                ESP_LOGW(TAG, "Failed to send speed to queue");
            }
            // チャタリング(スイッチやボタンなどの接点が安定する前に短時間でON/OFFを繰り返す現象)防止
            vTaskDelay(pdMS_TO_TICKS(500));
        }
        vTaskDelay(pdMS_TO_TICKS(50));
    }
}

void led_task(void *pvParameters) 
{
    int current_speed = 500;    // 初期速度
    int new_speed;              // キューから取得する速度

    while (1) 
    {
        // キューから速度を受信
        if (xQueueReceive(speed_queue, &new_speed, pdMS_TO_TICKS(10)) == pdTRUE) 
        {
            current_speed = new_speed;
            ESP_LOGI(TAG, "Speed updated to %d ms", current_speed);
        }

        // LED点滅
        gpio_set_level(LED_GPIO, 1);
        vTaskDelay(pdMS_TO_TICKS(current_speed));
        gpio_set_level(LED_GPIO, 0);
        vTaskDelay(pdMS_TO_TICKS(current_speed));
    }
}
```

#### 5.7.4 ビルドと書込み
1. 画面下部の炎マーク(Build, Flash and Monitor)を押下する。<br>
<img src="./images/E1_ESP-IDF_hello7.png" width="300" height="" alt="hello7"><br><br>

    > 確認: 画面右下にFlash Doneが表示されれば成功<br>
<img src="./images/E1_flash_done.png" width="300" height="" alt="flash_done"><br><br>


#### 5.7.5 動作確認
> 確認: 次の2点が確認できれば成功
> - マイコンボードのボタンを押下することで、LEDの点滅表示の速度が切り替わることを確認する。
> - マイコンボードのボタンを押下することで、VSCodeのターミナルに速度が更新されたログが出力されることを確認する。<br>
>   例：Speed updated to 300 ms

## 6. デバッグ
デバッグ可能な機材がないため保留とする。

<!-- ### 6.1 デバッガの接続(配線図・写真) -->
<!-- ### 6.2 デバッグの開始 -->
<!-- ### 6.3 ブレークポイント・ステップ実行 -->
<!-- ### 6.4 変数・メモリ・レジスタの確認 -->

## 7. トラブルシューティング
<!-- 次の表は、本手順書内で想定されるトラブルの症状から原因を特定する。そして、対処方法を標準化することにより、業務への影響を最小限に抑える。 -->
次の表は、本手順書内で作業が手詰まりになった時に確認する。
| 症状 | 原因 | 対処 |
|---|---|---|
| サンプルの hello_world を使用しても、文頭にあるincludeの行が全てエラー表示になる。 | PCとマイコンをUSB接続した状態で初回ビルドをしていない。 | PCとマイコンをUSB接続した状態で初回ビルドする。 |
| サンプルの hello_world を使用してビルドしても「Hello world!」が出力されない。 | 本手順書で対応漏れの項目がある。 | 本手順書通りに対応し、対応できない項目があれば有識者に確認する。 |
| ビルド後、エラーメッセージ「No serial ports found.」が表示される。 | マイコンがPCと接続されていない。または、ポート番号がかみ合っていない。 | デバイスマネージャーを起動し、ポート番号が認証していることを確認する。 |
| ビルド後、エラーメッセージ「ERROR: A fatal error occurred: Could not open COM3, the port is busy or doesn't exist.」が表示される。 | 一方のVSCodeでビルドまたは実行中の時、他方のVSCodeでビルドしている。 | ビルドまたは実行時は1プロジェクトのみにする。 |
| ビルドは成功したが、LEDが点灯しない、ボタン操作が機能しない。 | プログラムとマイコンでPIN番号が一致していない。 | PIN番号を一致させる。 |
| VSCodeでOpen Projectを押下した後、画面下側に星マークやプラグマークが表示されない。 | VSCodeのセキュリティ機能によりコードを実行する機能を制限している。 | VSCodeの画面左下にある”制限モード”を押下すると、「ワークスペースの信頼」画面がオープンされる。この画面で信頼済みフォルダー内にある"信頼する"を押下してから画面をクローズする。 |

## 8. 参考資料
次の資料を参照する。
<!-- - ESP32-WROOM-32E要件定義書v.1.0 -->
- [ESP32-WROOM-32E 編 手順書づくりの進め方](https://docs.google.com/presentation/d/1GP42-cAqSeLSWWjw3OBF355qW8Jxrs_-VJxGFi3ITQo/edit?usp=drive_link)
- [手順書テンプレートの使い方](https://docs.google.com/presentation/d/1Bl2NqJz9W8lAkm-M4A8aKznSpVRzpFoKyBHCuVhZBM0/edit?usp=drive_link)

<!-- ボード独自の追加章がある場合は、ここから「## 9. 〜」として追加する -->

<!--
  記述ルール(書きぶりを全章でそろえる)
  1. 見出し:章は「## 1. 開発環境構築」、節は「### 1.1 ツールのインストール」の形にする。
  2. 手順:番号付きリストで書き、1つの番号に1つの操作。文末は「〜する。」にそろえる。
  3. 確認:手順のあとに「> 確認:〜れば成功」と、成功したかどうかの判断方法を書く。
  4. 注意:まちがえやすい所は「> 注意:〜」と書く。
  5. 画像:画面操作にはスクリーンショットを付ける。images/ に置き、名前は担当番号から始める(例:p1_ext.png)。
  6. 図:処理の流れやタスクの関係は Mermaid で書く。配線は図か写真で、ピン番号と信号名を書く。
  7. プログラム:手順書の中にコードブロックで書き、日本語のコメントを付ける。
  8. バージョン:ツールと SDK のバージョンを書く。
  9. 用語:同じものは同じことばで書く。英数字は半角で、日本語との間に半角スペースを入れる。
  10. つまずいた点:第7章に必ず記録する。
-->
