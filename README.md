# 俄罗斯方块 (Tetris)

一个使用纯 HTML、CSS 和 JavaScript 实现的俄罗斯方块游戏，无需任何构建工具，直接在浏览器中打开即可游玩。

## 在线试玩

访问 GitHub Pages 即可在线游玩：

> https://songyagu818.github.io/html-tetris

（若尚未启用 Pages，可双击 `index.html` 在本地运行。）

## 功能特性

- 🎮 完整的俄罗斯方块基础玩法：移动、旋转、加速下落、直接落下
- 👀 下一个方块预览
- 📈 等级系统与下落加速，每消 10 行升一级
- 🏆 计分系统：单行 100、双行 300、三行 500、四行 800，等级越高得分倍率越高
- ⏸️ 暂停 / 继续
- 🔄 游戏结束后按 R 重新开始
- 📱 响应式布局，支持移动端显示

## 操作说明

| 按键 | 功能 |
|------|------|
| ← / → | 左右移动 |
| ↑ | 旋转方块 |
| ↓ | 加速下落 |
| 空格 | 直接落下（Hard Drop） |
| P | 暂停 / 继续 |
| R | 重新开始 |

## 本地运行

```bash
git clone https://github.com/songyagu818/html-tetris.git
cd html-tetris
# 直接双击 index.html 或在浏览器中打开
```

## 技术说明

- 使用 HTML5 Canvas 绘制游戏画面
- 内置 7 种标准四格骨牌（I、O、T、S、Z、J、L）
- 实现了基础踢墙（Wall Kick）
- 所有代码集成在单个 `index.html` 文件中，方便部署与分享

## 许可证

MIT License
