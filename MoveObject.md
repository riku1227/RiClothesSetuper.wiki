## 説明
服側にあるオブジェクトをアバター側に移動させるオプションのときに使用されるクラス  

## 構造
| キー | 値 | 必須/任意 | 説明 |
| :-------------: | :--------: | :--------: | :------------- |
| from | 文字列 | 必須 | 移動させる服側のオブジェクトを設定します<br>オブジェクトの中にあるオブジェクトなどは'/'を使用してフルパスで指定します |
| to | 文字列 | 必須 | 移動先のアバター側のオブジェクトを設定します<br>オブジェクトの中にあるオブジェクトなどは'/'を使用してフルパスで指定します |

## 例

* 服側の`Armature/hips/cloth_skirt_bone`をアバター側の`Armature/hips`の中に入れる
```jsonc
{
  "from": "Armature/hips/cloth_skirt_bone",
  "to": "Armature/hips"
}
```

* 服側の`example_object`をアバター側の`Armature/hips/spine/neck/head`の中に入れる
```jsonc
{
  "from": "example_object",
  "to": "Armature/hips/spine/neck/head"
}
```