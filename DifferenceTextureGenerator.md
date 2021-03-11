## 説明  
差分テクスチャのリストを定義するクラスです  
DifferenceTexture.jsonに書きます  

## 構造
| キー | 値 | 必須/任意 | 説明 |
| :-------------: | :--------: | :--------: | :------------- |
| version | 数値 | 必須 | DifferenceTextureGeneratorのバージョン<br>このバージョンによって処理内容が変わったりします<br>現在の最新バージョンは2です |
| name | 文字列 | 不使用 | 現在最新のV2では使用されません |
| base_path | 文字列 | 任意 | difference_texture_listで使用するテクスチャの入力/出力のベースパスを設定します<br>指定するパスのベースパスはDifferenceTexture.jsonがあるフォルダになります<br>指定しなかった場合のベースパスはDifferenceTexture.jsonがあるフォルダになります |
| difference_texture_list | 配列(DifferenceTexture) | 必須 | 差分テクスチャを定義する |

## 例
**説明用にコメントを書いています、本来はJSONファイルにコメントは書けません**  
**RiClothes Setuperの場合読み込み時に正常に読み込めず、エラーが出ます**  

```
cloth_folder/ ← base_path
  texture/
  prefab/
    cloth.prefab
    DifferenceTexture.json
```
```jsonc
{
  "version": 2,
  "base_path": "../"
  "difference_texture_list": [
    { /* DifferenceTexture */ },
    { /* DifferenceTexture */ },
    { /* DifferenceTexture */ }
  ]
}
```