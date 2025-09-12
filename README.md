# README.md

# macOS Display Rotator

macOS で **外部ディスプレイをコマンド/Alfred から即回転** できる小さなツールです。  
[displayplacer](https://github.com/jakehilborn/displayplacer) の「現在の並びコマンド」を利用し、**対象ディスプレイの設定句だけ `degree:` を書き換えて実行**するため、解像度や座標の欠落で失敗しにくいのが特徴です。

- `rotate 90` → 外部ディスプレイを縦
- `rotate 0`  → 外部ディスプレイを横に戻す
- Contextual / Persistent / Serial ID のいずれでも指定可能
- 内蔵ディスプレイを回したい場合は必ず `--builtin` を明示

---

## インストール

```bash
brew install displayplacer
git clone https://github.com/<yourname>/macos-display-rotator.git
cd macos-display-rotator
chmod +x bin/disp-rotate
sudo ln -s "$PWD/bin/disp-rotate" /usr/local/bin/disp-rotate
```

## 使い方

```
rotate 90        # 外部ディスプレイを縦に
rotate 0         # 外部ディスプレイを横に戻す
rotate --serial s1161 90
rotate --persistent 8DF25340-... 270
rotate --contextual 5 180
rotate --builtin 90   # 内蔵ディスプレイを縦（機種によっては再起動後に反映）
```

- 角度だけを指定した場合（例: rotate 90）は 外部ディスプレイ が対象になります。
- 内蔵ディスプレイを回転させたい場合は、必ず --builtin を明示してください。

## Alfred Workflow のインストール

1. [最新のReleaseページ](https://github.com/kichinosukey/macos-display-rotator/releases/latest) から
   `Rotate Display.alfredworkflow` をダウンロード
2. ダブルクリックして Alfred にインポート
3. `rot 90` のように入力して実行できます