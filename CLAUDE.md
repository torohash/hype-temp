## 開発時のコード品質管理ルール

### 編集後の必須作業

**TypeScriptファイル編集後：**
```bash
bun run check:fix
```

**Solidityファイル編集後：**
```bash
bun run sol:fmt
```

**両方編集した場合：**
```bash
bun run fmt:all
```

### コミット前の確認
```bash
bun run lint:all  # エラーが出たら修正必須
```