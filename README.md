# 🚀 Windows 环境下 Git 推送指南：从本地到 GitHub

> **摘要**：本教程旨在指导 Windows 用户如何通过 PowerShell 终端，将本地项目文件夹无缝推送到 GitHub 远程仓库。适用于初学者及需要快速搭建工作流的用户。
>
> **适用环境**：Windows 10/11 + Git Bash/PowerShell + GitHub Account

---

## 📋 目录

- [🛠️ 准备工作](#-准备工作)
- [☁️ 第一步：创建远程仓库](#-第一步创建远程仓库)
- [💻 第二步：初始化本地仓库](#-第二步初始化本地仓库)
- [📦 第三步：提交文件](#-第三步提交文件)
- [🌐 第四步：推送到云端](#-第四步推送到云端)
- [⚡ 常用命令速查表](#-常用命令速查表)
- [❓ 故障排查 (FAQ)](#-故障排查-faq)

---

## 🛠️ 准备工作

在开始之前，请确保你的环境已就绪：

1.  **安装 Git**
    *   访问 [Git 官网](https://git-scm.com/) 下载并安装。
    *   💡 **建议**：安装过程中保持默认选项，确保勾选 `Git from the command line and also from 3rd-party software`。
2.  **GitHub 账号**
    *   确保你已注册并登录 [GitHub](https://github.com/)。

---

## ☁️ 第一步：创建远程仓库

首先，我们需要在 GitHub 上建立一个“空”的容器来接收代码。

1.  登录 GitHub，点击右上角 **+** 号，选择 **New repository**。
2.  **Repository name**: 输入仓库名称（例如 `my-demo-repo`）。
3.  **关键设置**：
    *   ❌ **不要勾选** `Add a README file`
    *   ❌ **不要勾选** `Add .gitignore`
    *   ❌ **不要勾选** `Choose a license`
    *   *理由：保持仓库为空，避免后续合并冲突。*
4.  点击 **Create repository**。
5.  复制页面显示的 **HTTPS** 地址（格式如：`https://github.com/用户名/仓库名.git`）。

---

## 💻 第二步：初始化本地仓库

打开 **PowerShell** (`Win + R` 输入 `powershell`)，执行以下操作：

### 1. 创建并进入项目目录
```powershell
# 切换到桌面
cd ~/Desktop

# 创建名为 demo 的文件夹
mkdir demo

# 进入该文件夹
cd demo
```

### **2. 初始化 Git 环境**

powershell



```
# 初始化 Git 仓库
git init
```

### **3. 配置用户身份 (首次使用必做)**

> [!IMPORTANT]
> 此配置将用于标识你的提交记录，请务必使用真实的 GitHub 邮箱。

powershell



```
git config --global user.name "你的GitHub用户名"
git config --global user.email "你的GitHub邮箱"
```

### **4. 关联远程仓库**

将第一步中复制的地址填入下方命令：

powershell



```
git remote add origin https://github.com/你的用户名/my-demo-repo.git
```

------

## **📦 第三步：添加并提交文件**

### **1. 准备文件**

你可以在文件夹中放入任何文件，或者快速创建一个测试文件：

powershell



```
echo "# My Demo Project" > README.md
```

### **2. 添加到暂存区**

powershell



```
# 添加当前目录下所有文件
git add .
```

### **3. 提交到本地仓库**

powershell



```
# -m 后面跟的是提交说明信息
git commit -m "Initial commit: 上传初始项目文件"
```

------

## **🌐 第四步：推送到云端**

最后一步，将本地代码同步到 GitHub。

powershell



```
# 1. 将分支重命名为 main (GitHub 默认主分支名)
git branch -M main

# 2. 推送到远程仓库并建立跟踪
git push -u origin main
```

✅ **成功标志**：终端显示 `Branch 'main' set up to track remote branch 'main' from 'origin'.`。此时刷新 GitHub 页面，即可看到你的文件。

------

## **⚡ 常用命令速查表**

表格



| 操作场景     | 命令                  | 说明                         |
| :----------- | :-------------------- | :--------------------------- |
| **查看状态** | `git status`          | 查看哪些文件被修改或未被追踪 |
| **添加文件** | `git add .`           | 将所有变更加入暂存区         |
| **提交更改** | `git commit -m "msg"` | 将暂存区文件保存到本地历史   |
| **推送更新** | `git push`            | 将本地提交同步到远程         |
| **拉取更新** | `git pull`            | 下载远程最新代码并合并       |
| **查看历史** | `git log`             | 查看提交历史记录             |

------

## **❓ 故障排查 (FAQ)**

> [!WARNING]
> 遇到报错不要慌，对照以下常见解决方案。

### **🔴 错误：**`error: src refspec main does not match any`

- **原因**：你还没有执行 `git commit`，本地没有任何提交记录。
- **解决**：先执行 `git add .` 和 `git commit -m "..."`，然后再推送。

### **🔴 错误：**`fatal: unable to auto-detect email address`

- **原因**：未配置 Git 用户信息。
- **解决**：执行第二步中的 `git config` 命令配置用户名和邮箱。

### **🔴 错误：**`refusing to merge unrelated histories`

- **原因**：你在 GitHub 创建仓库时勾选了 README，导致远程和本地历史不一致。

- 解决

  ：使用允许无关历史的拉取命令：

  powershell

  

  ```
  git pull origin main --allow-unrelated-histories
  git push -u origin main
  ```

### **🔴 错误：**`Authentication failed`

- **原因**：账号密码错误或未配置凭证。
- **解决**：检查用户名密码；如果使用 HTTPS，建议使用 **Personal Access Token** 代替密码，或配置 SSH Key。

------

**祝你的代码之旅顺利！Happy Coding! 💻✨**