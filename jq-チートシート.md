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