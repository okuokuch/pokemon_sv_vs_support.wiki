# OBS連携(exeファイル利用)
OBSでポケモンSVのランクバトルの画面のスクリーンショットを自動撮影し、画像認識した結果をスプレッドシートに自動転送することができます。セキュリティ観点などからexeファイルの利用に抵抗がある場合は、次項のOBS連携ツール(Python使用)を参考に、Pythonによる連携を行ってください。また、本exeファイルはWindows専用です。Macの方はPython使用版をご使用ください。

前提条件:
- OBSを利用可能
- キャプチャボードやPCを所持
- OBS(バージョン28以降)をインストール済み
- Googleアカウント所持

ここでは、以下の流れで説明します。
- exeファイルのダウンロード(5分)
- OBSの設定(5分)
- GCPの設定(20分)
- setting.iniの編集(10分)
- client_secret.jsonの更新(5分)
- スプレッドシートの設定(10分)
- (必要があれば)タイマー表示設定(5分)
- (必要があれば)行動ログ保存設定(5分)

## exeファイルのダウンロード
1. 以下リンクからzipファイルをコピーします。
[Release 対戦補助スプレッドシートOBS連携ツール（exeファイル) · okuokuch/pokemon_sv_vs_support (github.com)](https://github.com/okuokuch/pokemon_sv_vs_support/releases/tag/ver4.0)
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/1d0fc78e-67f2-4363-8436-03961b04531a)

 
2. zipファイルを解凍します。解凍したフォルダはパスに日本語が入らないフォルダに配置してください。
例)C:\Users\okuoku\OneDrive\Documents\
 **また、ユーザー名など個人情報が入らないフォルダに配置してください。** 問合せのログ共有時に個人情報が流出する可能性をなくすためです。

## OBSの設定
1. OBSを開いて、ツールタブからobs-websocket設定を開きます。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/dc40fe37-2100-4020-9e91-144b725eb4ba)
2. プラグイン設定のWebSocketサーバを有効にするをOnにします。その他項目はOn/Offどちらでもよいです。
3. サーバ設定のサーバポートの数字をメモします。(setting.ini設定時に利用します。)
4. 認証を有効にするをOnにします。
5. サーバーパスワードを生成を押し、接続情報を表示を押します。
6. サーバーパスワードをコピーします。(setting.ini設定時に利用します。)
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/b1d94286-86fa-491b-8960-576ce4b93fe3)
## GCPの設定
1. GCPにログインします。https://console.cloud.google.com/getting-started?hl=JA&pli=1
2. 利用規約を確認した上で同意し続行を選択します。 
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/e195e998-0ce5-4c0e-af84-fb5b1684925b)
3. 左上のプロジェクト選択を押し、新しいプロジェクトを押します。 
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/66b39bbe-215a-4773-9563-ce796fc8c928)
4. 新しいプロジェクトを作成します。プロジェクト名は何でも大丈夫です。組織も何でも大丈夫です。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/71a3f377-ac8a-443a-a19b-fc457a2f52c4)
5. 上部検索欄にgoogle drive apiと入力し検索します。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/024007bd-7959-4d26-8805-67c3fc676acd)
6. Google Drive APIをクリックし、有効にするをクリックします。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/240ea661-8e87-4105-b3e9-a862280ae891)
7. 上部検索欄にgoogle sheets apiと入力し検索します。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/4cbe24bc-9d9c-4d0c-8957-96e5491f776f)
8. GoogleSheets APIをクリックし、有効にするをクリックします。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/40890c7a-2a34-4b3b-99bf-a222148f7168)
9. ナビゲーションメニュー(左上3点リーダー)をクリックし、APIとサービスの中の認証情報をクリックします。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/51fbbfe5-ce50-4a58-9208-9d720817ba92)
10. サービスアカウントを管理をクリックし、+サービスアカウントを作成をクリックします。(スクショの対応箇所を赤枠で囲む修正をする。)
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/c9b92e3f-d057-4979-8adc-3e54a867582c)
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/6fb73248-0087-40d0-a1f0-c3f971c0b2da)
11. サービス名を決めて、アカウントを作成します。添付図を例に適当に名前を決めてください。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/49e9f319-fe8a-42c5-898c-d2f977174469)
12. 鍵を管理をクリックします。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/14a4f46c-e297-4cc6-ae05-5ed341c36a81)
13. 鍵を追加をクリックします。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/b046494f-df9f-425e-9900-95d0bcfec9ff)
14. 作成ボタンをクリックします。鍵がダウンロードされます。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/65c3529b-7fed-426a-b1fe-e559ec8d421b)
## setting.iniの編集
1. exeファイルのダウンロードで配置したフォルダのpokemon_sv_vs_support > python > assetをクリックし、setting.iniファイルを開きます。
ダブルクリックで開けない場合は、右クリック、プログラムから開く、メモ帳をクリックします。
2. [obs]となっている行のport、passの右辺を、OBSの設定でメモ、コピーした値を貼り付けます。
3. sourseの右辺をswitchをキャプチャしたsourse名に変更します。
4. [spreadsheet]のbookの右辺を対戦補助スプレッドシート導入時に保存した名称にします。
5. 【任意】idの右辺をスプレッドシートに入力するマイチームIDに変更します。分析の際にこのIDを利用します。

## client_secret.jsonの更新
1.  GCP設定の手順10でダウンロードしたjsonファイルのファイル名をclient_secret.jsonに変更します。
2.  もともと保存されていたpokemon_sv_vs_supportフォルダ内のclient_secret.jsonを削除し、手順1のclient_secret.jsonを配置します。

## スプレッドシートの設定
1. スプレッドシート右上の共有ボタンを押します。
2. cleine_secret.json内にある、"client_email"のメールアドレスに共有します。権限は編集者にします。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/20ce4114-768d-415f-8119-d2bbd3144da2)

## タイマー表示設定
1. OBSでテキストのソースを追加します。名称は「time」推奨です。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/6e5f6f00-6e03-44e4-850a-51dfce079578)
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/e06c7b60-5553-4151-8b9a-04466c8be1d9)
1. setting.iniの[obs]内のtime_sourceの名称を1で設定した名称と一致させます。
1. setting.iniの[feature_enabled]内のtimerの右辺をfalseからtrueに変更します。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/5e8f960b-a18c-44f0-a28a-5c5a2c882cb6)
1. ツール起動時に、試合開始毎に20分タイマーが表示されます。
## 行動ログ保存設定
1. setting.iniの[feature_enabled]内のaction_logの右辺をfalseからtrueに変更します。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/8c8fb3cc-f703-485e-9ba5-726336063678)