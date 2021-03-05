# OptionPath.json
## 説明
Expnad Optionを書いているファイルへのパスなど、それぞれの機能に使用するファイルへのパスを記入します  

## 読み込み
服のプレハブを置いてあるフォルダもしくは  
プレハブを置いてあるフォルダにある"RiClothesSetuper/"フォルダの中にある  
* path.json
* Path.json
* option_path.json
* OptionPath.json
* file_path.json
* FilePath.json
という名前のファイルを読み込みます
### 例
プレハブ直下にOptionPathを置く場合
* example_folder/
  * Cloth.prefab
  * OptionPath.json

RiClothesSetuper/の中にOptionPathを置く場合
* exmaple_folder/
  * RiClothesSetuper/
    * Path.json
  * Cloth.prefab

## 構造
詳しくはリファレンスのOptionPathを参照してください  
パスは相対パスで指定します  
指定するパスのベースパスはそのプレハブがあるフォルダになります

### 例
**説明用にコメントを書いています、本来はJSONファイルにコメントは書けません**  
**RiClothes Setuperの場合読み込み時に正常に読み込めず、エラーが出ます**
```jsonc
{
  /*
  * example_folder/
  *   | Cloth.prefab
  *   | OptionPath.json
  * Option.json ← このファイルが読み込まれる
  */
  "option_json_path": "../Option.json",

  /*
  * example_folder/
  *   | setuper_resources/
  *       | LanguageFolder/ ← このフォルダが読み込まれる
  *   | Cloth.prefab
  *   | OptionPath.json
  */
  "language_dir_path": "setuper_resources/LanguageFolder/"
}
```