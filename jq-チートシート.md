# cdda 向け [jq](https://stedolan.github.io/jq/) チートシート
## 基本のfind
`find . -name '*.json' -exec jq '.[]' {} +`

## 魔法を抽出
`find . -name '*.json' -exec jq '.[] | select(.type != null) | select(.type == "SPELL")' {} + | jq -s | less`