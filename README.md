# Christmas Window — Mira 圣诞冬窗主题

适用于 Mira 的深色圣诞冬夜主题插件（当前版本 `0.3.5`）。纯主题配置与本地资源，不声明权限、不执行脚本、无网络请求。

## 主题特性

- **柔和无闪烁动态雪景**：三层纯圆雪点（远景细雪、中景粉雪、近景柔焦），`720×450`、300 帧、统一 `33ms`/帧（约 `30.3fps`，`9.9s` 无缝循环），4×4 亚像素平滑位移，全程恒定亮度无闪烁；移动端与“减少动态效果”模式下自动使用静态图 `winter-still.png`。
- **冬夜松影与顶部微光**：整窗静态松影夜空背景（`winter-window.png`）搭配对话区顶部缓慢呼吸的虚焦彩灯微光。
- **冰透高光细边**：`surfaceOpacity: 0.8`、`--th-window: "transparent"`、`style.depth: "flat"`，配合冰白半透明细边（`--edge-*`）、鼠标边缘高光（`motion.pointer: "light"`，雪白 + 暖金）与输入框运行流光（`motion.run: "beam"`）。左侧导航栏保持不透明以保证小圆点裁切清晰。

> **说明**：Mira 原生主题接口只支持配色、透明度、背景图片/动图及内置动效，不支持自定义 CSS/JS 或局部元素装饰，因此不包含气泡/输入框顶部积雪、羽状结霜玻璃贴图或鼠标吹雪交互。

## 安装方法

### 方法一：在 Mira 中从 GitHub 直接安装

1. 打开 Mira 左侧 **插件（Plugins）** › **Mira 插件** › **添加**。
2. 填入仓库地址：`31Kyle/mira-christmas-window`（或 `https://github.com/31Kyle/mira-christmas-window`）。
3. 确认安装完成后，前往 **设置 › 外观与语言**，在深色主题中选择 **Christmas Window**。

### 方法二：从本地文件夹安装

1. 克隆仓库或下载 ZIP 并解压：
   ```bash
   git clone https://github.com/31Kyle/mira-christmas-window.git
   ```
2. 打开 Mira 左侧 **插件（Plugins）** › **Mira 插件** › **添加你自己的（Add your own）** › **从本地文件夹添加（Add from local folder）**，选中解压后的 `mira-christmas-window` 目录。
3. 前往 **设置 › 外观与语言**，在深色主题中选择 **Christmas Window**。

### 卸载或切回

1. 在 **设置 › 外观与语言** 中切换到其他主题。
2. 在 **插件 › Mira 插件** 列表中卸载 `christmas-window`。

## 目录结构

```text
plugin.json
pro.mira/
  themes/christmas-window.json
  assets/winter-snow.webp
  assets/winter-still.png
  assets/winter-window.png
```
