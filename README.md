# 此生何解 · Life Unwritten

人生没有标准答案，选择会有回响。

关于财富、关系与自我成长的人生模拟游戏。当前入口已同步本地最新版，包含可配置开局、水墨背景、按选项区分的过场动画、住房与伴侣状态、实际加分预览、成长路线结局、存档和分享重播。

## 使用

直接打开 `game/standalone.html` 即可离线游玩，无需安装依赖。React/Vite 入口仍可这样运行：

```sh
npm ci
npm run dev
```

`npm run build` 自动从 `game/` 生成最新页面，再完成类型检查与 Vite 构建，输出仍为 `dist/`。

## 开发与验证

```sh
npm test             # 原 Vitest 与独立游戏测试
npm run test:game    # 独立游戏的28项回归测试
npm run build:game   # 生成单文件并同步 public 入口
```

规则及兼容性边界见 [game/README.md](game/README.md)，接入方式见 [docs/INTEGRATED-GAME.md](docs/INTEGRATED-GAME.md)。原 React/Vite 模块和历史测试保留，旧入口位于 `src/LegacyApp.tsx`。存档仅保存在各浏览器本地；旧 React 版与独立游戏的分享格式不同。
