# Windows 安装 nvm + npm 完整指南

## 一、概述

**nvm (Node Version Manager)** 用于在 Windows 上管理和切换多个 Node.js 版本，**npm (Node Package Manager)** 随 Node.js 一起安装，用于管理 JavaScript 包。

> Windows 版本为 [nvm-windows](https://github.com/coreybutler/nvm-windows)，与 macOS/Linux 的 nvm 是不同的项目。

---

## 二、安装前准备

### 1. 卸载已有的 Node.js

如果之前已安装 Node.js，**必须先卸载**，否则会冲突：

- 打开 **设置 → 应用 → 已安装的应用**，搜索 `Node.js` 并卸载
- 手动删除残留目录（如果存在）：
  - `C:\Program Files\nodejs`
  - `C:\Users\{你的用户名}\AppData\Roaming\npm`
  - `C:\Users\{你的用户名}\AppData\Roaming\npm-cache`

### 2. 清理环境变量

检查系统环境变量 `PATH`，删除所有与旧 Node.js 相关的路径。

---

## 三、安装 nvm-windows

### 方式一：安装包（推荐）

1. 前往 [nvm-windows Releases 页面](https://github.com/coreybutler/nvm-windows/releases)
2. 下载最新版 `nvm-setup.exe`
3. 双击运行安装程序：
   - 选择 nvm 安装路径（建议默认 `C:\Users\{用户名}\AppData\Roaming\nvm`）
   - 选择 Node.js 符号链接路径（建议默认 `C:\Program Files\nodejs`）
   - **不要**安装在含中文或空格的路径下

### 方式二：命令行安装（使用 winget）

```powershell
winget install CoreyButler.NVMforWindows
```

---

## 四、配置 nvm

### 1. 验证安装

打开**新的** PowerShell / CMD 窗口：

```powershell
nvm version
```

输出类似 `1.2.2` 即安装成功。

### 2. 配置镜像源（国内用户必做）

找到 nvm 安装目录下的 `settings.txt`，在文件末尾添加：

```text
node_mirror: https://npmmirror.com/mirrors/node/
npm_mirror: https://npmmirror.com/mirrors/npm/
```

> 默认路径：`C:\Users\{用户名}\AppData\Roaming\nvm\settings.txt`

### 3. 常用 nvm 命令

| 命令 | 说明 |
|------|------|
| `nvm list available` | 查看可安装的 Node.js 版本 |
| `nvm list` / `nvm ls` | 查看已安装的版本 |
| `nvm install <version>` | 安装指定版本，如 `nvm install 20.11.0` |
| `nvm install lts` | 安装最新 LTS 版本 |
| `nvm use <version>` | 切换到指定版本 |
| `nvm uninstall <version>` | 卸载指定版本 |
| `nvm current` | 查看当前使用的版本 |
| `nvm alias <name> <version>` | 给版本设置别名 |

---

## 五、安装 Node.js（含 npm）

### 1. 安装 LTS 版本（推荐）

```powershell
nvm install lts
```

### 2. 安装指定版本

```powershell
nvm install 20.11.0
nvm install 18.19.0
```

### 3. 切换版本

```powershell
nvm use 20.11.0
```

> ⚠️ 在 Windows 上切换版本需要**管理员权限**。右键 PowerShell → **以管理员身份运行**。

### 4. 验证

```powershell
node -v    # 应输出 v20.11.0
npm -v     # 应输出 10.x.x
```

---

## 六、配置 npm

### 1. 设置全局安装路径（避免权限问题）

```powershell
# 在用户目录下创建文件夹
mkdir "$env:APPDATA\npm-global"

# 设置 npm 全局前缀
npm config set prefix "$env:APPDATA\npm-global"
```

### 2. 设置缓存路径（避免 C 盘空间占用）

npm 默认将缓存存放在 `C:\Users\{用户名}\AppData\Local\npm-cache`，时间久了会占用大量 C 盘空间。

**修改缓存路径到其他盘：**

```powershell
# 在目标位置创建缓存目录（示例改为 D 盘）
mkdir D:\node-cache

# 设置 npm 缓存路径
npm config set cache "D:\node-cache"
```

验证：

```powershell
npm config get cache
# 应输出 D:\node-cache
```

**清理旧缓存（释放 C 盘空间）：**

```powershell
# 先确认缓存路径已切换成功
npm config get cache

# 删除旧缓存目录（手动操作）
# 删除 C:\Users\{用户名}\AppData\Local\npm-cache 文件夹
```

> 💡 建议：将全局安装路径和缓存路径都设置到非 C 盘，一劳永逸。

### 3. 配置环境变量

将 `%APPDATA%\npm-global` 添加到系统 `PATH` 环境变量中：

1. 按 `Win + S` 搜索 "环境变量"
2. 点击 "编辑系统环境变量"
3. 点击 "环境变量"
4. 在 "用户变量" 的 `Path` 中添加 `%APPDATA%\npm-global`
5. 确定保存

### 4. 设置淘宝镜像源

```powershell
npm config set registry https://registry.npmmirror.com
```

验证：

```powershell
npm config get registry
# 应输出 https://registry.npmmirror.com/
```

### 5. 常用 npm 命令

| 命令 | 说明 |
|------|------|
| `npm init -y` | 初始化项目 |
| `npm install <package>` | 安装依赖 |
| `npm install -g <package>` | 全局安装 |
| `npm uninstall <package>` | 卸载依赖 |
| `npm update` | 更新所有依赖 |
| `npm list -g --depth=0` | 查看全局安装的包 |
| `npm config list` | 查看 npm 配置 |

---

## 七、日常使用流程

### 场景：在多个项目间切换 Node 版本

```powershell
# 查看当前版本
nvm current

# 安装新版本
nvm install 22.0.0

# 切换到新版本（需管理员权限）
nvm use 22.0.0

# 切回旧版本
nvm use 20.11.0

# 查看已安装的所有版本
nvm list
```

### 场景：项目指定 Node 版本

在项目根目录创建 `.nvmrc` 文件：

```text
20.11.0
```

然后使用：

```powershell
nvm use 20.11.0
```

---

## 八、常见问题排查

### 1. `nvm use` 报错 "exit status 1"

- 确保以**管理员身份**运行终端
- 检查是否有残留的 Node.js 安装目录
- 尝试先 `nvm use` 切换到其他版本再切回来

### 2. 切换版本后 `node -v` 没变

- 关闭所有终端窗口，重新打开
- 检查环境变量 `PATH` 中 `C:\Program Files\nodejs` 是否指向 nvm 的符号链接

### 3. npm 全局安装的包切换版本后丢失

这是正常现象。每个 Node 版本有独立的 `node_modules`。解决方案：

```powershell
# 切换版本后重新安装全局包
nvm use 18.19.0
npm install -g pnpm yarn
```

### 4. 安装 Node 版本极慢

确认已配置国内镜像源（见第四章第 2 节）。

### 5. `node` 不是内部或外部命令

- 检查 `C:\Program Files\nodejs` 是否在 PATH 中
- 运行 `nvm use <version>` 后重试

---

## 九、推荐工具链

```powershell
# 安装 pnpm（更快的包管理器）
npm install -g pnpm

# 安装 yarn
npm install -g yarn

# 安装 nrm（镜像源切换工具）
npm install -g nrm
nrm use taobao
```

---

## 十、快速命令速查

```powershell
# 一键安装并切换到 Node 20 LTS
nvm install 20.11.0
nvm use 20.11.0

# 设置淘宝镜像
npm config set registry https://registry.npmmirror.com

# 验证
node -v && npm -v
```
