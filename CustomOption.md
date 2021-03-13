## 説明
カスタムオプションを定義するクラスです  
オプションの名前やタイプなどを書きます  

## 構造
| キー | 値 | 必須/任意 | 説明 |
| :-------------: | :--------: | :--------: | :------------- |
| name | 文字列 | 必須 | オプションの名前を設定します<br>名前を複数言語に対応する場合はここにキーを書いてください |
| description | 文字列 | 必須 | オプションの説明を書く場所です '\n'で改行することができます<br>説明複数言語に対応する場合はここにキーを書いてください |
| visible_option | 真偽値 | 任意 | オプションをUIに表示するかどうかを設定します<br>表示されないだけで通常通り処理はされます<br>ボーン関係の処理などの必須処理に使用されます<br>デフォルトはtrue(UIに表示)です |
| option_type | 文字列 | 必須 | オプションのタイプを設定します<br>toggle: オン/オフの設定ができるタイプのオプションです<br>grid: 複数選択肢の中から一つを選択するタイプのオプションです |
| is_check | 真偽値 | 任意 | オプションがデフォルトでチェックされているかどうかを設定します<br>オプションタイプがtoggleの時に使用されます |
| select | 数値 | 任意 | オプションのどのグリッドがデフォルトで選択されているかを設定します<br>0が一番最初になります<br>オプションタイプがgridの時に使用されます<br>デフォルトは0です |
| grid_list | 配列([CustomGridOption](https://github.com/riku1227/RiClothesSetuper/wiki/CustomGridOption)) | 任意 | グリッドの中身を設定します<br>オプションタイプがgridの時に使用されます |
| display_apply_button | 真偽値 | 任意 | オプションに適用ボタンを表示するかどうかを設定します<br>※詳しくは下に書いています<br>デフォルトはfalseです |
| apply_filter_is_avatar_object | 真偽値 | 任意 | 適用フィルターのオブジェクトがアバターに<br>デフォルトであるオブジェクトかどうかを設定します<br>falseの場合は自動的にIDが付与されます<br>デフォルトはfalse(服側のオブジェクト)です |
| apply_filter | 配列(文字列) | 任意 | 適用ボタンを表示する条件を設定します<br>※詳しくは下に書いています<br>display_apply_buttonをtrueにしたときに使用されます |
| operation_list | 配列([CustomOperation](https://github.com/riku1227/RiClothesSetuper/wiki/CustomOperation)) | 必須 | オプションで実行される処理を設定します |

## display_apply_button / apply_filterについて
display_apply_buttonとapply_filterはセットで使用されます  
display_apply_buttonをtrueにした場合apply_filterを使用して適用ボタンを表示するかどうかを判定します  
  
適用ボタンを表示するようにすることで、服を導入した後からでも一部オプションを変更することができるようになります  
主にマテリアルの設定で使用します  

## 画像
![setuper_option_type](https://user-images.githubusercontent.com/17927874/110307268-0ed57880-8042-11eb-8aa2-d5f5c3cf0b99.png)  

## 関連リンク
* [ExpandOption](https://github.com/riku1227/RiClothesSetuper/wiki/ExpandOption)
  * 服の独自オプションを定義するクラス
  * CustomOptionが使用される
* [CustomGridOption](https://github.com/riku1227/RiClothesSetuper/wiki/CustomGridOption)
  * グリッドオプションのを定義するクラス
  * CustomOptionで使用する
* [CustomOperation](https://github.com/riku1227/RiClothesSetuper/wiki/CustomOperation)
  * オプションの処理を定義するクラス
  * CustomOptionで使用する
  
## 例
**説明用にコメントを書いています、本来はJSONファイルにコメントは書けません**  
**RiClothes Setuperの場合読み込み時に正常に読み込めず、エラーが出ます**  

* トグルオプション (デフォルトでチェックが付いている)
```jsonc
{
  "name": "トグルオプション",
  "description": "オプションの説明",
  "option_type": "toggle",
  "is_check": true,
  "operation_list": [
    { /* CustomOperation */ },
    { /* CustomOperation */ }
  ]
}
```

* トグルオプション (非表示/デフォルトでチェックされている)
  * 非表示オプションの場合デフォルトでチェックを入れないとそのオプションは実行されない
```jsonc
{
  "name": "トグルオプション",
  "description": "オプションの説明",
  "option_type": "toggle",
  "is_check": true,
  "operation_list": [
    { /* CustomOperation */ },
    { /* CustomOperation */ }
  ]
}
```

* グリッドプション
```jsonc
{
  "name": "グリッドオプション",
  "option_type": "grid",
  "select": 0,
  "grid_list": [
    { /* CustomGridOption */ },
    { /* CustomGridOption */ },
    { /* CustomGridOption */ }
  ]
  "operation_list": [
    { /* CustomOperation */ },
    { /* CustomOperation */ }
  ]
}
```

* グリッドプション(適用ボタンを表示)
  * example_clothというオブジェクトかexample_cloth_hatというオブジェクトが入力されたアバターにあれば適用ボタンを表示する
```jsonc
{
  "name": "グリッドオプション",
  "option_type": "grid",
  "select": 0,
  "display_apply_button": true,
  "apply_filter": [
    "example_cloth",
    "example_cloth_hat"
  ],
  "grid_list": [
    { /* CustomGridOption */ },
    { /* CustomGridOption */ },
    { /* CustomGridOption */ }
  ]
  "operation_list": [
    { /* CustomOperation */ },
    { /* CustomOperation */ }
  ]
}
```