## はじめに
本ソフトウェアは [NEUTRINO](https://n3utrino.work/) をGUIで簡単に扱えるように、
また、ピッチやタイミングなどの中間ファイルを編集するために作成したものです。（非公式ツールです）<br>
NEUTRINO の基本的な使い方や仕様・設定等は、[NEUTRINO公式サイト](https://n3utrino.work/)をご覧ください。<br>
不具合を発見された方は私のTwitter（[@m_sig_tw](https://twitter.com/m_sig_tw)）までご報告いただけると助かります。
## インストール
インストーラーでのインストールは不要です。好きな場所へフォルダを移動してお使いください。<br>
ただ、アクセス権限のない場所に置くと起動しないので、ユーザーフォルダ内（デスクトップ等）に置くことをおすすめします。
## プロジェクト
プロジェクト機能はまだ完全に実装できていません。<br>
musicxmlや中間ファイルは名前で関連付けられ、本ツールではそれを元に読み書きが行われます。<br>
ここでは、musicxmlの名前（プロジェクト名）で関連付けられた一連のファイル群をプロジェクトとして説明します。<br>

### プロジェクトの読み込み
メニューバーの ファイル > 開く からmusicxmlを開いてプロジェクトを読み込みます。<br>
編集画面にmusicxmlをドラッグ＆ドロップして読み込むこともできます。
### プロジェクトの保存
メニューバーの ファイル > すべて保存 または Ctrl+Sで、プロジェクトを保存します。<br>
### プロジェクトの新規作成
メニューバーの ファイル > 新規作成 から新しいプロジェクトを作成できます。<br>
実際には、NEUTRINOのscoreフォルダに新しいmusicxmlが作成されます。
### 音声の書き出し
NEUTRINOでは、WORLDとNSFの2つの音声合成モジュールがあります。<br>
これらは、NEUTRINO > NEUTRINO操作パネル から実行できます。<br>
書き出し後の音声は、NEUTRINOのoutputフォルダに出力されます。
### ファイルの場所
プロジェクトのファイルはNEUTRINOフォルダの中にあり、ファイルの場所はそれぞれ以下のようになっています。
- NEUTRINO
  - score
    - musicxml
      - project_name.musicxml（楽譜）
    - label
      - full
        - project_name.label（フルコンテキストラベル）
      - mono
        - project_name.label（モノフォンラベル）
      - timing
        - project_name.label（タイミングラベル）
  - output
    - project_name.f0（ピッチ）
    - project_name.mgc（声質）（本ツールではダイナミクスを読み書きしています）
    - project_name.bap（かすれ具合）
    - project_name.wav（WORLDまたはNSFで出力された音声）

