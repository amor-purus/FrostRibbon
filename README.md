# Frost Ribbon · 霜结

An animated cursor theme for Windows 11.

**[下载 FrostRibbon-Win11.zip](https://github.com/amor-purus/FrostRibbon/raw/refs/heads/main/FrostRibbon-Win11.zip)** · v1.0.0 · 5.78 MiB · [English instructions](#english)

黑缎带随光轻摆，冰蓝色心扣和两道交叉缝线点缀箭头。悬停在链接上时，星光会换成双环。后台运行时，箭头旁会出现一圈转动的蓝光。

![霜结动态预览，左侧为主箭头和三档尺寸，右侧为其余 16 种指针状态](./FrostRibbon-Preview.gif)

整套含 17 个 Windows 原生 `.ani` 文件，每个都包含 32、48、64 像素三档。动画播放时，点击位置保持固定。使用时无需额外运行软件。

## 安装整套

1. 完整解压安装包，保留 `Install.inf` 和同级的 `Cursors` 文件夹。
2. 右键 `Install.inf`，选择「安装」。如果菜单里没有此项，先点「显示更多选项」。此步骤可能需要管理员权限。
3. 按 **Win + R**，输入 `main.cpl` 并回车，打开「指针」选项卡。如果当前有尚未保存的自定义方案，可先点「另存为」。
4. 在「方案」下拉框中选择 **Frost Ribbon**，点击「应用」和「确定」。

日文版 Windows 的对应选项为「ポインター」→「デザイン」→ **Frost Ribbon** →「適用」。

### 只试主箭头

把解压后的 `Cursors` 文件夹放在准备长期保留的位置。在「指针」选项卡中选择「正常选择」→「浏览」，打开 `Cursors\Arrow.ani` 并应用。其他指针会保留原样。手动设置后请保留文件路径。

### 恢复和移除

在「指针」选项卡中选回原方案，点击「应用」。如果用 `Install.inf` 安装过整套，切换后可右键 `Uninstall\Remove.inf`，选择「安装」来移除 Frost Ribbon 方案和它的 17 个指针文件。手动设置的用户只需在恢复原方案后自行清理文件。

## English

1. [Download the ZIP](https://github.com/amor-purus/FrostRibbon/raw/refs/heads/main/FrostRibbon-Win11.zip) and extract it. Keep `Install.inf` and the `Cursors` folder together.
2. Right-click `Install.inf` and select **Install**. You may need **Show more options**.
3. Press **Win + R**, enter `main.cpl`, and open **Pointers**. Save your current scheme if you want to keep any custom changes.
4. Select **Frost Ribbon** under **Scheme**, then click **Apply** and **OK**.

To try just the arrow, select **Normal Select** → **Browse** and open `Cursors\Arrow.ani`. Keep the file in place. To uninstall the full theme, first switch to another scheme and apply it. Then right-click `Uninstall\Remove.inf` and choose **Install** to run the removal instructions.

## 文件校验 · Verification

已检查 17 个文件的动画循环、点击位置、透明度和安装清单。尚未在 Windows 11 实机上验证安装。

All 17 cursors passed decoding, animation loop, hotspot and transparency checks. The installer file list was checked. Installation on Windows 11 hardware remains untested.

`FrostRibbon-Win11.zip` · SHA-256

```text
4bcc9bfe8747ed6365d2eb04459023e905098ff35e1f499ddde5754f82c27389
```
