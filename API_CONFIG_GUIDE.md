# AI API密钥配置指南

## 📋 概述

本项目支持两种方式配置AI API密钥：
1. **环境变量**（推荐用于生产环境）
2. **本地配置文件**（推荐用于开发环境）

系统会按照以下优先级读取配置：
```
环境变量 > 本地配置文件
```

---

## 🔧 方法1：使用环境变量（推荐）

### 开发环境

在项目根目录创建 `.env.local` 文件：

```bash
VOLC_ACCESS_KEY_ID=your_access_key_id_here
VOLC_SECRET_ACCESS_KEY=your_secret_access_key_here
```

### 生产环境

在部署平台（如Vercel、Netlify等）的环境变量设置中添加：

- `VOLC_ACCESS_KEY_ID`
- `VOLC_SECRET_ACCESS_KEY`

---

## 📁 方法2：使用本地配置文件

### 步骤1：创建配置文件

在项目根目录创建 `.ai-config.json` 文件：

```json
{
  "VOLC_ACCESS_KEY_ID": "your_access_key_id_here",
  "VOLC_SECRET_ACCESS_KEY": "your_secret_access_key_here"
}
```

### 步骤2：填写密钥

将 `your_access_key_id_here` 和 `your_secret_access_key_here` 替换为你的实际密钥。

### 步骤3：添加到.gitignore

确保 `.ai-config.json` 已添加到 `.gitignore` 文件中，避免泄露密钥：

```
# AI配置文件（包含敏感信息）
.ai-config.json
```

---

## 🎯 快速开始

### 使用模板文件

项目提供了配置模板文件 `.ai-config.example.json`：

```bash
# 复制模板文件
cp .ai-config.example.json .ai-config.json

# 编辑配置文件，填入你的密钥
# Windows: notepad .ai-config.json
# Mac/Linux: nano .ai-config.json
```

---

## 🔍 配置验证

启动开发服务器后，查看控制台输出：

```bash
npm run dev
```

成功读取配置时会显示：
- ✅ 从环境变量读取API密钥成功
- 或 ✅ 从本地配置文件读取API密钥成功

失败时会显示：
- ❌ 读取本地配置文件失败: [错误信息]

---

## 📝 配置文件格式说明

### 完整配置示例

```json
{
  "VOLC_ACCESS_KEY_ID": "AKLT1234567890abcdef",
  "VOLC_SECRET_ACCESS_KEY": "MWYxZjRmNmU5YzI3NGE4ZGJhNzk1ZTBjMmQ0YjNhNWU="
}
```

### 字段说明

| 字段 | 说明 | 必填 |
|------|------|------|
| `VOLC_ACCESS_KEY_ID` | 火山引擎访问密钥ID | ✅ |
| `VOLC_SECRET_ACCESS_KEY` | 火山引擎访问密钥Secret | ✅ |

---

## 🔐 安全建议

### ⚠️ 重要提醒

1. **永远不要**将包含真实密钥的配置文件提交到Git仓库
2. **永远不要**在代码中硬编码密钥
3. **定期更换**API密钥
4. **限制权限**：只授予必要的API权限

### 最佳实践

1. **开发环境**：使用 `.ai-config.json` 或 `.env.local`
2. **生产环境**：使用平台提供的环境变量功能
3. **团队协作**：通过安全渠道分享密钥，不要通过Git
4. **备份密钥**：将密钥保存在安全的密码管理器中

---

## 🐛 常见问题

### Q1: 提示"Missing API keys"错误

**原因**：未正确配置API密钥

**解决方案**：
1. 检查 `.ai-config.json` 文件是否存在于项目根目录
2. 检查文件内容格式是否正确（必须是有效的JSON）
3. 检查密钥字段名是否正确
4. 重启开发服务器

### Q2: 配置文件不生效

**原因**：环境变量优先级更高

**解决方案**：
1. 检查是否设置了环境变量
2. 删除 `.env.local` 中的相关配置
3. 重启开发服务器

### Q3: JSON格式错误

**原因**：配置文件格式不正确

**解决方案**：
1. 使用JSON验证工具检查格式
2. 确保使用双引号，不要使用单引号
3. 确保没有多余的逗号
4. 参考 `.ai-config.example.json` 模板

### Q4: 文件路径问题

**原因**：配置文件位置不正确

**解决方案**：
- 确保 `.ai-config.json` 在项目根目录（与 `package.json` 同级）
- 不要放在 `src` 或其他子目录中

---

## 📂 文件结构

```
项目根目录/
├── .ai-config.json          # 实际配置文件（不提交到Git）
├── .ai-config.example.json  # 配置模板（可以提交）
├── .env.local               # 环境变量文件（不提交到Git）
├── .gitignore               # 确保包含敏感文件
├── package.json
└── src/
    └── app/
        └── api/
            └── ai-optimize/
                └── route.ts  # API路由文件
```

---

## 🔄 配置优先级详解

系统按以下顺序查找配置：

1. **环境变量** (`process.env.VOLC_ACCESS_KEY_ID`)
   - 如果存在，直接使用
   - 适用于生产环境

2. **本地配置文件** (`.ai-config.json`)
   - 如果环境变量不存在，读取此文件
   - 适用于开发环境

3. **抛出错误**
   - 如果两者都不存在，抛出错误提示

---

## 💡 使用建议

### 开发环境推荐配置

使用 `.ai-config.json`：
- ✅ 简单直观
- ✅ 易于修改
- ✅ 不影响其他环境变量

### 生产环境推荐配置

使用环境变量：
- ✅ 更安全
- ✅ 符合12-factor应用原则
- ✅ 便于CI/CD集成

---

## 📞 获取API密钥

### 火山引擎

1. 访问 [火山引擎控制台](https://console.volcengine.com/)
2. 进入"访问控制" > "访问密钥"
3. 创建新的访问密钥
4. 复制 Access Key ID 和 Secret Access Key

---

## 🔄 更新配置

### 修改密钥

1. 编辑 `.ai-config.json` 文件
2. 保存文件
3. 重启开发服务器

### 切换配置方式

从配置文件切换到环境变量：
1. 在 `.env.local` 中添加密钥
2. 删除或重命名 `.ai-config.json`
3. 重启服务器

---

## ✅ 配置检查清单

部署前请确认：

- [ ] 密钥已正确配置（环境变量或配置文件）
- [ ] `.ai-config.json` 已添加到 `.gitignore`
- [ ] 没有在代码中硬编码密钥
- [ ] 生产环境使用环境变量而非配置文件
- [ ] 密钥权限已正确设置
- [ ] 已测试API调用是否正常

---

**文档版本**：1.0  
**最后更新**：2024年  
**维护者**：面包君拼豆图纸生成器团队
