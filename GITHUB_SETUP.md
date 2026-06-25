# 如何将本地仓库推送到GitHub

本地Git仓库已经创建完成！现在需要在GitHub上创建远程仓库并推送代码。

## 步骤1：在GitHub上创建新仓库

1. 打开浏览器，访问 [GitHub](https://github.com)
2. 登录你的GitHub账号
3. 点击右上角的 "+" 号，选择 "New repository"
4. 填写仓库信息：
   - **Repository name**: `my-project`
   - **Description**: （可选）添加项目描述
   - **Public/Private**: 选择 **Public**（公开仓库）
   - ⚠️ **重要**: 不要勾选 "Initialize this repository with a README"（因为我们已经有本地文件了）
   - 不要添加 .gitignore 和 license（我们已经创建了）
5. 点击 "Create repository" 按钮

## 步骤2：连接远程仓库并推送代码

创建完GitHub仓库后，GitHub会显示一个页面，上面有推送代码的命令。

在终端中执行以下命令（将 `YOUR_USERNAME` 替换为你的GitHub用户名）：

```bash
cd /Users/haha/my-project

# 添加远程仓库
git remote add origin https://github.com/YOUR_USERNAME/my-project.git

# 推送代码到GitHub
git push -u origin main
```

## 步骤3：验证

推送成功后，刷新GitHub仓库页面，你应该能看到：
- README.md 文件
- .gitignore 文件
- 初始提交记录

## 快速命令参考

```bash
# 查看远程仓库
git remote -v

# 查看当前分支
git branch

# 查看提交历史
git log --oneline

# 添加新文件并提交
git add .
git commit -m "你的提交信息"
git push
```

## 如果使用SSH方式（推荐）

如果你已经配置了SSH密钥，可以使用SSH URL：

```bash
git remote add origin git@github.com:YOUR_USERNAME/my-project.git
git push -u origin main
```

## 遇到问题？

- 如果提示需要认证，可能需要配置GitHub Personal Access Token
- 如果推送失败，检查远程仓库是否已经存在内容
- 确保你的GitHub用户名正确

---

**当前配置信息：**
- 本地仓库路径: `/Users/haha/my-project`
- Git用户名: `yyjin123`
- Git邮箱: `yyjin123@163.com`
- 默认分支: `main`
- 仓库名称: `my-project`
