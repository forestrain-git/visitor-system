# 🏢 智慧访客系统 - GitHub Pages 部署指南

## 📋 部署前准备

### 1. 注册 GitHub 账号
如果还没有，访问 https://github.com/signup 注册（免费）

---

## 🚀 部署步骤

### 步骤 1：创建 GitHub 仓库

1. 登录 GitHub：https://github.com/login
2. 点击右上角 **+** 号 → **New repository**
3. 填写信息：
   - **Repository name**: `visitor-system`（或您喜欢的名字）
   - **Description**: 智慧访客预约系统（可选）
   - **Public**（必须选公开，才能用 GitHub Pages）
4. 点击 **Create repository**

---

### 步骤 2：上传代码到 GitHub

#### 方式 A：使用 Git 命令行（推荐）

在 WSL 终端执行：

```bash
# 1. 进入项目目录
cd /home/forestrain/.openclaw/workspace/visitor-system-h5

# 2. 初始化 Git
git init

# 3. 添加文件（将 standalone.html 重命名为 index.html）
cp standalone.html index.html
git add index.html
git add README.md

# 4. 提交
git commit -m "Initial commit"

# 5. 添加远程仓库（将 YOUR_USERNAME 替换为您的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/visitor-system.git

# 6. 推送代码
git push -u origin main
```

#### 方式 B：网页直接上传（更简单）

1. 在 GitHub 仓库页面，点击 **uploading an existing file**
2. 将 `standalone.html` 文件**重命名为** `index.html`
3. 拖拽或选择 `index.html` 文件上传
4. 点击 **Commit changes**

---

### 步骤 3：启用 GitHub Pages

1. 在 GitHub 仓库页面，点击 **Settings**（设置）
2. 左侧菜单找到 **Pages**
3. **Source** 部分选择：
   - Branch: `main`
   - Folder: `/(root)`
4. 点击 **Save**
5. 等待 1-2 分钟
6. 页面会显示您的网站地址：
   ```
   🌐 https://YOUR_USERNAME.github.io/visitor-system
   ```

---

## ✅ 部署完成！

现在您可以用以下方式访问：

| 设备 | 访问方式 |
|------|----------|
| 电脑浏览器 | `https://YOUR_USERNAME.github.io/visitor-system` |
| 手机浏览器 | 同上，或扫码访问 |
| 微信 | 直接打开链接 |

---

## 📱 分享给访客/员工

部署完成后，您可以将链接分享给：

**访客申请链接：**
```
https://YOUR_USERNAME.github.io/visitor-system
```

**员工审批链接（同上，点击"我是员工"）：**
```
https://YOUR_USERNAME.github.io/visitor-system
```

**门卫验证链接（同上，点击"我是门卫"）：**
```
https://YOUR_USERNAME.github.io/visitor-system
```

---

## 🔧 后续更新

如果需要修改内容：

1. 修改本地文件
2. 重新执行：
   ```bash
   cd /home/forestrain/.openclaw/workspace/visitor-system-h5
   git add .
   git commit -m "更新内容"
   git push origin main
   ```
3. 等待 1-2 分钟自动更新

---

## 💡 自定义域名（可选）

如果您有自己的域名（如 `visitor.yourcompany.com`）：

1. 在仓库根目录创建 `CNAME` 文件
2. 文件内容填写您的域名：`visitor.yourcompany.com`
3. 在域名服务商添加 CNAME 记录指向 `YOUR_USERNAME.github.io`

---

## ❓ 常见问题

### Q: 提示 "404 File not found"
**A:** 确保文件名为 `index.html`，且位于仓库根目录

### Q: 页面样式错乱
**A:** GitHub Pages 可能需要几分钟生效，请等待后刷新

### Q: 如何删除演示数据？
**A:** 数据存储在浏览器本地，清除浏览器缓存即可重置

### Q: 如何实现多设备同步？
**A:** 需要接入 Firebase 或后端服务器，参考完整版 README

---

## 📞 需要帮助？

如果遇到问题：
1. 检查 GitHub Pages 是否已启用（Settings → Pages）
2. 确认文件已上传到仓库
3. 等待 2-3 分钟后刷新

---

**🎉 部署完成后，您将获得一个永久可用的访客系统！**

霖虾 🦐 | 2026-03-20