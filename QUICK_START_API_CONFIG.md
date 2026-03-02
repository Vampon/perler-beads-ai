# AI API密钥配置 - 快速开始

## 🚀 两种配置方式

### 方式1：本地配置文件（推荐开发环境）

```bash
# 1. 复制模板文件
cp .ai-config.example.json .ai-config.json

# 2. 编辑配置文件，填入你的密钥
# Windows: notepad .ai-config.json
# Mac/Linux: nano .ai-config.json

# 3. 启动开发服务器
npm run dev
```

配置文件格式：
```json
{
  "VOLC_ACCESS_KEY_ID": "你的AccessKeyID",
  "VOLC_SECRET_ACCESS_KEY": "你的SecretAccessKey"
}
```

### 方式2：环境变量（推荐生产环境）

创建 `.env.local` 文件：
```bash
VOLC_ACCESS_KEY_ID=你的AccessKeyID
VOLC_SECRET_ACCESS_KEY=你的SecretAccessKey
```

## 📖 详细文档

查看完整配置指南：[API_CONFIG_GUIDE.md](./API_CONFIG_GUIDE.md)

## ✅ 验证配置

启动服务器后，控制台会显示：
- ✅ 从环境变量读取API密钥成功
- 或 ✅ 从本地配置文件读取API密钥成功

## 🔐 安全提醒

- ⚠️ 不要将 `.ai-config.json` 提交到Git
- ⚠️ 不要在代码中硬编码密钥
- ✅ 已自动添加到 `.gitignore`
