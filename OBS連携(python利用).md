# OBS連携(python利用)
OBSでポケモンSVのランクバトルの画面のスクリーンショットを自動撮影し、画像認識した結果をスプレッドシートに自動転送することができます。

前提条件:
- OBSを利用可能
  - キャプチャボードやPCを所持
  - OBSをインストール済み
- Googleアカウント所持
- Python実行環境構築可能
## pythonコード等のダウンロード
1. 以下ページから、Source code(zip)をクリックしてダウンロードします。(最新版があればそちらからダウンロードしてください。)
[Release 対戦補助スプレッドシートOBS連携ツール（exeファイル) · okuokuch/pokemon_sv_vs_support (github.com)](https://github.com/okuokuch/pokemon_sv_vs_support/releases/tag/ver4.0)
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/4d5b9f5c-065c-4053-a64b-83c4a2f1012c)

 
2. zipファイルを解凍します。解凍したフォルダはパスに日本語が入らないフォルダに配置します。
例)C:\Users\okuoku\OneDrive\Documents\
また、ユーザー名など個人情報が入らないフォルダに配置してください。問合せのログ共有時に個人情報が流出する可能性をなくすためです。
3. 解凍したフォルダの名称を「pokemon_sv_vs_support」に変更します。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/5a0bec65-4d41-4a41-9655-a087abe7be52)

## python環境構築
1. pokemon_sv_vs_supportを入れたフォルダ上でShiftキーを押しながら右クリックをし、「PowerShellウインドウをここで開く」をクリックします。
 
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/6f0bc9b0-20c5-4219-aa73-6addf664e839)

2. プロンプト上で「python3.10 -V」と入力し、「Python3.10.x」(xは数字)と表示されることを確認します。
表示されない場合はpython3.10がインストールされていないかパスが通っていません。ググってPython3.10のインストールをしてください。
3. プロンプト上に「python3.10 -m venv pokemon」と入力します。pokemonというファイルが作成されます。
pythonを実行する仮想環境が作成されました。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/5701409f-aa66-46cc-b06c-9cb6b3508749)

4. プロンプト上に「Set-ExecutionPolicy RemoteSigned -Scope Process」と入力し、その後「 .\pokemon\Scripts\Activate.ps1」と入力します。
左端に(pokemon)が表示されたら成功です。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/5701409f-aa66-46cc-b06c-9cb6b3508749)
    - ※以下のウィンドウが表示された場合は「はい」を選択し続行します。(使用するCUIによって表示のされ方は異なります)
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/4167f61e-c587-498b-8211-f0b78fddf24c)

 
5. プロンプト上に「python -m pip install -r .\pokemon_sv_vs_support\python\requirements.txt」と入力します。以下画面のようになれば終了です。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/ad26267e-c6ae-4d5e-9e06-a10c322d2bcb)


6. 5の操作で、「python.exe -m pip install --upgrade pip」と表示されていた場合は、「python.exe -m pip install –upgrade pip」を入力します。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/dd2df3c9-d02f-4d4f-98ce-e49a3215c3f8)

7. 以降の操作はOBS連携(exeファイル使用)の[OBS設定](https://github.com/okuokuch/pokemon_sv_vs_support/wiki/01_%E5%B0%8E%E5%85%A5#obs%E3%81%AE%E8%A8%AD%E5%AE%9A)～[スプレッドシートの設定](https://github.com/okuokuch/pokemon_sv_vs_support/wiki/01_%E5%B0%8E%E5%85%A5#%E3%82%B9%E3%83%97%E3%83%AC%E3%83%83%E3%83%89%E3%82%B7%E3%83%BC%E3%83%88%E3%81%AE%E8%A8%AD%E5%AE%9A)を参考に設定を行います。client_secret.jsonの配置場所だけ異なりますので、下の8項を確認してください。
8. client_secret.jsonは、pokemon_sv_vs_supportと同じ階層に保存してください。
    - ![image](https://github.com/okuokuch/pokemon_sv_vs_support/assets/94620772/83b33c01-8d42-4631-a7bb-9802ce71ac5e)
