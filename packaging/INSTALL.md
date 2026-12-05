# ArkPets Linux 安装与使用指南 (v3.14.0)

ArkPets 是一款基于 Java 17 + libGDX + JavaFX 开发的《明日方舟》桌面宠物程序（上游仓库：`isHarryh/Ark-Pets`）。本文档面向 **Linux 移植分支** `SKRbCrEsOg/Ark-Pets`（`v4.x-cross` 分支，当前版本 **3.14.0**）。

- **支持环境**：KDE Plasma 6 + Wayland（KWin），支持 `x86_64` 与 `aarch64` 双架构。
- **当前状态**：实验性。已在 Debian forky/sid (`x86_64`) + KDE Plasma 6.7.4 / KWin 6.7.4 / Qt 6.10.2 / Wayland 环境下完成验证；`aarch64` 仅历史版本有实机验证，当前版本由 CI 构建且未做运行测试。

---

## 一、Release 包内容说明

由于 KWin 插件存在严格的 ABI 绑定限制（详见第六节），**新版 Release 不再附带预编译的 `ArkPetsIntegration2.so` 插件，也不包含预设模型文件**。

| 文件名 | 说明 |
| :--- | :--- |
| `ArkPets-v3.14.0-linux-x86_64.zip` | `x86_64` 架构应用包（`jpackage` 打包，**内置独立 JRE**，无需系统安装 Java） |
| `ArkPets-v3.14.0-linux-aarch64.zip` | `aarch64` 架构应用包（同上，自带独立 JRE） |
| `ArkPets-v3.14.0-linux-x86_64.jar` | `x86_64` 独立 fat jar（需系统安装 JDK 17+） |
| `ArkPets-v3.14.0-linux-aarch64.jar` | `aarch64` 独立 fat jar（需系统安装 JDK **21+**） |
| `build-kwin-plugin.sh` | 本机 KWin 集成插件编译脚本（内置 ABI 符号校验） |
| `install-arkpets.sh` | 自动化安装与桌面配置脚本 |
| `INSTALL.md` | 本安装说明文档 |

> **选包提示**：请务必匹配本机 CPU 架构（`x86_64` 或 `aarch64`）。若使用 `.jar` 运行 `aarch64` 版本，因上游 JavaFX 23 才提供 `linux-aarch64` 构件且该版本基于 Java 21 编译，系统必须使用 **JDK 21+**（使用 JDK 17 会触发 `class file has wrong version 65.0` 报错）。

---

## 二、环境与依赖准备

1. **桌面会话**：需运行在 **KDE Plasma 6 + Wayland** 会话下。若使用 X11 会话，无需安装 KWin 插件，只需在配置中将 `window_system` 改为 `X11`。

2. **安装脚本基础依赖**：需具备 `unzip`、`sudo`、`qtpaths6`、`qdbus6`、`kwriteconfig6`、`kreadconfig6`、`kscreen-doctor`、`python3`、`curl`。Debian/Ubuntu 下若缺失基础工具可执行：

   ```bash
   sudo apt-get install -y unzip python3 curl
   ```

3. **编译 KWin 插件依赖（必装）**：

   ```bash
   sudo apt-get install -y cmake g++ make extra-cmake-modules qt6-base-dev kwin-dev pkg-config libdrm-dev binutils
   ```

---

## 三、安装步骤

### 3.1 解压 Release 包

将 `<arch>` 替换为你的实际架构（`x86_64` 或 `aarch64`）：

```bash
unzip ArkPets-v3.14.0-linux-<arch>.zip -d arkpets-pkg
cd arkpets-pkg
```

### 3.2 本机编译 KWin 插件（必做）

从 GitHub 下载的脚本无可执行权限，请使用 `bash` 运行：

```bash
bash build-kwin-plugin.sh
```

脚本会自动拉取插件源码、编译并核对本机 libkwin 符号表（详见第六节）。终端输出以下内容即代表 ABI 校验通过：

```
==> ABI check against /usr/lib/<arch>/libkwin.so.6
    N KWin symbol(s) required by the plugin
    all of them are exported - the plugin matches this KWin
```

### 3.3 运行安装脚本

执行安装脚本（附带 `--with-demo-model` 参数可联网下载阿米娅演示模型，装完即可直接体验）：

```bash
bash install-arkpets.sh --with-demo-model
```

> **注意**：`build-kwin-plugin.sh` 默认将编译产物留在源码缓存目录的 `build/` 下。若当前目录没有 `ArkPetsIntegration2.so`，请按第六节（6.3）先复制 `.so` 到当前目录，或直接通过 `--plugin` 参数指定路径安装。

安装脚本执行流程：

- 暂存已有用户数据，清空并重建 `~/.local/opt/ArkPets/` 后解压主程序（之后还原用户数据）。
- 若无历史配置，生成默认 `ArkPetsConfig.json`（`window_system` 设为 `KWIN`，`display_margin_bottom` 设为 `0`）。
- 若指定 `--with-demo-model`，联网下载演示模型（不会覆盖已选角色配置）。
- 调用 `sudo` 将 `ArkPetsIntegration2.so` 复制到 `$(qtpaths6 --query QT_INSTALL_PLUGINS)/kwin/plugins/`。
- 通过 D-Bus 通知当前 KWin 加载插件。
- 若系统尚无 KWin 窗口规则，自动写入一条桌宠去边框规则（若检测到已有规则则会跳过，需参考第五节手动添加）。
- 生成 `start-arkpets.sh`、`start-launcher.sh` 及 AppImage 兼容桩，并注册系统应用菜单项。

`install-arkpets.sh` 支持的完整参数：

| 参数 | 说明 |
|---|---|
| `--prefix <dir>` | 指定安装根目录（默认为 `~/.local/opt`） |
| `--zip <path>` | 指定应用 zip 包路径（默认自动匹配脚本旁最新的 `ArkPets-*.zip`） |
| `--plugin <path>` | 指定 KWin 插件 `.so` 路径（默认读取脚本旁的 `ArkPetsIntegration2.so`） |
| `--no-plugin` | 跳过插件安装步骤（适用于插件已手动安装好的情况） |
| `--with-demo-model` | 联网下载阿米娅演示模型 |
| `--autostart` | 创建开机自启动项（`~/.config/autostart/ArkPetsStartup.desktop`） |
| `--fresh` | 清除所有旧模型、日志与配置文件，执行全新安装 |
| `-h` / `--help` | 显示命令行帮助信息 |

### 3.4 注销并重新登录（关键）

KWin 仅在会话启动时扫描系统插件目录。首次安装插件后，必须注销当前桌面会话并重新登录（或重启系统），插件才能在后续稳定生效。

### 3.5 启动程序

重登后，可通过应用菜单中的 **ArkPets Pet** / **ArkPets Launcher** 启动，或在终端运行：

```bash
~/.local/opt/ArkPets/start-arkpets.sh     # 直接启动桌面宠物
~/.local/opt/ArkPets/start-launcher.sh    # 打开启动器（管理模型、调整设置）
```

> **使用与升级说明：**
>
> - **数据无损覆盖**：重复运行安装脚本会自动保留 `models/`、`models_enemies/`、`models_illust/`、`models_data.json`、`ArkPetsConfig.json` 与 `logs/`（同文件系统瞬间重命名移动）。
> - **自启动前提**：请务必通过安装目录下的 `start-launcher.sh`（或应用菜单）打开启动器再勾选自启动，确保工作目录正确指向安装路径内的 AppImage 包装桩。
> - **站立高度调节（`display_margin_bottom`）**：该参数表示桌宠物理地面距屏幕底部的抬升像素（默认为 `0`）。设为 `0` 时，ArkPets 会自动识别 KWin 上报的面板高度（strut）让桌宠站在面板上沿；若设为大于面板高度的值反而会导致面板被过滤、桌宠悬空。仅当桌面环境无法识别面板（桌宠沉入面板内部）时，才需在启动器「行为 → 位置」中调高此值。

---

## 四、安装状态验证

注销重登并启动桌宠后，可通过以下命令逐项检查：

### 4.1 检查 KWin 是否已加载插件（应输出 `ArkPetsIntegration2`）

```bash
qdbus6 org.kde.KWin /Plugins org.freedesktop.DBus.Properties.Get \
       org.kde.KWin.Plugins LoadedPlugins | tr ',' '\n' | grep ArkPets
```

### 4.2 检查 D-Bus 接口与插件版本

```bash
qdbus6 --literal org.kde.KWin /ArkPets org.kde.KWin.ArkPets.Version    # 应返回 2
qdbus6 --literal org.kde.KWin /ArkPets org.kde.KWin.ArkPets.Mouse      # 应返回当前鼠标坐标
qdbus6 --literal org.kde.KWin /ArkPets org.kde.KWin.ArkPets.List       # 应返回当前窗口列表
```

### 4.3 检查运行日志

日志文件命名为 `core.<pid>.log` / `desktop.<pid>.log`：

```bash
grep -E 'Window System|plugin version' ~/.local/opt/ArkPets/logs/*.log | tail
```

正常应包含以下三行：

```
[INFO] System: Using KWIN Window System
[INFO] System: Connected to DBus
[INFO] System: KDE Integration plugin version 2
```

### 4.4 视觉检查

桌宠窗口应无标题栏、背景完全透明；若需多开，直接再次运行 `start-arkpets.sh` 即可（窗口标题会自动编号为 `ArkPets (2)`、`ArkPets (3)`）。

---

## 五、常见问题排查

### 5.1 桌宠窗口带有标题栏

**原因**：安装脚本检测到你原本已有自定义 KWin 规则，为避免覆盖而跳过了写入。

**解决**：手动写入一条专门匹配 ArkPets 窗口的规则并重载 KWin（其中 `noborderrule=2` 对应 KWin 枚举中的 **Apply** 策略，`titlematch=3` 为正则匹配，`^...$` 锚点不可省略）：

```bash
kwriteconfig6 --file kwinrulesrc --group 1 --key Description "ArkPets pet"
kwriteconfig6 --file kwinrulesrc --group 1 --key noborder true
kwriteconfig6 --file kwinrulesrc --group 1 --key noborderrule 2
kwriteconfig6 --file kwinrulesrc --group 1 --key title '^ArkPets( \([0-9]+\))?$'
kwriteconfig6 --file kwinrulesrc --group 1 --key titlematch 3
kwriteconfig6 --file kwinrulesrc --group General --key count 1
kwriteconfig6 --file kwinrulesrc --group General --key rules 1
qdbus6 org.kde.KWin /KWin org.kde.KWin.reconfigure
```

### 5.2 桌宠悬在面板上方 / 沉入面板底部

- **悬空**：`display_margin_bottom` 设置过大过滤了面板区域。请在启动器「行为 → 位置」中将其调回 `0`，或执行以下命令重置后重启桌宠：

  ```bash
  python3 - <<'PY'
  import json, os
  p = os.path.expanduser('~/.local/opt/ArkPets/ArkPetsConfig.json')
  c = json.load(open(p)); c['display_margin_bottom'] = 0
  json.dump(c, open(p, 'w'), ensure_ascii=False, indent=4); print('set to 0')
  PY
  ```

- **沉入面板**：桌面环境未正确上报面板高度。通过 `kscreen-doctor -o` 或面板设置查看实际像素高度（KDE 默认约 44–48 px），将其填入 `display_margin_bottom` 后重启桌宠。

### 5.3 启动器提示"未找到 KDE 集成插件"或加载失败

- 若已完成 4.1 确认文件存在但未加载，尝试手动激活：`qdbus6 org.kde.KWin /Plugins org.kde.KWin.Plugins.LoadPlugin ArkPetsIntegration2`，若仍无效请注销重登。
- 若日志或 KWin 报错版本/符号不匹配，通常是因为系统升级了 KWin 但 `kwin-dev` 未同步，或使用了不匹配的 `.so`。请确认 `dpkg -s kwin-dev` 与 `dpkg -s libkwin6` 版本号完全一致，并按第六节重新编译。

### 5.4 日志出现 `Failed to load plugin 'libdecor-gtk.so': failed to init`

这是 GLFW 的 Wayland 客户端装饰组件缺失所致，不影响桌宠正常使用（去边框由 KWin 规则接管）。如需消除该提示可安装：

```bash
sudo apt-get install -y libdecor-0-plugin-1-gtk
```

---

## 六、本机编译 KWin 插件详解

### 6.1 为什么必须本机编译

KWin 插件直接链接 libkwin，而 KWin 的 C++ 内部类在不同小版本间会增删成员，且只导出部分符号（例如 `KWin::LayerShellV1Window` 未导出任何符号）。因此**无法提供跨系统通用的预编译 `.so`**，必须读取本机头文件与 libkwin 现场编译。

### 6.2 `build-kwin-plugin.sh` 常用命令

若在单独目录运行该脚本，它会自动将 `Ark-Pets-Integration` 仓库浅克隆至 `~/.cache/arkpets-integration`。

```bash
bash build-kwin-plugin.sh                   # 检测环境、编译并执行 ABI 符号校验
bash build-kwin-plugin.sh --install         # 编译、校验并直接安装到 Qt 插件目录且加载
bash build-kwin-plugin.sh --verify-only     # 仅对已编译的 .so 执行 ABI 符号校验
bash build-kwin-plugin.sh --clean --install # 清理旧构建产物后重新编译安装
bash build-kwin-plugin.sh --help            # 查看所有参数（支持 --install-deps 自动装依赖）
```

### 6.3 将编译产物传递给安装脚本

编译生成的插件位于 `<源码缓存目录>/build/bin/kwin/plugins/ArkPetsIntegration2.so`。安装前任选以下一种方式关联：

```bash
# 方式一：复制到 install-arkpets.sh 所在目录后直接运行安装脚本
cp ~/.cache/arkpets-integration/KWin/build/bin/kwin/plugins/ArkPetsIntegration2.so .
bash install-arkpets.sh --with-demo-model

# 方式二：安装时通过 --plugin 直接指定编译产物路径
bash install-arkpets.sh --with-demo-model \
  --plugin ~/.cache/arkpets-integration/KWin/build/bin/kwin/plugins/ArkPetsIntegration2.so
```

### 6.4 手工编译参考（Debian / Ubuntu）

```bash
cd ~/.cache/arkpets-integration/KWin
cmake -DCMAKE_BUILD_TYPE=Release -B build
cmake --build build -j"$(nproc)"

bash build-kwin-plugin.sh --verify-only    # 务必执行 ABI 校验
sudo install -m 644 build/bin/kwin/plugins/ArkPetsIntegration2.so \
     "$(qtpaths6 --query QT_INSTALL_PLUGINS)/kwin/plugins/"
qdbus6 org.kde.KWin /Plugins org.kde.KWin.Plugins.LoadPlugin ArkPetsIntegration2
```

---

## 七、增量更新与卸载

### 7.1 仅替换主程序（可选）

常规升级直接重新执行第三节的安装脚本即可保留全部数据。若仅想原地替换核心 `desktop-3.14.0.jar` 而不改动目录与插件：

```bash
PKG=/path/to/arkpets-pkg        # 替换为解压目录路径
APP=~/.local/opt/ArkPets
TMP=$(mktemp -d)

unzip -oq "$PKG/ArkPets-v3.14.0-linux-<arch>.zip" 'ArkPets/lib/app/*' -d "$TMP"
cp "$APP/lib/app/desktop-3.14.0.jar" "$APP/lib/app/desktop-3.14.0.jar.bak"
cp "$TMP/ArkPets/lib/app/desktop-3.14.0.jar" "$APP/lib/app/"
rm -rf "$TMP"
```

### 7.2 完整卸载

```bash
# 1. 卸载并删除 KWin 插件
qdbus6 org.kde.KWin /Plugins org.kde.KWin.Plugins.UnloadPlugin ArkPetsIntegration2
sudo rm -f "$(qtpaths6 --query QT_INSTALL_PLUGINS)/kwin/plugins/ArkPetsIntegration2.so"

# 2. 删除程序目录（包含已下载的模型与配置）
rm -rf ~/.local/opt/ArkPets

# 3. 清理桌面菜单项与开机自启项
rm -f ~/.local/share/applications/arkpets-launcher.desktop \
      ~/.local/share/applications/arkpets-pet.desktop \
      ~/.config/autostart/ArkPetsStartup.desktop

# 4. 清理 KWin 规则（仅当 ~/.config/kwinrulesrc 中没有其他自定义规则时执行）
rm -f ~/.config/kwinrulesrc
qdbus6 org.kde.KWin /KWin org.kde.KWin.reconfigure
```

---

## 八、已知限制与架构说明

- **会话限制**：仅支持 Wayland；X11 用户请修改配置 `window_system` 为 `X11`。
- **插件必要性**：未加载 KWin 插件时桌宠仍可渲染画面，但无法感知其他窗口边缘、无法自动避让状态栏面板，也无法实现置顶与去边框。
- **规则作用域**：`noborder` 规则仅作用于服务端装饰。启动器界面采用 `StageStyle.TRANSPARENT` 与自绘标题栏（`controllers/Titlebar.java`），不受该规则影响。
- **系统托盘机制**：本版本使用原生 **StatusNotifierItem（SNI）** D-Bus 协议替代 Java AWT `SystemTray`（规避 Plasma 6 Wayland 下 `xembedsniproxy` 丢弃 Java 鼠标点击事件的已知缺陷 [KDE bug 498824](https://bugs.kde.org/show_bug.cgi?id=498824)），可正常响应右键菜单与动作转发。若运行在无 `org.kde.StatusNotifierWatcher` 的桌面环境中，程序会自动回退至 AWT 托盘并记录 `StatusNotifierItem is unavailable`。
- **隐私**：遥测功能默认关闭（`enable_telemetry: false`）。
