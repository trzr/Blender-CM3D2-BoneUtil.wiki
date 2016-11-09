# ◆シェイプキー値反映機能   
(**ボーンとは一切関係ない機能です**)  

blendsetを元にシェイプキー値を一括で変更できます。  
顔モデルのmenuファイルから表情設定（blendset）を取り込んで、シェイプキーへ反映する機能です。  

### ◇利用手順イメージ
  - **blendsetの取り込み～編集、出力**  
    1. [menuからblendsetリストの取り込み][import]  
    2. [blendsetの選択⇒反映][reflect]  
    3. [シェイプキー値の変更からblendsetの上書き][overwrite]    
    4. [blendsetリストをクリップボードへコピーし、menuへ][export]  

  - **シェイプキー値の簡易変更**  
    - [クリップボードからシェイプキー値を設定][paste]

---

#### ○ 画面説明  
 本機能は、MESHオブジェクトの「データ」タブで利用可能できます。

　　**■ 画面例 ）**  
　　　　![画面例](http://i.imgur.com/w2ipsQZ.png)  

| ボタン        | 説明  |
|---------------|-------|
| 一括コピー    | カスタムプロパティのblendset情報をクリップボードへ一括コピー |
| 一括貼付け    | クリップボード（blendsetのテキスト)からカスタムプロパティへ貼付け |
| クリア       | カスタムプロパティのblendset情報をクリア（削除） |
| 反映          | 選択されたblendsetをシェイプキー値へ反映<br> ※データはカスタムプロパティから参照 |
| 上書き        | 現在のシェイプキー値をカスタムプロパティのblendsetへ上書き |
| +            | 現在のシェイプキー値を元に、指定された名前でblendsetを追加(重複不可) |
| -            | 指定されたblendsetを削除 |
| 値コピー      | 現在のシェイプキー値をクリップボードへコピー<br> ※値が0以外のモノを抽出 |
| 値貼付け      | クリップボードから現在のシェイプキー値 を上書き<br> ※指定されていないシェイプキー値は0にリセット |

---
### □ menuからblendsetリストの取り込み  

まず、Blenderのカスタムプロパティに顔の表情設定で使用されるblendsetを取り込みます。  
さいでんかさん作のツール[menu Editor 2][]でmenuファイルの編集フォーマット（テキスト）を直接取り込むことができます。  

　　**■ menu Editor 2 画面例 ）**
　![menuEditor2画面](http://i.imgur.com/YWJIbwu.png)  

画面右側のテキストから、表情を表す情報であるblendsetをコピーして、blenderに取り込みます。  
ちなみに、face008のblendsetはテキストで2000行以上あります。それらをすべてコピーしてください。  
 ※ blendset以外のテキストを含んでも無視しますので、全体をコピーしてもOKです。

　　**■ 取り込み画面例 ）**  
　　　![取り込み画面](http://i.imgur.com/5DJlNi4.png)  

blenderへの取り込みは、menuEditor2でblendsetをクリップボードへコピーした後、  
上記画面の「一括貼付け」で行う事ができます。  

※ 取り込んだデータは、「データ」の「カスタムプロパティ」として格納しています。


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
### □ blendsetリストをクリップボードへコピーし、menuへ  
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
- blendsetリストの並び順変更不可（今のところ）



[import]:./BlendsetImporter#-menu%E3%81%8B%E3%82%89blendset%E3%83%AA%E3%82%B9%E3%83%88%E3%81%AE%E5%8F%96%E3%82%8A%E8%BE%BC%E3%81%BF
[reflect]:./BlendsetImporter#-blendset%E3%81%AE%E9%81%B8%E6%8A%9E%E5%8F%8D%E6%98%A0
[overwrite]:./BlendsetImporter#-%E3%82%B7%E3%82%A7%E3%82%A4%E3%83%97%E3%82%AD%E3%83%BC%E5%80%A4%E3%81%AE%E5%A4%89%E6%9B%B4%E3%81%8B%E3%82%89blendset%E3%81%AE%E4%B8%8A%E6%9B%B8%E3%81%8D
[export]:./BlendsetImporter#-blendset%E3%83%AA%E3%82%B9%E3%83%88%E3%82%92%E3%82%AF%E3%83%AA%E3%83%83%E3%83%97%E3%83%9C%E3%83%BC%E3%83%89%E3%81%B8%E3%82%B3%E3%83%94%E3%83%BC%E3%81%97menu%E3%81%B8
[paste]:./BlendsetImporter#-%E3%82%AF%E3%83%AA%E3%83%83%E3%83%97%E3%83%9C%E3%83%BC%E3%83%89%E3%81%8B%E3%82%89%E3%82%B7%E3%82%A7%E3%82%A4%E3%83%97%E3%82%AD%E3%83%BC%E5%80%A4%E3%82%92%E8%A8%AD%E5%AE%9A
[menu Editor 2]:http://ux.getuploader.com/saidenka_cm3d2/