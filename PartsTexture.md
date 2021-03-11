## 説明
パーツで使用されるリストのテクスチャ名とテクスチャのパスを定義します  

## 構造
| キー | 値 | 必須/任意 | 説明 |
| :-------------: | :--------: | :--------: | :------------- |
| name | 文字列 | 必須 | テクスチャの名前を設定します<br>名前を複数言語に対応する場合はここにキーを書いてください |
| texture_path | 文字列 | 必須 | 読み込むテクスチャのパスを設定します<br>ベースパスはDifferenceTexture.jsonで設定していた場合はそのパスが<br>設定していなかった場合はDifferenceTexture.jsonがあるフォルダになります |

## 例
```
cloth_folder/ ← DifferenceTextureGenerator.base_path
  texture/
    diff_tex/
      cloht_base/
        black.png ←
        white.png ←
    cloth.png
  prefab/
    cloth.prefab
    DifferenceTexture.json
```

```jsonc
{
  "name": "黒色",
  "texture_path": "texture/diff_tex/cloht_base/black.png"
},
{
  "name": "白色",
  "texture_path": "texture/diff_tex/cloht_base/white.png"
}
```