# 高校生向け半導体セミナー Wiki
2024年9月16日 高校生向けセミナーのためのページです。  
分からなかったり正しく動かなかったりする時は、手を挙げてTAを読んでください。  

## PYNQを使った画像推論
まず、KV260とPC、カメラを画像のように接続します。この時、電源はまだ接続しないでください。  

![image](https://github.com/user-attachments/assets/4315d51a-dd0d-445f-8199-ff070ad5cf67)

PCでMpbaXtermを起動します。  
デスクトップか画面下のバーに以下のようなアイコンがあります。  
![327291848-c46f1679-037d-4197-952a-7bdf8fae78b8](https://github.com/user-attachments/assets/1f351b23-a85b-4299-a36c-6ea14947b3c5)

次のような画面が開きます。  

![スクリーンショット 2024-09-02 172245](https://github.com/user-attachments/assets/eee8fd55-6a83-4be1-9f3e-b9203515d51c)

左上にある「Session」アイコンをクリックします。  

以下のような画面が開くので、「Serial」アイコンをクリックします。  

![スクリーンショット 2024-09-02 175326](https://github.com/user-attachments/assets/b062d17f-1987-496a-a4e8-66fee4a7b9d0)

以下のような画面に変わります。  

![スクリーンショット 2024-09-02 175354](https://github.com/user-attachments/assets/32c46ad2-6eb7-484b-9189-15f99ea85938)

「Choose at session start」の右の下向き矢印をクリックすると選択肢が表示されます。基板によって異なります。COM4もしくはCOM7など、2つ見えているうちの小さいほうの番号のポートを選びます。  
「Speed (bps)」は115200bpsを選んでください。  

![スクリーンショット 2024-09-02 175443](https://github.com/user-attachments/assets/05272a3b-e94c-44d6-8f9b-c61db80c7be0)

基板に電源を接続します。  
MobaXtermに文字が表示されるのでキーボード等に触らずに待ちます。１分くらいかかります。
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

ここで、IPアドレスを設定します。IPアドレスとは、インターネットでアクセスするための住所です。  
以下の文字列を入力します。ここはコピーアンドペーストできます。![image](https://github.com/user-attachments/assets/f62325e2-1cc2-4ba9-b446-6f64322e40f0)をクリックしてコピーしてください。  

```bash
sudo ifconfig eth0 192.168.1.100 netmask 255.255.255.0 up
```

MobaXtermにペーストします。黒いところで右クリックしてください。  
Enterを押してください。  
もし`[sudo] password for ubuntu:`と表示されたら、先程のパスワードを入力します。
```bash
dlabxnics
```
と入力してください。コピーアンドペーストはできません。画面には表示されません。  

この後はJupyter notebookという、ブラウザで動くツールを使います。
Google Chromeを開きます。  
![GoogleChrome_2](https://github.com/user-attachments/assets/677af5d8-c787-4c86-93e4-61cd2c9c1745)  
デスクトップかスタートメニューかタスクバーにあるアイコンをクリックしてください。  
Chromeの画面が開いたら、アドレスを入れるところにIPアドレスを入力します。  

![image](https://github.com/user-attachments/assets/a05fbbc3-e018-4060-8b19-10b0456cbe41)

```bash
192.168.1.100
```

以下のような画面が表示されます。  

![スクリーンショット 2024-09-04 114127](https://github.com/user-attachments/assets/489da750-617c-476f-b6fe-b6e1269c1d73)

Password欄に以下のパスワードを入力します。コピーアンドペーストが使えます。  
```bash
xilinx
```
「Log in」ボタンをクリックすると、この画面になります。  

![スクリーンショット 2024-09-04 114309](https://github.com/user-attachments/assets/12063921-61e5-4131-a4c0-4fcfb1b5b373)

`pynq-dpu`をクリックします。すると、この画面になります。  

![スクリーンショット 2024-09-04 134457](https://github.com/user-attachments/assets/f8c9c4f0-b1e1-4d51-81a1-9f2b429cfb3c)

`dpu_yolov3_camera.ipynb`をクリックします。この画面が開きます。  

![スクリーンショット 2024-09-04 134515](https://github.com/user-attachments/assets/14d8f205-b32b-40d1-b30d-6cb99bd4f060)

灰色の背景（赤い四角）にPythonという言語でソースコードが書いてあります。これをセルと呼びます。  
それ以外の文章はソースコードの説明が書いてあります。  
セルをクリックすると枠が付きます。  

（画像）  

セルに枠が付いている状態で、Shiftを押しながらEnterボタンを押します。そのセルのソースコードが実行されます。枠は次のセルに移動しています。  
実行中は`In[ ]`のところが`In[*]`という表示になります。  

`In[*]`の間はキーボードやマウスやFPGAボードに触らずに待ってください。  
実行が完了すると`In[*]`が`In[1]`になります。  

`In[*]`が`In[1]`になってから、次のソースコードを実行します。必ず`In[*]`が数字になるまで待ってから次のソースコードを実行してください。  

２個目のセルで以下のようなエラーが出る場合があります。  

この時は、カメラを抜き差ししてください。  

最後のソースコードを実行すると、カメラ画像に何が映っているか推論した結果が表示されます。  

画像の外側に枠が出て画像全体が見えない時は枠内の画像の左側をクリックすると、枠が消えて画像全体が見えます。  

（画像）

カメラを動かしていろいろなものを映してみてください。  