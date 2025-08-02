## セットアップ手順

### mise初期化

```
mise use node@22
mise use bun@latest
mise use foundry@latest
```

### Bunプロジェクト初期化

```
bun init
```
Blank選択

### Foundryプロジェクト初期化

```
forge init contracts --no-git
```

### Bunプロジェクト依存関係インストール
```
bun add viem
bun add -d @biomejs/biome typescript @types/bun
```

### Foundryプロジェクト依存関係インストール
```
cd contracts
forge install OpenZeppelin/openzeppelin-contracts --no-git
```

### Biome初期化
```
bun x @biomejs/biome init
```

#### bioime.jsonの変更点

```
"formatter": {
    "enabled": true,
    "indentStyle": "space",
    "indentWidth": 2
},
```
- tab -> spaceに変更
- indentWidth: 2を追加

```
"files": {
    "includes": ["src/**/*.ts", "*.json"],
    "ignoreUnknown": false
},
```
- includes追加

### tsconfig.jsonの変更点
```
{
  "compilerOptions": {
    // Environment setup & latest features
    "lib": ["ESNext"],
    "target": "ESNext",
    "module": "Preserve",
    "moduleDetection": "force",
    "allowJs": true,

    // Bundler mode
    "moduleResolution": "bundler",
    "allowImportingTsExtensions": true,
    "verbatimModuleSyntax": true,
    "noEmit": true,

    // Best practices
    "strict": true,
    "skipLibCheck": true,
    "noFallthroughCasesInSwitch": true,
    "noUncheckedIndexedAccess": true,
    "noImplicitOverride": true,

    // Some stricter flags (disabled by default)
    "noUnusedLocals": false,
    "noUnusedParameters": false,
    "noPropertyAccessFromIndexSignature": false,

    // 追加
    "types": ["@types/bun"],
    "resolveJsonModule": true,
    "esModuleInterop": true,
    "forceConsistentCasingInFileNames": true,
    "isolatedModules": true
  },
  // 追加
  "include": ["src/**/*"],
  "exclude": ["node_modules", "contracts", "dist", "**/*.test.ts"]
}
```
- "jsx": "react-jsx"を削除（reactを使わないため）
- //追加 以下を追加

### foundry.tomlの変更点
```
[rpc_endpoints]
hyperliquid = "https://rpc.hyperliquid.xyz/evm"
hyperliquid_testnet = "https://rpc.hyperliquid-testnet.xyz/evm"
```
上記を追記

### contracts/ に.gitignoreを追加
```
cache/
out/

lib/

broadcast/
!/broadcast
/broadcast/*/31337/
/broadcast/**/dry-run/

.env
```
特にlib/ はnode_modules/ に相当するので追加必須