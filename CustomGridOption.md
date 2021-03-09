## 説明  
グリッドオプションのを定義するクラスです  
オプションの名前や処理などを書きます

## 構造  
| キー | 値 | 必須/任意 | 説明 |
| :-------------: | :--------: | :--------: | :------------- |
| name | 文字列 | 必須 | グリッドオプションの名前を設定します<br>名前を複数言語に対応する場合はここにキーを書いてください |
| operation_list | 配列([CustomOperation](https://github.com/riku1227/RiClothesSetuper/wiki/CustomOperation)) | 必須 | オプションで実行される処理を設定します |

## 関連リンク
* [CustomOption](https://github.com/riku1227/RiClothesSetuper/wiki/CustomOption)
  * カスタムオプションを定義するクラス
  * CustomGridOptionが使用される
* [CustomOperation](https://github.com/riku1227/RiClothesSetuper/wiki/CustomOperation)
  * オプションの処理を定義するクラス
  * CustomGridOptionで使用する

## 例
**説明用にコメントを書いています、本来はJSONファイルにコメントは書けません**  
**RiClothes Setuperの場合読み込み時に正常に読み込めず、エラーが出ます**  
```jsonc
{
  "name": "グリッドオプション",
  "operation_list": [
    { /* CustomOperation */ },
    { /* CustomOperation */ },
    { /* CustomOperation */ }
  ]
}
```