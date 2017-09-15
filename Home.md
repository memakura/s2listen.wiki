# speech2s の使い方
scratch 2.0 (オフライン版) で音声認識ができます(Julius という音声認識エンジンを使っています)．

ひとまず Windows (64bit) 版です．

![speech2s](https://github.com/memakura/speech2s/blob/master/images/ScratchSpeechRecog.png)
![block_and_sample](https://github.com/memakura/speech2s/blob/master/images/block_and_sample_JA.png)


## インストール方法
1. https://github.com/memakura/speech2s/releases にて，Downloads にある speech2s-(バージョン番号)-amd64.msi をダウンロードします．
    - msiファイルおよびインストールされるファイル一式はいずれもサイズが大きいので注意してください（約250MB以上は必要です！）
1. ダウンロードされた msi ファイルを実行します．
    1. Windows8以上では「WindowsによってPCが保護されました」と出る場合があるので，[詳細情報] をクリックして [実行] してください．
    1. Windows7では「発行元が不明」と出るかもしれませんが，これも同じく[実行] を選んでください．
    1. このほかウイルスチェックソフトでも発行元が不明に関して何かしら警告が出る可能性があります．
1. インストール先は変えることができますが，特に指定しなければ "C:\Program Files\speech2s" にインストールされます．(以下ではここにインストールしたことを前提に説明します．)

## speech2sの起動方法
- デスクトップ上の speech2s を実行するとコマンドプロンプト（黒い画面）がまずひとつ出てきます．その後，すぐにもう一つコマンドプロンプトが出てきます．
    1. 後から出てきたほうには「/// Module mode ready」などが表示されます．最初に出てきたほうには「=== Initialized JuliusClient ===」や「INPUT」などが表示されれば起動完了です．
    1. 正しく起動されていれば，Scratch の「その他」ブロックの speech2sにて赤丸から緑丸になります．

## Scratchでのプロジェクトの作り方
- 以下のデモが参考になります．
    - "C:\Program Files\speech2s\00scratch/speech2s_demo.sb2"
- 新たに作成するとき
    1. Scratch2 offline editor でシフトキーを押しながら「ファイル」->「実験的なHTTP拡張を読み込み」を選んでください．
    1. "C:\Program Files\speech2s\00scratch\speech2s_JA.s2e" を選択してください．（このファイルはデスクトップなど，別の分かりやすい場所にコピーしておいてもよいです．)

## ブロックの説明
<dl>
    <dt>聞こえるまで最大(...)秒待つ</dt>
    <dd>認識を開始して何秒か待ちます．最大10秒まで指定できます．</dd>
    <dt>聞こえた言葉</dt>
    <dd>認識した文が入ります．</dd>
</dl>

## 拡張機能
1. DNN (Deep Neural Network)版でも動かせますが，サイズが大きいためひとまずインストーラからは外します．
    - Pythonから呼ぶ場合は第一引数にDNNを指定するとDNN版になります．
1. 音響モデルや言語モデルの差し替え（今後対応予定?）
    - 今はJuliusディクテーションキットに含まれているモデルを利用していますが，必要な単語が決まっている場合は言語モデル（どんな単語がどんな順で現れやすいかの辞書）を，しゃべるマイクや環境などが決まっている場合は音響モデル（各音がどんな信号と対応するか）を差し替える方がずっと良いはず．
    - julius/model の中にあるファイルを変更すればよいですが，これについては Juliusのマニュアルを見てください．

## ライセンス
- julius フォルダ内: ThirdPartyLicenses.txt を見てください
- それ以外: 修正BSD
