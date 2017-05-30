# ◆シェイプキー値反映機能   
(**ボーンとは一切関係ない機能です**)  

blendsetを元にシェイプキー値を一括で変更できます。  
顔モデルのmenuファイルから表情設定（blendset）を取り込んで、シェイプキーへ反映する機能です。  

### ◇利用手順イメージ
  - **blendsetの取り込み～編集、出力**  
    1. [menuからblendsetリストの取り込み][import]  
    2. [blendsetの選択⇒反映][reflect]  
    3. [シェイプキー値の変更からblendsetの上書き][overwrite]    
    4. [blendset情報をエクスポート][export]  

  - **シェイプキー値の簡易変更**  
    - [クリップボードからシェイプキー値を設定][paste]

---

#### ○ 画面説明  
 本機能は、MESHオブジェクトの「データ」タブで利用できます。

　　**■ 画面例 ）**  
　　　　![画面例](http://i.imgur.com/w2ipsQZ.png)  

| ボタン        | 説明  |
|--------------|-------|
| 一括コピー    　| カスタムプロパティのblendset情報をクリップボードへ一括コピー |
| 一括貼付け    | クリップボード（blendsetのテキスト)からカスタムプロパティへ貼付け |
| クリア        　| カスタムプロパティのblendset情報をクリア（削除） |
| 反映          | 選択されたblendsetをシェイプキー値へ反映<br> ※データはカスタムプロパティから参照 |
| 上書き        | 現在のシェイプキー値をカスタムプロパティのblendsetへ上書き |
| +            | 現在のシェイプキー値を元に、指定された名前でblendsetを追加(重複不可) |
| -            | 指定されたblendsetを削除 |
| 値コピー      　| 現在のシェイプキー値をクリップボードへコピー<br> ※値が0以外のモノを抽出 |
| 値貼付け      | クリップボードから現在のシェイプキー値 を上書き<br> ※指定されていないシェイプキー値は0にリセット |

---
### □ menuからblendsetリストの取り込み  

現在、以下の2通りの方法があります。どちらの方法でも同様です。  
1. [CM3D2の.menuファイルから直接インポート][menu_import1]  
2. [menu情報のテキストから取り込み][menu_import2]  

#### 1. CM3D2の.menuファイルから直接インポート  
「インポート」ボタンから.menuファイルを指定して、取り込み先のmenuファイルを指定します。  

　　**■ インポート画面例 ）**  
　　　![インポート画面](http://i.imgur.com/hcYR2H1.png)    

インポートにより、Blender上のblendset情報は一旦クリアし、  
指定したmenuファイルからblendset情報のみを抽出します。  
※ 取り込んだblendset情報は、「データ」の「カスタムプロパティ」に格納されます。  

<br>

#### 2. menu情報のテキストから取り込み
Blenderのカスタムプロパティに顔の表情設定で使用されるblendsetを取り込みます。  
さいでんかさん作のツール[menu Editor 2][]でmenuファイルの編集フォーマット（テキスト）から取り込むことができます。  

　　**■ menu Editor 2 画面例 ）**
　![menuEditor2画面](http://i.imgur.com/YWJIbwu.png)  

画面右側のテキストから、表情を表す情報であるblendsetをコピーして、blenderに取り込みます。  
ちなみに、face008のblendsetはテキストで2000行以上あります。それらをすべてコピーしてください。  
 ※ blendset以外のテキストを含んでも無視しますので、全体をコピーしてもOKです。

　　**■ 取り込み画面例 ）**  
　　　![取り込み画面](http://i.imgur.com/5DJlNi4.png)  

blenderへの取り込みは、menuEditor2でblendsetをクリップボードへコピーした後、  
上記画面の「一括貼付け」で行う事ができます。  

※ 取り込んだblendset情報は、「データ」の「カスタムプロパティ」として格納されます。

---
### □ blendsetの選択⇒反映  

取り込まれたblendsetは、blendsetリストとして一覧に表示されます。  
　　**■ blendsetの選択画面例 ）**  
　　　　![選択例](http://i.imgur.com/l2CVdy4.png)  

一覧からblendsetを選択した後、「反映」ボタンを押下することで  
選択されたblendsetの値をシェイプキーの値へ反映することができます。

---
### □ シェイプキー値の変更からblendsetの上書き  
変更したシェイプキーの値をblendsetへ変更する手順です。  
　　**■ blendsetの上書き画面例 ）**  
　　　　![上書き](http://i.imgur.com/LFTZtDZ.png)  

シェイプキーの各値を変更した状態で、Blendsetリストで変更対象のblendsetを選択し、  
「上書き」ボタンを押下することで、カスタムプロパティの値を上書きできます。

---
### □ blendset情報をエクスポート

blendset情報を出力する方法は、現在、以下の2通りあります。  
1. [CM3D2の.menuファイルをベースにエクスポート][menu_export1]  
2. [menu情報のテキストを貼付けて出力][menu_export2]  

#### 1. CM3D2の.menuファイルをベースにエクスポート
ベースとなるmenuファイルを指定して、blendset情報を書き換えます。  
指定されたmenuファイルを元に、blender上のblendset情報を上書きして、menuとして保存できます。

　　**■ blendsetエクスポートイメージ ）**  
　　　　![エクスポート](http://i.imgur.com/7Jsas7T.png)  

　　**■ エクスポート画面例 ）**  
        ![エクスポート画面](http://i.imgur.com/ewCcWhc.png)

エクスポート時に選択するmenuファイルは、ベースとするmenuファイルです。  
「保存ファイル名」を指定すると別名保存になりますが、  
指定しない場合は、ベースのmenuファイルへの上書き保存になります。  
「保存ファイル名」は、.menuを省略しても自動で付加します。

※ バックアップファイル名は、末尾に.bakを付加します（デフォルト設定の場合）が、  
末尾の文字列はアドオンの設定画面で変更できます。

#### 2. menu情報のテキストを貼付けて出力
現在のblendset情報をクリップボードへコピーし、menuへ上書きする手順です。  
　　**■ blendsetの一括コピーの例 ）**  
　　　　![一括コピー](http://i.imgur.com/bRTJ5bH.png)  

blendsetリストを更新した後、「一括コピー」によりクリップボードへblendsetリストをコピーできます。  
コピーされた情報はテキスト形式で、menuEditor2のblendset部分に貼付けできます。  
　※ **blendset以外のテキストは保持していないので、blendsetの箇所のみを上書きしてください** 


---
### □ クリップボードからシェイプキー値を設定  
カスタムプロパティを変更せずに、現在のシェイプキーの値をクリップボードにコピー、  
あるいはクリップボードからシェイプキー値を変更できる機能も提供しています。  

　　**■ 値コピー の例 ）**  
　　　　![値コピー画面](http://i.imgur.com/kTxd3Lz.png)  

上記画面の「値コピー」により、現在シェイプキーに設定された値をクリップボードにコピーします。  
コピーされるテキストは、例えば以下のようなフォーマットであり、menuファイルのblendsetに直接貼付けできる形式です。  
　※ ただし、blendset、blendset名は含まれません。

~~~
	eyeclose
	20
	eyeclose3
	15
	mayuha
	44
	mayuw
	52
	moutha
	42
	mouthdw
	69
	tangopen
	42
~~~

- 抽出されるシェイプキーは値が0以外のもののみです。
- 逆に、貼付け時にテキストに含まれないシェイプキーの値は0にリセットされます。



## ■ 制限事項・留意点
- CM3D2では、blendsetで指定するシェイプキーをすべて小文字として扱うため、  
  blender上のシェイプキーに大文字を含むと不整合が発生する  
  (クリップボードへのコピーなどでは強制的に小文字化する動作としている.  
   逆に貼付けでは、子文字としてシェイプキーの一致判定を行うため貼付けに失敗する）  
- blendsetリストの並び順変更不可（今のところ）



[import]:./BlendsetImporter#-menu%E3%81%8B%E3%82%89blendset%E3%83%AA%E3%82%B9%E3%83%88%E3%81%AE%E5%8F%96%E3%82%8A%E8%BE%BC%E3%81%BF
[reflect]:./BlendsetImporter#-blendset%E3%81%AE%E9%81%B8%E6%8A%9E%E5%8F%8D%E6%98%A0
[overwrite]:./BlendsetImporter#-%E3%82%B7%E3%82%A7%E3%82%A4%E3%83%97%E3%82%AD%E3%83%BC%E5%80%A4%E3%81%AE%E5%A4%89%E6%9B%B4%E3%81%8B%E3%82%89blendset%E3%81%AE%E4%B8%8A%E6%9B%B8%E3%81%8D
[export]:./BlendsetImporter#-blendset%E6%83%85%E5%A0%B1%E3%82%92%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88
[paste]:./BlendsetImporter#-%E3%82%AF%E3%83%AA%E3%83%83%E3%83%97%E3%83%9C%E3%83%BC%E3%83%89%E3%81%8B%E3%82%89%E3%82%B7%E3%82%A7%E3%82%A4%E3%83%97%E3%82%AD%E3%83%BC%E5%80%A4%E3%82%92%E8%A8%AD%E5%AE%9A
[menu Editor 2]:http://ux.getuploader.com/saidenka_cm3d2/

[menu_import1]:./BlendsetImporter#1-cm3d2%E3%81%AEmenu%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%81%8B%E3%82%89%E7%9B%B4%E6%8E%A5%E3%82%A4%E3%83%B3%E3%83%9D%E3%83%BC%E3%83%88
[menu_import2]:./BlendsetImporter#2-menu%E6%83%85%E5%A0%B1%E3%81%AE%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%81%8B%E3%82%89%E5%8F%96%E3%82%8A%E8%BE%BC%E3%81%BF
[menu_export1]:./BlendsetImporter#1-cm3d2%E3%81%AEmenu%E3%83%95%E3%82%A1%E3%82%A4%E3%83%AB%E3%82%92%E3%83%99%E3%83%BC%E3%82%B9%E3%81%AB%E3%82%A8%E3%82%AF%E3%82%B9%E3%83%9D%E3%83%BC%E3%83%88
[menu_export2]:./BlendsetImporter#2-menu%E6%83%85%E5%A0%B1%E3%81%AE%E3%83%86%E3%82%AD%E3%82%B9%E3%83%88%E3%82%92%E8%B2%BC%E4%BB%98%E3%81%91%E3%81%A6%E5%87%BA%E5%8A%9B