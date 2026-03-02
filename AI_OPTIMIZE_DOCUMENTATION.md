# AI优化功能调用文档

## 📋 概述

本文档详细说明了拼豆图纸生成器中AI优化功能的调用逻辑、API接口和修改方法。

---

## 🔄 调用流程

### 1. 用户触发流程

```
用户上传图片 → 点击"AI智能优化图片"按钮 → 调用handleAIOptimizeOpen函数 → 发送API请求 → 显示优化结果
```

### 2. 详细步骤

1. **用户操作**：点击"✨ AI智能优化图片"按钮
2. **前端验证**：检查是否已上传图片
3. **状态更新**：设置`isAIOptimizing = true`显示加载状态
4. **API调用**：向`/api/ai-optimize`发送POST请求
5. **结果处理**：
   - 成功：显示优化后的图片预览
   - 失败：显示错误提示
6. **用户选择**：可以选择"使用此图片"替换原图

---

## 📁 相关文件位置

### 前端代码
- **文件路径**：`src/app/page.tsx`
- **关键函数**：
  - `handleAIOptimizeOpen()` - 第650-680行左右
  - `handleUseAIOptimizedImage()` - 第682-695行左右
- **状态变量**：
  - `aiOptimizedImageSrc` - 存储优化后的图片
  - `isAIOptimizing` - 优化进行中的状态

### 后端API
- **文件路径**：`src/app/api/ai-optimize/route.ts`
- **端点**：`POST /api/ai-optimize`
- **功能**：接收图片和提示词，调用AI服务进行优化

---

## 🔧 前端调用代码详解

### 位置：`src/app/page.tsx`

```typescript
// 处理AI优化打开 - 改为直接优化
const handleAIOptimizeOpen = async () => {
  // 1. 验证是否已上传图片
  if (!originalImageSrc) {
    alert('请先上传图片');
    return;
  }
  
  // 2. 设置加载状态
  setIsAIOptimizing(true);
  
  try {
    // 3. 调用API
    const response = await fetch('/api/ai-optimize', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({
        imageData: originalImageSrc,  // Base64格式的图片数据
        prompt: '将这张图片转换为适合制作拼豆图案的风格，保持主要元素清晰，简化细节，增强色彩对比度，使其更适合像素化处理。'
      }),
    });

    // 4. 检查响应状态
    if (!response.ok) {
      throw new Error('AI优化失败');
    }

    // 5. 解析响应数据
    const data = await response.json();
    
    // 6. 处理优化结果
    if (data.optimizedImage) {
      setAiOptimizedImageSrc(data.optimizedImage);
      alert('AI优化完成！您可以选择使用优化后的图片。');
    } else {
      throw new Error('未收到优化后的图片');
    }
  } catch (error) {
    // 7. 错误处理
    console.error('AI优化失败:', error);
    alert(`AI优化失败：${error instanceof Error ? error.message : '未知错误'}`);
  } finally {
    // 8. 重置加载状态
    setIsAIOptimizing(false);
  }
};
```

### 使用优化后的图片

```typescript
const handleUseAIOptimizedImage = () => {
  if (aiOptimizedImageSrc) {
    // 替换原图
    setOriginalImageSrc(aiOptimizedImageSrc);
    // 清除优化结果
    setAiOptimizedImageSrc(null);
    // 重置其他状态
    setMappedPixelData(null);
    setGridDimensions(null);
    setColorCounts(null);
    setTotalBeadCount(0);
    setInitialGridColorKeys(new Set());
    
    // 重置手动上色模式
    setIsManualColoringMode(false);
    setSelectedColor(null);
    setIsEraseMode(false);
  }
};
```

---

## 🌐 API接口详解

### 端点信息
- **URL**：`/api/ai-optimize`
- **方法**：`POST`
- **Content-Type**：`application/json`

### 请求格式

```typescript
{
  imageData: string,  // Base64格式的图片数据（包含data:image/...前缀）
  prompt: string      // AI优化的提示词
}
```

### 响应格式

**成功响应（200）：**
```typescript
{
  optimizedImage: string  // Base64格式的优化后图片
}
```

**错误响应（400/500）：**
```typescript
{
  error: string  // 错误信息
}
```

---

## 🛠️ 如何修改调用方式

### 1. 修改默认提示词

**位置**：`src/app/page.tsx` 第665行左右

```typescript
// 当前默认提示词
prompt: '将这张图片转换为适合制作拼豆图案的风格，保持主要元素清晰，简化细节，增强色彩对比度，使其更适合像素化处理。'

// 修改为你想要的提示词
prompt: '你的自定义提示词'
```

### 2. 修改API端点

**位置**：`src/app/page.tsx` 第658行左右

```typescript
// 当前端点
const response = await fetch('/api/ai-optimize', {

// 修改为其他端点
const response = await fetch('https://your-api.com/optimize', {
```

### 3. 修改请求参数

**位置**：`src/app/page.tsx` 第662-666行左右

```typescript
// 当前参数
body: JSON.stringify({
  imageData: originalImageSrc,
  prompt: '...'
}),

// 添加更多参数
body: JSON.stringify({
  imageData: originalImageSrc,
  prompt: '...',
  style: 'cartoon',        // 新增：风格参数
  strength: 0.8,           // 新增：强度参数
  model: 'gpt-4-vision'    // 新增：模型选择
}),
```

### 4. 修改请求头

**位置**：`src/app/page.tsx` 第659-661行左右

```typescript
// 当前请求头
headers: {
  'Content-Type': 'application/json',
},

// 添加认证等
headers: {
  'Content-Type': 'application/json',
  'Authorization': 'Bearer YOUR_API_KEY',
  'X-Custom-Header': 'value'
},
```

### 5. 修改超时设置

```typescript
// 添加超时控制
const controller = new AbortController();
const timeoutId = setTimeout(() => controller.abort(), 30000); // 30秒超时

try {
  const response = await fetch('/api/ai-optimize', {
    method: 'POST',
    headers: {
      'Content-Type': 'application/json',
    },
    body: JSON.stringify({
      imageData: originalImageSrc,
      prompt: '...'
    }),
    signal: controller.signal  // 添加超时信号
  });
  
  clearTimeout(timeoutId);
  // ... 其他代码
} catch (error) {
  clearTimeout(timeoutId);
  if (error.name === 'AbortError') {
    alert('请求超时，请重试');
  }
  // ... 其他错误处理
}
```

---

## 🔌 后端API修改

### 位置：`src/app/api/ai-optimize/route.ts`

### 1. 修改AI服务提供商

当前可能使用的是OpenAI或其他服务，修改方法：

```typescript
// 找到API调用部分，通常在route.ts中
// 修改API密钥
const apiKey = process.env.OPENAI_API_KEY;  // 或其他环境变量

// 修改API端点
const apiEndpoint = 'https://api.openai.com/v1/...';  // 或其他服务商

// 修改请求格式
const requestBody = {
  // 根据新的API服务商调整参数
};
```

### 2. 添加图片预处理

```typescript
// 在发送给AI之前处理图片
function preprocessImage(imageData: string) {
  // 压缩图片
  // 调整尺寸
  // 格式转换
  return processedImageData;
}
```

### 3. 添加结果后处理

```typescript
// 处理AI返回的结果
function postprocessImage(aiResult: string) {
  // 格式转换
  // 质量优化
  // 添加水印等
  return finalImage;
}
```

---

## 📊 数据流图

```
┌─────────────┐
│  用户点击   │
│ AI优化按钮  │
└──────┬──────┘
       │
       ▼
┌─────────────────────┐
│ handleAIOptimizeOpen│
│   (前端函数)        │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│  fetch API请求      │
│  POST /api/ai-optimize
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│  后端API处理        │
│  route.ts           │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│  调用AI服务         │
│  (OpenAI/其他)      │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│  返回优化结果       │
└──────┬──────────────┘
       │
       ▼
┌─────────────────────┐
│  前端显示预览       │
│  用户可选择使用     │
└─────────────────────┘
```

---

## 🎯 常见修改场景

### 场景1：更换AI服务商（从OpenAI到其他）

1. 修改`src/app/api/ai-optimize/route.ts`
2. 更新API端点和认证方式
3. 调整请求和响应格式
4. 更新环境变量

### 场景2：添加多个优化选项

1. 在UI中添加选项按钮（风格选择等）
2. 修改`handleAIOptimizeOpen`传递额外参数
3. 后端API根据参数调整提示词或模型

### 场景3：批量优化

1. 修改上传逻辑支持多图片
2. 循环调用`handleAIOptimizeOpen`
3. 添加进度显示

### 场景4：本地AI模型

1. 修改API端点指向本地服务
2. 调整请求格式适配本地模型
3. 可能需要修改图片格式和大小

---

## 🔐 环境变量配置

在`.env.local`文件中配置：

```bash
# OpenAI配置（如果使用）
OPENAI_API_KEY=your_api_key_here
OPENAI_API_ENDPOINT=https://api.openai.com/v1

# 其他AI服务配置
CUSTOM_AI_API_KEY=your_key
CUSTOM_AI_ENDPOINT=https://your-service.com/api
```

---

## 📝 注意事项

1. **图片大小限制**：Base64编码会增加约33%的数据量，注意API请求大小限制
2. **超时处理**：AI处理可能需要较长时间，建议设置合理的超时时间
3. **错误处理**：确保所有可能的错误都有友好的提示
4. **成本控制**：AI API调用通常按次数或token计费，注意成本控制
5. **用户体验**：提供清晰的加载状态和进度提示

---

## 🐛 调试技巧

### 查看请求详情

```typescript
// 在handleAIOptimizeOpen中添加日志
console.log('发送的图片数据大小:', originalImageSrc.length);
console.log('使用的提示词:', prompt);
console.log('API响应:', data);
```

### 测试API端点

使用curl或Postman测试：

```bash
curl -X POST http://localhost:3000/api/ai-optimize \
  -H "Content-Type: application/json" \
  -d '{
    "imageData": "data:image/png;base64,...",
    "prompt": "测试提示词"
  }'
```

---

## 📞 技术支持

如有问题，请检查：
1. 浏览器控制台的错误信息
2. 网络请求的详细信息（Network标签）
3. 后端API的日志输出
4. 环境变量是否正确配置

---

**文档版本**：1.0  
**最后更新**：2024年  
**维护者**：面包君拼豆图纸生成器团队
