# SuperC クイックスタートガイド

このページでは、SuperCの使用を開始する為の手順を示します。

## 1.環境構築編

### Windows の場合
ほぼ解説するまでもないので、てきとうに
1. [Release](https://github.com/boldowa/SuperC-SPCdrv/releases)ページから最新のWindowsバイナリをダウンロードする
2. 適当なフォルダに展開する
3. [このページ](https://github.com/boldowa/SuperC-SPCdrv/wiki/How-to-create-SPC)に従ってMMLを書く
4. 書いたMMLを、*makeSpc.bat* にＤ＆Ｄする

### Linux の場合
こちらは少し手順を踏む必要あり。
gcc、もしくはclangが必要です。また、snesコード生成の為に、wla-dxが必要です。
wla-dxコンパイルにはcmake / gitが必要です。(厳密にはgitは無くてもよいですが、あったほうがスムーズです)
いろんなものがひつようですね。

#### gcc / clang / cmake のインストール
ディストリビューション毎に違うので割愛。  
Ubuntu等のDebian系Linuxならapt-get、Fedora等のRedHat系ならyum、Gentooあたりはemerge、Arch Linuxあたりはpacmanを使って
インストールしてください。

#### wla-dx のインストール
1. `git clone https://github.com/boldowa/wla-dx.git` してwla-dxのソースを取得
2. `cmake -G "Unix Makefiled" . ; cmake . / make` してbinary生成
3. binaries以下の全ファイルをPATHの通った場所にコピー

#### spccore.bin のコンパイル
1. `git clone https://github.com/boldowa/SuperC-SPCdrv.git` してSuperCのソースを取得
2. spc ディレクトリに移動
3. `make` (SuperC.bin が生成されます)
4. SuperC.bin をspccore.bin にリネーム

#### mmlc のコンパイル
1. mmlc ディレクトリに移動
2. *Makefile* の先頭の設定をいじる(gccを使ってコンパイルする場合は、*CLANG = 0* にしてください)
3. *make* する(mmlc 実行ファイルが生成されます)
4. *spccore.bin のコンパイル* で生成したspccore.bin と、 mmlc を適当なディレクトリに移します (これで作業おわり)


あとの手順は、Windowsの手順3. 以降参照
MMLのコンパイルに関しては、`mmlc hoge.mml fuga.spc` として生成してください。



