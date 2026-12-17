# SoundKeyboard（音效键盘）macOS 支持版

这是原作者 **[@依然匹萨吧](https://space.bilibili.com/6297797)** 的 [SoundKeyboard（音效键盘）](https://github.com/PizzaDark/SoundKeyboard) 的 macOS 支持改编版。它延续原程序“按下键盘按键，播放对应音效”的用途，并适配 macOS 菜单栏、键盘事件和系统权限。此版本为社区改编，与原作者及原项目没有官方关联。

## 程序功能

### 按键触发音效

- 监听实体键盘按键，按键时播放映射的音效；释放按键不会倒放或切换变调模式。
- 可在设置中查看和编辑按键—音频对应关系，添加个人音效或导入音效包。
- macOS 顶排按键依据键盘上的物理位置匹配。F6 每按一次，依序播放音效包中的 `f1` 至 `f6` 音频，之后循环。
- Space 播放短音效“恭喜爹可以称帝了”。启用“关羽之歌”（guanyu）后，每 31 次 Space 按键中会随机安排一次播放，其余播放短音效；可在设置中随时关闭“关羽之歌”（guanyu）。
- 回车键、左右 Shift、中英切换等按键可使用音效包中的专属音频，也可按需自定义。

### macOS 菜单栏控制

- 程序启动后常驻菜单栏，不显示原程序的虚拟键盘窗口。
- 点击菜单栏扬声器图标，可即时开启或关闭按键音效、打开设置或退出程序。
- 关闭音效后停止键盘监听；退出程序后完全停止运行。
- 首次使用需在“系统设置 → 隐私与安全性 → 输入监控”中允许 SoundKeyboard 监听键盘，然后重新打开程序。

### 音效包与个人设置

- 音效包由音频文件和 `rule.json` 按键映射组成，可导入已有音效包。
- 添加自定义音效时可选择本地音频文件并绑定目标按键；可在设置中启用或停用各条映射。
- macOS 首次运行会将默认音效包复制到 `~/Library/Application Support/SoundKeyboard/NewThreeKingdoms`。后续的映射编辑保存在用户数据目录，不会改动下载目录里的原始音效包。
- “关羽之歌”开关会记住用户选择；关闭后 Space 只播放短音效。

## macOS 安装

从 GitHub Releases 下载对应 Apple 芯片架构的程序压缩包，解压并将 `SoundKeyboard.app` 移入“应用程序”文件夹后打开。首次启动时按上述步骤授权“输入监控”（在“系统设置 → 隐私与安全性 → 输入监控”中允许 SoundKeyboard 监听键盘，然后重新打开程序）。授权后如果按键仍无声音，可退出并重新打开程序，并确认菜单栏菜单中的“按键音效”处于开启状态。

## 从源码运行与构建

需要 Python 3 及 `requirements.txt` 中的依赖。macOS 在仓库目录运行：

```bash
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
python main.py
```

构建 macOS 应用：

```bash
./build_macos.sh
```

macOS 版本需在对应的 Mac 架构上构建。

## 声明与开源许可证

**本软件免费且非官方，禁止商用或贩卖；使用者自行承担使用后果。**

本项目遵循原项目采用的 [知识共享 署名—非商业性使用—相同方式共享 4.0 国际许可证（CC BY-NC-SA 4.0）](LICENSE)。复制、修改或分发时须保留原作者署名和许可证；修改或衍生版本须采用相同许可证并遵守非商业性使用条款。请阅读[许可证全文](https://creativecommons.org/licenses/by-nc-sa/4.0/legalcode.zh-hans)。

原作者：[@依然匹萨吧](https://space.bilibili.com/6297797)。软件代码许可证不代表音效文件也自动获得相同授权；重新分发音效素材前，请另行确认其授权范围。
