# SWAT
SWAT(Sword World Assistant Tool) はソードワールド2.5向けのバフ・デバフ管理ツールです。基本ルルブ Ⅰ・Ⅱ・Ⅲ を中心に一部のサプリメントにも対応しています。

## 目次
- [誰のためのアプリか](#誰のためのアプリか)
- [何ができるのか](#何ができるのか)
- [使い方](#使い方)
- [コマンド解説](#コマンド解説)
- [詳しくコマンド解説](#詳しくコマンド解説)
- [終わりに](#終わりに)

## 誰のためのアプリか
- ソードワールドのバフ管理で失敗したことがある人
- GMで複数体のバフの管理をするのがめんどくさい人

## 何ができるのか
- 技能や効果を部分一致で検索して付与できる
- キャラクタを複数切り替えながら技能の付与ができる
- 複数のキャラクタに同時に付与ができる
- 前回の結果保存ができるから、種族特徴とか常在効果も保存できる

## 使い方
まず Windows Terminal を[インストール](https://www.microsoft.com/ja-jp/p/windows-terminal/9n0dx20hk701?activetab=pivot:overviewtab)します。  

![](https://cdn.discordapp.com/attachments/422691044669390849/718146389346877440/unknown.png)

次に、[releaseページ](https://github.com/t4t5u0/swat/releases) のassetから最新版のzipをダウンロードし、好きな場所に解凍します。

![](https://cdn.discordapp.com/attachments/422691044669390849/718146981075091516/unknown.png)

好きな場所に展開したら、Windows Terminal を起動して、swat.exe をドラッグ・アンド・ドロップします。エンターキーを押したら、SWATが起動します。  

![ドラッグ・アンド・ドロップをし、起動した画像]()  

これで準備は完了です

基本的な使い方は、以下の通り
![](https://cdn.discordapp.com/attachments/422691044669390849/718151445911830538/unknown.png)

- ap(append) コマンドでキャラクタを追加
- ad(add) コマンドで技能や効果を追加
- ck(check) コマンドで現在かかっていうる効果を確認
- start コマンドでラウンドを進める。また、ラウンド開始時の処理を確認
- end コマンドでラウンド終了時の処理を確認
- kill コマンドで不要になったキャラクタを削除

恐らくPLはこの処理で間に合うと思う

## コマンド解説

以下では、コマンドを詳しく解説して行く

- ap(append)  
  キャラクタを追加するコマンド
  オプション
    - -n
      キャラクタにラベルを追加する。使えるのは、ch, en, npc, oth の末尾に数字を付け加えたものが使えます
- kill
- ch(change)
- nick
- ls
- ad(add)
- rm
- ck(check)
- start
- end
- help
- helps
- reset
- exit
- neko