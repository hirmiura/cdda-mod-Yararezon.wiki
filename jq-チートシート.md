# cdda 向け [jq](https://stedolan.github.io/jq/) チートシート
## 基本のfind
`find . -name '*.json' -exec jq '.[]' {} +`