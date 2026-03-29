# Codex 主题合集

将 Codex UI 的所有官方主题移植到 VS Code。每个主题均忠实还原了 Codex 主题系统中的强调色、背景色、差异对比色以及技能高亮色。

## 包含主题

| 主题名称 | 类型 |
|---|---|
| Codex — Everforest Light | 浅色 |
| Codex — Everforest Dark | 深色 |
| Codex — One Dark Pro | 深色 |
| Codex — Dracula | 深色 |
| Codex — Solarized Light | 浅色 |
| Codex — Solarized Dark | 深色 |
| Codex — Monokai | 深色 |
| Codex — GitHub Light | 浅色 |
| Codex — GitHub Dark | 深色 |
| Codex — Nord | 深色 |
| Codex — Catppuccin Latte | 浅色 |
| Codex — Catppuccin Mocha | 深色 |
| Codex — Gruvbox Light | 浅色 |
| Codex — Gruvbox Dark | 深色 |
| Codex — Tokyo Night | 深色 |
| Codex — Tokyo Night Storm | 深色 |
| Codex — Rosé Pine | 深色 |
| Codex — Rosé Pine Dawn | 浅色 |
| Codex — Ayu Dark | 深色 |
| Codex — Ayu Light | 浅色 |

## 安装与激活

### 方式一：从 VSIX 安装
1. 下载 `.vsix` 文件
2. 打开 VS Code，按 `Ctrl+Shift+P`，输入 **Extensions: Install from VSIX**
3. 选择下载的文件完成安装

### 方式二：开发调试
1. 克隆本仓库
2. 在 VS Code 中打开项目目录
3. 按 `F5` 启动扩展开发宿主

### 切换主题
1. 按 `Ctrl+Shift+P`（macOS 为 `Cmd+Shift+P`）
2. 输入 **首选项：颜色主题**
3. 搜索 **Codex** 并选择任意主题

## 主题颜色覆盖范围

每个主题均完整覆盖以下区域：

- 编辑器背景、前景、选中高亮、查找匹配
- 活动栏、侧边栏、状态栏、标题栏
- 标签页（含活跃边框强调色）
- 终端 ANSI 颜色（16色完整映射）
- 差异编辑器（新增 / 删除）
- 行号槽指示器
- 语法 Token 颜色 + 语义高亮

## 参考 Codex 配置示例

```json
{
  "codeThemeId": "everforest",
  "theme": {
    "accent": "#93b259",
    "contrast": 100,
    "ink": "#5c6a72",
    "surface": "#fdf6e3",
    "semanticColors": {
      "diffAdded": "#8da101",
      "diffRemoved": "#f85552",
      "skill": "#df69ba"
    }
  },
  "variant": "light"
}
```

## 打包发布

```bash
npm install -g vsce
vsce package
```

## 免责声明

本项目为非官方社区作品，与 OpenAI 及任何原始主题作者均无关联。所有主题名称仅用于描述性目的。各主题的原始配色方案归其各自作者所有，本项目仅对颜色数据进行 VS Code 格式适配，以 MIT 协议开源发布。

## 许可证

MIT License — 详见 [LICENSE](./LICENSE) 文件。
