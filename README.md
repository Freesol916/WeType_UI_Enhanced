<div align="center">
<img src="./assets/icon.png" width="120px"/>

# WeType UI Enhanced (Community Enhanced Fork)

基于 [NEORUAA/WeType_UI_Enhanced](https://github.com/NEORUAA/WeType_UI_Enhanced)（`1.31.0`）和 [Hobjl-lian/WeType_UI_Enhanced](https://github.com/Hobjl-lian/WeType_UI_Enhanced)（`1.29.0-enhanced.1`）二次开发的社区增强分支。<br/>
在完整保留原版微信输入法界面美化、SF Pro 排版与 MIUI 全面屏解锁的基础上，进一步打磨了 **iOS 键盘细节质感、完整迷你键盘实时预览、自定义背景图、字体定制与剪贴板增强**。

<p align="center">

![Upstream](https://img.shields.io/badge/Upstream-1.31.0-2B9BF0)
![Android 12 or later](https://img.shields.io/badge/Android-12%2B-3DDC84?logo=android&logoColor=white)
![LSPosed 102](https://img.shields.io/badge/LSPosed-Modern_API_102-5C6BC0)
![Jetpack Compose](https://img.shields.io/badge/UI-Jetpack%20Compose-blue)
![License](https://img.shields.io/badge/License-AGPLv3-orange)

</p>
</div>

---

## 版本来源

本仓库是 `WeType UI Enhanced` 的社区增强分支，明确基于以下两个项目：

- **核心上游**：[NEORUAA/WeType_UI_Enhanced](https://github.com/NEORUAA/WeType_UI_Enhanced) `1.31.0`，提供微信输入法界面美化的基础实现、SF Pro/SF Symbols 适配、通用玻璃材质、系统材质适配与全部核心 hook。
- **自用增强基线**：[Hobjl-lian/WeType_UI_Enhanced](https://github.com/Hobjl-lian/WeType_UI_Enhanced) `v1.29.0-enhanced.1`，提供本分支保留的完整迷你键盘预览、自定义背景图、边缘高光三档、按键微投影、功能键材质区分、字体粗细、剪贴板增强和一键重启输入法等功能。

当前版本 `1.31.0-enhanced.1` 将上述 `1.29.0-enhanced.1` 的增强功能移植到 `NEORUAA` 的 `1.31.0` 核心上，并接入上游的染色玻璃、溢边高光和 Miuix OS4 Glass 设置页。

---

## 本分支相对上游新增与优化

### 1. iOS 键盘细节质感增强
- **边缘高光三档风格（浅/深色独立）**：
  - **清透玻璃（默认）**：使用上游的染色玻璃溢边高光，让描边与投影自然延伸到键盘上沿，同时保持键盘高度和触控区域不变；
  - 支持 **清透玻璃描边三档**（极淡 / 标准 / 清晰），也可自由切换 **纯高光** 或 **原版阴影**；非清透风格继续使用自用版的高光/阴影绘制器。
- **iOS 按键底部 1dp 实体微投影（浅/深色独立）**：
  - 采用 `clipOutPath` 抠出键帽主体，仅在按键底边紧贴弧度绘制无模糊实体落影，半透明键帽内部完全不染灰；
  - 支持独立开关及 `0% ~ 200%` 强度调节。
- **功能键双层材质区分（浅/深色独立）**：
  - 参照 iOS 键盘视觉层次，自动将删除、Shift、123、符号等功能键相对字母键压深并微调冷灰通透度；
  - 支持独立开关及 `0% ~ 200%` 对比强度调节。
- **字体定制与主次字重层次**：
  - 支持开关 **跟随系统字体**；
  - 关闭跟随系统字体时，支持利用内置 SF Pro 可变字体的 `wght` 轴调节 **内置字体粗细（300 ~ 700）**；
  - 自动对功能键文字/SF 图标及双层标点次要角标降低一档字重，拉开主次层次。
- **自定义键盘背景图片**：
  - 支持相册选图、可视化裁剪、不透明度、模糊度、浅/深色模式遮罩压暗与填充模式调节。

### 2. 设置页与实时预览重构
- **完整迷你 26 键实时预览**：
  - 顶部预览区重做为紧凑完整的迷你键盘（拼音行 + 工具栏图标 + 候选词条 + 26 键 + 功能键 + 品牌色发送键），支持 **壁纸底 / 纯白底 / 纯黑底** 一键切换，所有视觉调节项零延迟实时联动。
- **原生 Miuix 视觉统一**：
  - 多项选择统一使用原生 Miuix `ArrowPreference` + `OverlayDialog` 弹窗，子级参数按需展开；补全中英双语文案。
- **保存后一键重启输入法**：
  - 模块设置保存成功后弹窗提示，确认即可重启微信输入法进程使改动立即生效，无需手动前往系统设置强行停止。

### 3. 剪贴板增强
在设置页「剪贴板」分组中可单独开关（默认开启）：
- **显示跨设备剪贴板**：将跨设备接收内容并入剪贴板历史；
- **解除存留时间限制**：延长未固定内容的存留时间；
- **解除复制字数限制**：放开原字数上限并跳过超限提示。

> 通过宿主字符串常量与结构特征动态定位目标方法/字段，宿主版本不匹配时安全跳过并记录日志，不影响输入法正常运行。

---

## 保留的上游原有特性

### 通用模糊

关闭系统材质时使用 Glasmio 风格染色玻璃。背景色与玻璃底色共用一层，降低背景不透明度会逐渐显出玻璃原色；模糊强度设为 0 时只保留自定义底色和已开启的高光。清透玻璃风格采用上游的溢边高光绘制，描边和投影可以延伸到键盘上方，键盘高度与触控区域保持不变。支持窗口混色的设备还能直接调节模糊底图的明暗和色彩。通用模糊不包含折射。

### 高级材质与液态玻璃

在支持相应系统视效接口的 HyperOS 设备上，可在设置的「外观」分组中启用：

- **高级材质**：采用超级小爱输入法的系统磨砂背景效果，保留模块的自定义平滑圆角。
- **系统液态玻璃**：启用原生玻璃渲染，支持调节折射、厚度、模糊及高光等参数。
- 两项功能默认关闭，需要系统视效处于开启状态；不支持的设备上对应开关不可用。

在支持质感视效的 ColorOS 设备上，开启系统的「视觉模糊」或「流光轮廓」，再在模块中打开「使用 ColorOS 键盘质感视效」并保存。

### 其余上游特性

- 自定义浅色 / 深色模式窗口背景色、按键颜色、透明度、模糊强度、平滑圆角与边缘高光
- 独立设置品牌强调色、候选词强调色、键盘图标颜色、工具栏图标背景透明度、候选词背景透明度/圆角与边距
- 内置 SF Pro 字体与 SF Symbols 语义图标渲染，缺失字形自动回退宿主字体
- HyperOS 高级材质 / 系统液态玻璃与 ColorOS 质感视效适配
- 设置页使用 Miuix OS4 Glass 顶栏与分段控件，并修复输入法 insets
- 恢复 MIUI 原生输入法切换菜单中被隐藏的输入法
- 使用替代字体时关闭 TextView 字体额外留白，修正长按弹窗文字居中
- 修复悬浮键盘叠加面板透底、工具栏编辑时自定义样式丢失、深浅模式强调色串色与工具栏图标透明度不刷新
- 阻止微信输入法热更新
- MIUI / HyperOS 全面屏键盘优化解锁（仅在对应小米系统启用）

---

## 使用要求与安装

- **系统**：Android 12（API 31）及以上
- **框架**：LSPosed 或兼容 Xposed Modern API ≥ 102 的框架
- **宿主**：微信输入法（WeType）

### 安装步骤
1. 前往本仓库 [Releases](https://github.com/Hobjl-lian/WeType_UI_Enhanced/releases) 下载最新模块安装包（`WeType_UI_Enhanced-*-release.apk`）；
2. 安装后在 LSPosed 中启用模块并勾选 **微信输入法** 作用域，重启微信输入法；
3. 通过桌面图标或微信输入法「关于」页点击顶部 Logo 进入设置页调整外观。

> 本仓库 Releases **仅分发开源模块 APK**，不提供任何经修改的闭源输入法客户端安装包。

---

## 本地构建与测试

需要 **JDK 21** 与 Android SDK：

```bash
# 运行全部单元测试
./gradlew :app:testDebugUnitTest

# 构建 Release 模块 APK
./gradlew :app:assembleRelease
```

构建产物位于 `app/build/outputs/apk/release/`。

---

## 开源致谢与许可

- 衷心感谢核心上游 **[NEORUAA/WeType_UI_Enhanced](https://github.com/NEORUAA/WeType_UI_Enhanced)** 提供的卓越基础架构、1.30 起引入的玻璃材质与持续更新
- 感谢自用增强基线 **[Hobjl-lian/WeType_UI_Enhanced](https://github.com/Hobjl-lian/WeType_UI_Enhanced)** 提供的 1.29 自用增强功能与界面设计
- 感谢 [MIUI_IME_Unlock (MIT)](https://github.com/RC1844/MIUI_IME_Unlock) 提供的 MIUI 全面屏优化解锁功能
- 感谢 [miuix](https://github.com/compose-miuix-ui/miuix) 与 [Capsule](https://github.com/Kyant0/Capsule) 提供的 Compose UI 与连续圆角库
- 感谢 [DexKit](https://github.com/LuckyPray/DexKit) 提供的运行时特征检索能力

本项目严格遵循上游 **[AGPL-3.0](LICENSE)** 开源许可协议；任何修改与再分发均须公开对应源码并沿用相同协议。
