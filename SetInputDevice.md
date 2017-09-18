# 音声入力デバイス（マイク）の設定

認識がまったくうまくいかない場合は，マイクの設定がおかしい場合が多いです．以下を参考に設定を確認してみてください．また，Bluetooth のマイクを使う場合も以下を参考にしてください．

## まず外部マイクなしで試してみる
1. speech2s を実行します．
    - Scratch は立ち上げなくていいです．
    - Julius が立ち上がる方の画面（あとから開くコマンドプロンプト）に表示されるメッセージを確認します．
    - 以下は画面の例です．接続している音声入力デバイスによって表示が違います．
    ```
    ### read waveform input
    Stat: adin_portaudio: audio cycle buffer length = 256000 bytes
    Stat: adin_portaudio: sound capture devices:
    1 [MME: Microsoft サウンド マッパー - Input]
    2 [MME: マイク配列 (Realtek High Defini]
    6 [Windows DirectSound: プライマリ サウンド キャプチャ ドライバー]
    7 [Windows DirectSound: マイク配列 (Realtek High Definition Audio)]
    Stat: adin_portaudio: APIs: DirectSound MME
    Stat: adin_portaudio: -- DirectSound selected
    Stat: adin_portaudio: [Windows DirectSound: プライマリ サウンド キャプチャ ドライバー]
    Stat: adin_portaudio: (you can specify device by "PORTAUDIO_DEV_NUM=number"
    Stat: adin_portaudio: try to set default low latency from portaudio: 0 msec
    Stat: adin_portaudio: latency was set to 0.000000 msec
    ```
    - `Stat: adin_portaudio: [Windows DirectSound: プライマリ サウンド キャプチャ ドライバー]` が選ばれたことが分かります．
    - 最近の Windows はおそらくこの DirectSound が選ばれていると思うので，以下ではそれを前提に説明します．
1. Windows の既定デバイスを確認します．
    - ![スピーカーマーク](https://github.com/memakura/speech2s/wiki/audiodeviceicon.png) をクリックします．


## 外部マイクを接続してみる
1. マイクを接続します．
- あらかじめペアリングされた Bluetooth マイクであれば接続します．
- USBマイクやマイクジャック端子に接続してもよいです．
