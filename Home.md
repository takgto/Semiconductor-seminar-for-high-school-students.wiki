# 高校生向け半導体セミナー Wiki
2024年9月16日 高校生向けセミナーのためのページです。  
分からなかったり正しく動かなかったりする時は、手を挙げてTAを読んでください。  

## PYNQを使った画像推論
まず、KV260とPC、カメラを画像のように接続します。この時、電源はまだ接続しないでください。  

![image](https://github.com/user-attachments/assets/cd09643b-d11b-499e-b3af-a0abc1f099a8)

PCでMpbaXtermを起動します。  
デスクトップか画面下のバーに以下のようなアイコンがあります。  
![327291848-c46f1679-037d-4197-952a-7bdf8fae78b8](https://github.com/user-attachments/assets/1f351b23-a85b-4299-a36c-6ea14947b3c5)

次のような画面が開きます。  

![image](https://github.com/user-attachments/assets/6712c2bb-d131-4b2d-968f-bae79bb6b7e1)

左上にある「Session」アイコンをクリックします。  

以下のような画面が開くので、「Serial」アイコンをクリックします。  

![image](https://github.com/user-attachments/assets/40e3b2c5-6bec-4356-83bd-198f49cfaf92)

以下のような画面に変わります。  

![image](https://github.com/user-attachments/assets/3701a926-31da-4b2d-8c34-cfca0c80997c)

「Choose at session start」の右の下向き矢印をクリックすると選択肢が表示されます。基板によって異なります。COM4もしくはCOM7など、2つ見えているうちの小さいほうの番号のポートを選びます。  
「Speed (bps)」は115200bpsを選んでください。  

![スクリーンショット 2024-09-02 175443](https://github.com/user-attachments/assets/05272a3b-e94c-44d6-8f9b-c61db80c7be0)

OKをクリックしてください。
シリアル接続の画面が開いたら、基板に電源を接続します。  
MobaXtermに文字が表示されるのでキーボード等に触らずに待ちます。１分くらいかかります。途中でファンが弱まって文字が止まりますが、もうしばらく待ってください。
`kria login: `
と表示されたら、ログインIDとパスワードを入力します。  

![スクリーンショット 2024-09-04 111500](https://github.com/user-attachments/assets/a3935d55-2316-4308-977d-e30c2c5962d5)

コピーアンドペーストはできないので間違えないように打ち込んでください。  

ログインID  
```bash
ubuntu
```
Enterを押します。  
`Password:`と表示されるのでパスワードを入力します。  

パスワード（入力しても画面には表示されません）  
```bash
dlabxnics
```
Enterを押します。  
すると、以下のように表示されます。  
`ubuntu@kria:~$`  
もしこれが表示されなければログインIDまたはパスワードが間違っています。  

ログインできたら、IPアドレスを設定します。IPアドレスとは、インターネットでアクセスするための住所です。  
以下の文字列を入力します。ここはコピーアンドペーストできます。![image](https://github.com/user-attachments/assets/f62325e2-1cc2-4ba9-b446-6f64322e40f0)をクリックしてコピーしてください。  

```bash
sudo ifconfig eth0 192.168.1.100 netmask 255.255.255.0 up
```

MobaXtermにペーストします。黒いところで右クリックしてください。  
Enterを押してください。  
`[sudo] password for ubuntu:`と表示されたら、先程のパスワードを入力します。コピーアンドペーストはできません。また、画面には表示されませんのでご注意ください。  
```bash
dlabxnics
```
と入力してください。  

この後はJupyter notebookという、ブラウザで動くツールを使います。
Google Chromeのアイコンをクリックして新しいウインドウを開きます。  
![GoogleChrome_2](https://github.com/user-attachments/assets/677af5d8-c787-4c86-93e4-61cd2c9c1745)  
アドレスを入れるところにIPアドレスを入力します。  

![image](https://github.com/user-attachments/assets/a05fbbc3-e018-4060-8b19-10b0456cbe41)

```bash
192.168.1.100
```

以下のような画面が表示されたらパスワードを入力します。もしこの画面が表示されず、次の画面が表示された場合はそのまま次の作業を行ってください。    

![image](https://github.com/user-attachments/assets/d87e022b-a500-42ed-b240-8f8370c5b4f0)

Password欄に以下のパスワードを入力します。コピーアンドペーストが使えます。  
```bash
xilinx
```
「Log in」ボタンをクリックすると、この画面になります。  

![image](https://github.com/user-attachments/assets/7bd9931a-10c3-4be4-8d54-22b6378074f6)

`pynq-dpu`をクリックします。すると、この画面になります。  

![image](https://github.com/user-attachments/assets/e53d6c9f-813e-445d-ab34-c9846696de5b)

`dpu_yolov3_camera.ipynb`をクリックします。この画面が開きます。  

![スクリーンショット 2024-09-04 134515](https://github.com/user-attachments/assets/631c886b-c383-4026-b993-224e9674eca8)

灰色の背景（赤い矢印）にPythonという言語でソースコードが書いてあります。これをセルと呼びます。  

![image](https://github.com/user-attachments/assets/5c67a11d-5657-4085-9c27-52860cf27556)

それ以外の文章はソースコードの説明が書いてあります。  
セルをクリックすると枠が付きます。  

![スクリーンショット 2024-09-06 163523](https://github.com/user-attachments/assets/d77d694b-8888-4c38-bb57-14dc21ed5344)

セルに枠が付いている状態で、Shiftを押しながらEnterボタンを押します。そのセルのソースコードが実行されます。枠は次のセルに移動しています。  
実行中は`In[ ]`のところが`In[*]`という表示になります。  

![スクリーンショット 2024-09-06 165505](https://github.com/user-attachments/assets/a5287e5a-4f24-4049-b33f-053811027cc3)

`In[*]`の間はキーボードやマウスやFPGAボードに触らずに待ってください。  
実行が完了すると`In[*]`が`In[1]`になります。  

![スクリーンショット 2024-09-06 165730](https://github.com/user-attachments/assets/95b3efdb-3226-48f5-a8d7-46217721e945)

`In[*]`が`In[1]`になってから、次のソースコードを実行します。必ず`In[*]`が数字になるまで待ってから次のソースコードを実行してください。  

２個目のセルで以下のようなエラーが出る場合があります。  

![スクリーンショット 2024-09-04 145423](https://github.com/user-attachments/assets/368c8ab9-2532-44b5-a836-170fd3bb0378)

この時は、カメラを抜き差しして、もう一度２個目のセルを実行してください。  

最後のセルを実行すると、カメラ画像に何が映っているか推論した結果が表示されます。  
画像の外側に枠が出て画像全体が見えない場合があります。その時は枠内の画像の左側をクリックすると、枠が消えて画像全体が見えます。  

![image](https://github.com/user-attachments/assets/860ede92-5f53-4e4f-a81b-ff373ed7c888)

上の画像の赤い矢印の辺りをクリックすると下のように画像全体が見られます。  

![スクリーンショット 2024-09-04 145700](https://github.com/user-attachments/assets/772bbcdd-7e05-446f-a6cd-fcfe9b757700)

カメラを動かしていろいろなものを映してみてください。  

### 発展課題  
Q1: 現在の検出器は(　)を検出します。()の中に入る答えを選択せよ。  
人の顔、自動車、犬  
人全体、自動車、自転車  
人の上半身、バス、自転車  
※  身近に対象物が無い場合は、検索エンジンで対象物の画像を検索してみましょう。  

## モデルを切り替える
今までやってきたソースコードでは、人と車と自転車を検出していました。人や車や自転車を検出するモデルを使用しているからです。  
モデルを切り替えることで、他の物を検出するようになります。  

Jupyter notebookをリスタートします。  
ページの上の方にある、リスタートのアイコンをクリックします。
![image](https://github.com/user-attachments/assets/10dd0317-ac9d-4bfa-b173-88bdc05a2082)

すると、メッセージが出てくるので、`Restart`をクリックします。
![image](https://github.com/user-attachments/assets/e97a4ddd-875e-4083-8748-85b39a8510c4)

ソースコードを２か所修正します。  

１か所目：１つ目のセル  
アンダーバーの箇所を以下のように修正します。  
![image](https://github.com/user-attachments/assets/3a02ae68-368b-4f65-98c9-19c98d573812)
```bash
tiny_classes_2
```
![image](https://github.com/user-attachments/assets/73fbaecb-7f41-4a5e-b16d-f81a42e9af62)

２か所目：３つ目のセル  
アンダーバーの箇所を以下のように修正します。
![image](https://github.com/user-attachments/assets/ab70898b-f6d1-4405-8580-5023604f69dc)
```bash
yolov3-2
```
![image](https://github.com/user-attachments/assets/a9e805cf-7072-41b7-a185-70fd3e8f4ae2)




この修正後のソースコードではYOLOV3モデルを別のモデルに切り替えています。  
先程と同様に、セルを上から順番に実行してください。  
最後のセルを実行するとカメラの映像が表示されますが、検出するものが変わっているはずです。身の回りの物を映してみてください。  