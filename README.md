# 🏢 智慧访客系统 - H5版

**企业级访客预约管理系统**，对标美团访客通、钉钉访客等主流平台。

✅ **纯前端实现** | ✅ **GitHub Pages 免费部署** | ✅ **Firebase 实时数据库**

---

## 📱 功能特性

### 访客端
- 📝 在线预约申请（姓名/手机/身份证/单位/拜访事由）
- 📅 选择拜访日期和时间段
- 📷 上传名片/工作证（可选）
- ✅ 提交成功后获得申请编号

### 员工端
- 👔 员工登录验证
- 📋 查看待审批、已通过、已拒绝的申请
- ✓ 一键同意/拒绝申请
- 🎫 生成电子邀请函（含二维码）

### 门卫端
- 🔍 三种验证方式：邀请码/手机号/扫码
- ✅ 实时验证访客身份
- ⏰ 自动检测邀请函是否过期
- 📊 显示完整的访客信息

### 系统特性
- 📱 移动端优先设计，完美适配手机
- 🔄 实时数据同步（Firebase）
- 💾 离线支持（自动降级到本地存储）
- 🖨️ 支持打印电子邀请函
- 🔒 身份证号脱敏显示

---

## 🚀 快速部署指南

### 步骤1：创建 Firebase 项目（推荐，但可选）

如果不想使用 Firebase，可以跳过此步骤，系统会自动使用浏览器本地存储。

1. 访问 [Firebase Console](https://console.firebase.google.com/)
2. 点击「创建项目」，输入项目名称（如 `visitor-system`）
3. 创建完成后，点击「Realtime Database」
4. 选择「创建数据库」，选择位置（建议选择 `asia-southeast1`）
5. 安全规则设置为测试模式：
   ```json
   {
     "rules": {
       ".read": true,
       ".write": true
     }
   }
   ```
6. 点击「项目概览」旁边的 ⚙️ 图标 → 「项目设置」
7. 在「常规」标签页，找到「SDK 设置和配置」
8. 点击「配置」，复制 Firebase 配置对象

### 步骤2：配置 Firebase

打开 `js/app.js`，找到 Firebase 配置部分，替换为您自己的配置：

```javascript
const firebaseConfig = {
    apiKey: "YOUR_API_KEY",
    authDomain: "YOUR_PROJECT_ID.firebaseapp.com",
    databaseURL: "https://YOUR_PROJECT_ID-default-rtdb.firebaseio.com",
    projectId: "YOUR_PROJECT_ID",
    storageBucket: "YOUR_PROJECT_ID.appspot.com",
    messagingSenderId: "YOUR_SENDER_ID",
    appId: "YOUR_APP_ID"
};
```

### 步骤3：部署到 GitHub Pages

#### 3.1 创建 GitHub 仓库

1. 访问 [GitHub](https://github.com)，登录您的账号
2. 点击右上角 `+` → 「New repository」
3. 仓库名称：`visitor-system`（或您喜欢的名字）
4. 选择「Public」（公开）
5. 点击「Create repository」

#### 3.2 上传代码

**方式一：使用 Git 命令行**

```bash
# 进入项目目录
cd /home/forestrain/.openclaw/workspace/visitor-system-h5

# 初始化 Git
git init

# 添加文件
git add .

# 提交
git commit -m "Initial commit"

# 添加远程仓库（将 YOUR_USERNAME 替换为您的 GitHub 用户名）
git remote add origin https://github.com/YOUR_USERNAME/visitor-system.git

# 推送
git push -u origin main
```

**方式二：直接上传文件（更简单）**

1. 在 GitHub 仓库页面，点击「uploading an existing file」
2. 拖拽或选择 `index.html`、`css/style.css`、`js/app.js` 文件
3. 点击「Commit changes」

#### 3.3 启用 GitHub Pages

1. 在 GitHub 仓库页面，点击「Settings」（设置）
2. 左侧菜单找到「Pages」
3. Source 选择「Deploy from a branch」
4. Branch 选择「main」，文件夹选择「/(root)」
5. 点击「Save」
6. 等待 1-2 分钟，页面会显示您的网站地址：
   ```
   https://YOUR_USERNAME.github.io/visitor-system
   ```

### 步骤4：访问系统

复制上面的链接，在浏览器中打开即可使用！

---

## 📖 使用教程

### 访客如何使用

1. 打开系统链接
2. 点击「我是访客」
3. 填写个人信息和拜访信息
4. 勾选「访客须知」
5. 点击「提交申请」
6. 等待审批结果（可通过申请编号查询）

### 员工如何审批

1. 打开系统链接
2. 点击「我是员工」
3. 选择姓名，输入密码（默认：123456）
4. 查看「待审批」列表
5. 点击「同意」或「拒绝」
6. 同意后生成电子邀请函，可分享给访客

### 门卫如何验证

1. 打开系统链接
2. 点击「我是门卫」
3. 选择验证方式（邀请码/手机号/扫码）
4. 输入信息或扫描二维码
5. 查看验证结果

---

## ⚙️ 自定义配置

### 修改员工列表

编辑 `index.html`，找到员工选择框：

```html
<select id="vHost">
    <option value="">请选择拜访对象</option>
    <option value="张三">张三 - 技术部经理</option>
    <option value="李四">李四 - 行政部经理</option>
    <!-- 添加更多员工 -->
</select>
```

同时修改员工登录页面的选择框：

```html
<select id="hostName">
    <option value="">请选择</option>
    <option value="张三">张三 - 技术部经理</option>
    <!-- 添加更多员工 -->
</select>
```

### 修改预约时间段

编辑 `index.html`，找到时间选择框：

```html
<select id="vTime">
    <option value="09:00">09:00</option>
    <!-- 添加或修改时间段 -->
</select>
```

### 修改登录密码

编辑 `js/app.js`，找到登录验证代码：

```javascript
if (password !== '123456') {
    showToast('密码错误');
    return;
}
```

将 `'123456'` 改为您想要的密码。

### 添加真实二维码

目前系统使用邀请码文本代替二维码。如需生成真实二维码，可以：

1. 引入二维码库（如 `qrcode.js`）
2. 在 `viewInvitation` 函数中生成二维码

示例：
```javascript
// 引入 qrcode.js
// 在邀请函中生成二维码
new QRCode(document.getElementById('qrcode'), {
    text: app.code,
    width: 128,
    height: 128
});
```

---

## 🔧 本地开发

### 本地预览

```bash
cd visitor-system-h5

# 使用 Python 启动本地服务器
python3 -m http.server 8080

# 或使用 Node.js
npx serve .

# 然后访问 http://localhost:8080
```

### 文件结构

```
visitor-system-h5/
├── index.html          # 主页面
├── css/
│   └── style.css       # 样式文件
├── js/
│   └── app.js          # 业务逻辑
└── README.md           # 使用说明
```

---

## 💡 进阶功能（可选）

### 1. 短信通知（需要后端）

如果需要短信通知功能，需要搭建后端服务，调用阿里云/腾讯云短信API。

### 2. 数据统计

在 Firebase 中查看数据，或导出 CSV 进行统计分析。

### 3. 人脸识别

需要对接第三方人脸识别服务（如阿里云、腾讯云）。

### 4. 微信小程序版

使用微信开发者工具，将代码适配为微信小程序。

---

## ❓ 常见问题

### Q: 不使用 Firebase 可以吗？
**A:** 可以！如果不配置 Firebase，系统会自动使用浏览器本地存储。但数据只保存在当前设备，换设备后数据不共享。

### Q: 如何备份数据？
**A:** 
- **Firebase 模式**：Firebase 自动备份
- **本地存储模式**：定期导出 localStorage 数据

### Q: 支持多设备同步吗？
**A:** 使用 Firebase 模式支持多设备实时同步。本地存储模式不支持。

### Q: 数据安全吗？
**A:** 
- 身份证号已脱敏显示（只显示前4位和后4位）
- 建议使用 HTTPS（GitHub Pages 默认提供）
- 生产环境建议配置 Firebase 安全规则

### Q: 如何更新已部署的系统？
**A:** 修改代码后，重新推送到 GitHub，GitHub Pages 会自动更新（约 1-2 分钟）。

---

## 🛡️ Firebase 安全规则（生产环境）

生产环境建议配置以下安全规则：

```json
{
  "rules": {
    ".read": true,
    ".write": true,
    "applications": {
      "$appId": {
        ".validate": "newData.hasChildren(['name', 'phone', 'idCard', 'host', 'reason', 'date', 'status', 'code'])"
      }
    }
  }
}
```

---

## 📞 技术支持

如有问题，可以：
1. 查看浏览器控制台（F12）的错误信息
2. 检查 Firebase 配置是否正确
3. 确认 GitHub Pages 已正确启用

---

## 📄 开源协议

MIT License - 可自由使用、修改、分发。

---

**🎉 现在就开始部署您的访客系统吧！**

霖虾 🦐 | 2026-03-20