# API密钥配置功能更新说明

## 📋 更新概述

已将API密钥配置方式从**仅支持环境变量**升级为**支持环境变量和本地配置文件两种方式**。

---

## 🔄 主要改动

### 1. 修改的文件

#### `src/app/api/ai-optimize/route.ts`

**改动位置**：第10-40行左右

**改动内容**：
- 原来：只从环境变量读取
- 现在：优先从环境变量读取，如果不存在则从本地配置文件读取

**新增功能**：
```typescript
// 优先级：环境变量 > 本地配置文件
const getApiKeys = () => {
  // 1. 尝试从环境变量读取
  let accessKeyId = process.env.VOLC_ACCESS_KEY_ID;
  let secretAccessKey = process.env.VOLC_SECRET_ACCESS_KEY;

  // 2. 如果环境变量不存在，从本地配置文件读取
  if (!accessKeyId || !secretAccessKey) {
    // 读取项目根目录的 .ai-config.json
    // ...
  }

  // 3. 如果都不存在，抛出错误
  if (!accessKeyId || !secretAccessKey) {
    throw new Error('Missing API keys...');
  }

  return { accessKeyId, secretAccessKey };
};
```

### 2. 新增的文件

#### `.ai-config.example.json`
- **用途**：配置文件模板
- **内容**：包含配置字段示例
- **状态**：可以提交到Git

#### `.ai-config.json`
- **用途**：实际的配置文件（用户创建）
- **内容**：包含真实的API密钥
- **状态**：已添加到.gitignore，不会提交到Git

#### `API_CONFIG_GUIDE.md`
- **用途**：详细的配置指南
- **内容**：
  - 两种配置方式的详细说明
  - 快速开始指南
  - 常见问题解答
  - 安全建议
  - 配置优先级说明

#### `QUICK_START_API_CONFIG.md`
- **用途**：快速开始指南
- **内容**：最简化的配置步骤

### 3. 更新的文件

#### `.gitignore`
- **新增内容**：
```
# AI API配置文件（包含敏感信息）
.ai-config.json
```

---

## 🎯 使用方法

### 方法1：本地配置文件（推荐开发环境）

```bash
# 步骤1：复制模板
cp .ai-config.example.json .ai-config.json

# 步骤2：编辑配置文件
# 将模板中的占位符替换为真实密钥

# 步骤3：启动服务器
npm run dev
```

### 方法2：环境变量（推荐生产环境）

```bash
# 创建 .env.local 文件
echo "VOLC_ACCESS_KEY_ID=your_key" > .env.local
echo "VOLC_SECRET_ACCESS_KEY=your_secret" >> .env.local

# 启动服务器
npm run dev
```

---

## 🔍 配置优先级

系统按以下顺序查找配置：

```
1. 环境变量 (process.env.VOLC_ACCESS_KEY_ID)
   ↓ 如果不存在
2. 本地配置文件 (.ai-config.json)
   ↓ 如果不存在
3. 抛出错误
```

---

## ✅ 验证方法

启动开发服务器后，查看控制台输出：

**成功读取环境变量：**
```
✅ 从环境变量读取API密钥成功
```

**成功读取配置文件：**
```
✅ 从本地配置文件读取API密钥成功
```

**读取失败：**
```
❌ 读取本地配置文件失败: [错误信息]
```

---

## 🔐 安全性改进

### 新增的安全措施

1. **自动添加到.gitignore**
   - `.ai-config.json` 已添加到忽略列表
   - 防止意外提交敏感信息

2. **配置文件模板**
   - 提供 `.ai-config.example.json` 作为参考
   - 不包含真实密钥，可以安全提交

3. **错误提示优化**
   - 明确提示缺少哪些配置
   - 提供配置方法的建议

4. **日志输出**
   - 显示配置来源（环境变量或文件）
   - 便于调试和验证

---

## 📊 对比表

| 特性 | 之前 | 现在 |
|------|------|------|
| 配置方式 | 仅环境变量 | 环境变量 + 配置文件 |
| 开发便利性 | ⭐⭐⭐ | ⭐⭐⭐⭐⭐ |
| 生产环境 | ✅ | ✅ |
| 配置灵活性 | 低 | 高 |
| 文档完善度 | 无 | 完善 |
| 安全性 | ✅ | ✅✅ |

---

## 🎁 额外好处

### 1. 开发体验提升
- 不需要每次都设置环境变量
- 配置文件更直观易懂
- 快速切换不同的API密钥

### 2. 团队协作友好
- 提供配置模板
- 清晰的配置文档
- 统一的配置方式

### 3. 部署灵活性
- 开发环境用配置文件
- 生产环境用环境变量
- 两种方式互不干扰

---

## 🐛 常见问题

### Q: 两种方式可以同时使用吗？
A: 可以，但环境变量优先级更高。如果设置了环境变量，配置文件会被忽略。

### Q: 配置文件放在哪里？
A: 必须放在项目根目录（与package.json同级），文件名必须是 `.ai-config.json`

### Q: 如何知道使用的是哪种配置？
A: 启动服务器后查看控制台输出，会显示配置来源。

### Q: 配置文件格式错误怎么办？
A: 参考 `.ai-config.example.json` 模板，确保是有效的JSON格式。

---

## 📝 迁移指南

### 从环境变量迁移到配置文件

```bash
# 1. 创建配置文件
cp .ai-config.example.json .ai-config.json

# 2. 从 .env.local 复制密钥到 .ai-config.json

# 3. （可选）删除 .env.local 中的相关配置

# 4. 重启服务器
```

### 从配置文件迁移到环境变量

```bash
# 1. 从 .ai-config.json 复制密钥到 .env.local

# 2. （可选）删除或重命名 .ai-config.json

# 3. 重启服务器
```

---

## 🔄 后续计划

可能的未来改进：
- [ ] 支持多个API服务商配置
- [ ] 支持配置文件加密
- [ ] 提供配置验证工具
- [ ] 支持配置热重载

---

## 📞 技术支持

如有问题，请查看：
1. [API_CONFIG_GUIDE.md](./API_CONFIG_GUIDE.md) - 详细配置指南
2. [QUICK_START_API_CONFIG.md](./QUICK_START_API_CONFIG.md) - 快速开始
3. [AI_OPTIMIZE_DOCUMENTATION.md](./AI_OPTIMIZE_DOCUMENTATION.md) - AI优化功能文档

---

**更新日期**：2024年  
**版本**：2.0  
**维护者**：面包君拼豆图纸生成器团队
