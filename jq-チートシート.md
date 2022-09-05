# cdda 向け [jq](https://stedolan.github.io/jq/) チートシート
## 基本のfind
```sh
find . -name '*.json' -exec jq '.[]' {} +
```

## 魔法を抽出
```sh
find . -name '*.json' -exec jq '.[] | select(.type != null) | select(.type == "SPELL")' {} + | jq -s | less
```

## 繁殖力のやばい真菌の行動を消す
```sh
find . -name '*.json' -exec jq '.[] | select(has("special_attacks"))' {} + \
    | jq 'select(.special_attacks | length >= 1)' \
    | jq 'select(.special_attacks[] | arrays | .[0] | test("^(FUNGAL_TRAIL|FUNGUS_HAZE|PLANT)$"))' \
    | jq '{ id: .id, "copy-from": .id, type: .type, name: .name, delete: { special_attacks: [ .special_attacks[][0] ]} }' \
    | jq -s | less
```
* 1行目 special_attacksを持っているのを抜き出す
* 2行目 special_attacksの中身があるやつだけ抜き出す
* 3行目 special_attacksの配列の中から、配列の要素のみ抜き出して(arrays)、FUNGAL_TRAIL|FUNGUS_HAZE|PLANTを持つものを抜き出す
* 4行目 modに使うjsonを生成する(不完全なので要チェック)

本当は3行目でマッチしたのを4行目で使いたかったけど端折った