# tessera

個人用の小さな道具の置き場。

| パス | 内容 |
|---|---|
| `databricks-dev-harness/migrate-from-zip-0.10.0.mjs` | ハーネス 0.10.0 の ZIP をそのまま使ったフォルダーから、自分で作ったファイルだけを new-project で作った新しい案件へ写す。`--apply` を付けるまで何も書かない |

## 取り出し方

```bash
gh repo clone torazy/tessera
```

1 ファイルだけなら:

```bash
gh api repos/torazy/tessera/contents/<パス> -H "Accept: application/vnd.github.raw" > <ファイル名>
```
