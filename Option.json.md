## 説明
このドキュメントはExpand Option version: 2 の情報です  
Expand Optionを書くファイル  
服独自のオプションを定義することができます  

## 読み込み
OptionPath.jsonで`option_json_path`を指定した場合は、そのパスにあるファイルを読み込みます  
OptionPath.jsonで`base_path`を指定した場合は、ベースパスのフォルダにあるOption.jsonもしくはベースパスのフォルダにある"RiClothesSetuper/"フォルダの中にあるOption.jsonを読み込みます  

OptionPath.jsonを使用しなかった場合もしくは`option_json_path`と`base_path`を指定しなかった場合は  
プレハブがあるフォルダにあるOption.jsonもしくはプレハブがあるフォルダに有る"RiClothesSetuper/"フォルダの中にあるOption.jsonを読み込みます

## 構造
リファレンスの[ExpandOption](https://github.com/riku1227/RiClothesSetuper/wiki/ExpandOption)を参照してください  

## 関連リンク
* [ExpandOption](https://github.com/riku1227/RiClothesSetuper/wiki/ExpandOption)
  * 服の独自オプションを定義するクラス

## 例
```jsonc
{
  "version" 2
  "id": "example_cloth_id",
  "custom_options": [
    {
      "name": "不要なオブジェクトを削除する",
      "description": "'cloth'と'shoes'削除します",
      "option_type": "toggle",
      "is_check": true,
      "operation_list": [
        {
          "operation_type": "DELETE_OBJECT",
          "is_avatar_object": "true",
          "target_object_list": [
            "cloth",
            "shoes"
          ]
        }
      ]
    },
    {
      "name": "帽子の位置",
      "option_type": "grid",
      "select": 0,
      "grid_list": [
        {
          "name": "左",
          "operation_list": [
            {
              "operation_type": "DELETE_OBJECT",
              "target_object_list": [
                "hat_right"
              ]
            }
          ]
        },
        {
          "name": "右",
          "operation_list": [
            {
              "operation_type": "DELETE_OBJECT",
              "target_object_list": [
                "hat_left"
              ]
            }
          ]
        },
        {
          "name": "無し",
          "operation_list": [
            {
              "operation_type": "DELETE_OBJECT",
              "target_object_list": [
                "hat_right",
                "hat_left"
              ]
            }
          ]
        }
      ]
    }
  ]
}
```