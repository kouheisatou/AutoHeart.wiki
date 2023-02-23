# AutoHeart
YouTubeのハートボタンを自動で押してくれるツール
![スクリーンショット 2023-02-13 17 52 06](https://user-images.githubusercontent.com/66210238/218412786-a6049ff0-1261-4423-8b57-df1626b8aaf6.png)

## ダウンロード
[AutoHeart-macos-x64-1.0.1.dmg](https://github.com/kouheisatou/AutoHeart/releases/download/1.0.1/AutoHeart-macos-x64-1.0.1.dmg)  
[AutoHeart-macos-arm64-1.0.1.dmg](https://github.com/kouheisatou/AutoHeart/releases/download/1.0.1/AutoHeart-macos-arm64-1.0.1.dmg)  
[AutoHeart-windows-x64-1.0.1.zip](https://github.com/kouheisatou/AutoHeart/releases/download/1.0.1/AutoHeart-windows-x64-1.0.1.zip)  
[免責事項]  
当ソフトウェアに起因するいかなる損害に対しても開発者は責任を負いません。自己責任でお願いします。ダウンロードした場合はこれに同意したとみなします。

## 操作方法
### 1. 自動クリック領域を設定  
![1](https://user-images.githubusercontent.com/66210238/218418354-2a329719-74af-438f-a274-9e6350b77a56.gif)

### 2. クリック対象画像をキャプチャ  
![2](https://user-images.githubusercontent.com/66210238/218418326-e21f7947-b412-4251-9478-55bb7cb528e7.gif)

### 3. 画像認識テスト  
テストモードをONにして対象画像を正常に認識しているか確認する  
BoundingBoxをクリックすると、そのパラメータの詳細が見ることができる  
![3](https://user-images.githubusercontent.com/66210238/218418294-9450f7db-985c-45c1-8227-e7f914c5f111.gif)

### 4. (Option) パラメータを変更  
3でうまく対象を認識しない場合、パラメータを調節  
`重み閾値` : 1に近づくほど判定が厳しくなる  
`重み勾配許容度` : 0に近づくほど判定が厳しくなる  
![スクリーンショット 2023-02-13 17 58 02](https://user-images.githubusercontent.com/66210238/218414240-67651df5-5184-4a70-9c79-e53bc59af814.png)

### 5. 自動クリック開始  
![5](https://user-images.githubusercontent.com/66210238/218418261-8214663d-6920-49b3-85ed-d36a13beb8ac.gif)

### 6. 自動クリック終了  
自動クリック領域の外にマウスカーソルを持っていくと終了  
![6](https://user-images.githubusercontent.com/66210238/218418237-98cd2439-e369-411f-94fd-0615ab0a69e1.gif)
