

https://github.com/user-attachments/assets/7a95ba3f-16dc-4d65-83b0-929d0207297a




https://github.com/user-attachments/assets/3b7d3fee-c734-4bf1-9dba-c539cb2899a6



https://github.com/user-attachments/assets/b2599356-4ac2-4d5c-bd9f-fe742383cd22



https://github.com/user-attachments/assets/5d504aa9-735e-4d43-b188-9d29492de5b1



https://github.com/user-attachments/assets/ded21973-2994-4c1a-9077-c3fd8de81237



Uploading hamster-preview.mp4…

# 制作動画アーカイブ

完成したMP4を作品の種類ごとに保管します。フォルダを開いて作品を選ぶと、ファイル画面の **Download raw file** から元の動画をダウンロードできます。

## 作品を探す

[AIアニメ](./動画/AIアニメ/)　｜　[動物アニメ](./動画/動物アニメ/)

```text
動画/
├── AIアニメ/
└── 動物アニメ/
    └── 作品名.mp4
```

動物の種類ごとにサブフォルダを作らず、`動画/動物アニメ/` にMP4を直接保存します。上の `作品名.mp4` はファイル名の例です。

## 動画を追加する

1. 外付けSSDの `E:\創作\成果物` にMP4を書き出します。
2. 書き出しが終わったら Ubuntu（WSL）で `douga` を実行します。
3. 保存する動画を番号で選びます。複数なら `1,3` のように入力します。
4. 保存先を選び、表示されたファイル名とフォルダを確認します。`y` で実行、空欄のまま Enter で中止できます。

同じ操作で選んだ動画はすべて同じフォルダに入ります。保存先が異なる場合は、フォルダごとに分けて実行します。

| 操作 | WSLのコマンド |
| --- | --- |
| 動物アニメの保存先を確認する（送信なし） | `douga --dry-run --animal` |
| 動物アニメに追加する動画を番号で選ぶ | `douga --animal` |
| AIアニメに追加する動画を番号で選ぶ | `douga --ai` |
| GitHubの直下にあるMP4を選んで振り分ける | `douga --move` |

**保存先とファイル名の両方を指定した場合は、確認なしで追加します。** 名前の一部で指定するときは、候補が1本に絞れた場合だけ追加できます。既存動画の移動には必ず確認があります。

- SSDの元動画は変更しません。対象は「成果物」直下の空でないMP4で、1本あたり100 MiBまでです。
- 同じ名前の動画は上書きしません。編集版は `_v2.mp4` などの別名で保存します。
- 保存後は「保存完了」に続くリンクから変更内容を確認できます。

<details>
<summary>初回設定・コマンドの更新</summary>

WSLで Python 3、Git、GitHub CLI を用意し、`douga-direct.py` を `E:\創作\成果物` に置きます。

```bash
sudo apt update
sudo apt install -y python3 git gh
python3 "/mnt/e/創作/成果物/douga-direct.py" --setup
export PATH="$HOME/.local/bin:$PATH"
```

ログインを求められたらGitHubで認証します。設定時にはフォルダとREADMEの変更予定が表示されます。旧バージョンで作成した動物別フォルダ内のMP4が移動候補に含まれる場合は、移動先も確認してから `y` を入力します。同名のファイルが移動先にある場合は、元の場所に残ります。

</details>
