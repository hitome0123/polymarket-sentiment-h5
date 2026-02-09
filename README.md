# Polymarket 市场情绪指数 H5

基于 Polymarket 预测市场数据，实时展示热门事件的群众情绪指数，通过 AI 深度解读帮助用户理解市场变化。

## 产品特点

- 📊 **实时情绪指数** - 将复杂的预测市场数据转化为简单的 0-100 分数
- 🤖 **AI 深度解读** - 不只是显示数据，更告诉用户"为什么"和"接下来会怎样"
- 📱 **移动端优先** - H5 页面，随时随地查看
- ⚡ **零成本使用** - 用户无需注册 Polymarket 账户

## 核心功能

### 1. 热门事件列表
显示当前最热门的 10 个预测市场事件，按 24 小时交易量排序

### 2. 情绪指数计算
基于当前概率和交易量，计算 0-100 的情绪指数：
- 0-30：极度悲观 😰
- 30-50：偏悲观 😟
- 50-70：中性 😐
- 70-85：乐观 😊
- 85-100：极度乐观 🔥

### 3. AI 深度解读（核心竞争力）
点击任意事件，获得 4 个 AI 分析模块：
- 📈 **情绪趋势分析** - 为什么涨/跌，关键转折点
- 💡 **数据洞察** - 关键指标解读
- ⚠️ **风险提示** - 情绪过热/过冷警告
- 📊 **市场启示** - 历史对比和参考

### 4. 7天趋势图
使用 ECharts 展示情绪指数的 7 天变化趋势

## 技术栈

- **前端**：纯 HTML/CSS/JavaScript（单文件应用）
- **图表**：ECharts 5.4.3
- **数据源**：Polymarket API（免费，无需 Key）
- **AI**：Coze API
- **部署**：Cloudflare Pages

## 快速开始

### 本地预览

直接用浏览器打开 `index.html` 即可：

```bash
# macOS
open index.html

# Linux
xdg-open index.html

# Windows
start index.html
```

或者使用本地服务器（避免 CORS 问题）：

```bash
# Python 3
python3 -m http.server 8000

# Node.js
npx http-server -p 8000
```

然后访问：http://localhost:8000

### 配置 Coze Bot

**当前状态**：代码中使用的是临时 Bot（销冠AI），建议创建专用 Bot。

1. 按照 `COZE_BOT_SETUP.md` 创建专用 Bot
2. 获取新的 Bot ID
3. 更新 `index.html` 中的配置：

```javascript
const CONFIG = {
    // ...
    COZE_BOT_ID: '你的新Bot ID', // 替换这里
    // ...
};
```

## 部署到 Cloudflare Pages

### 前置要求
- Cloudflare 账号
- Cloudflare API Token

### 部署命令

```bash
CLOUDFLARE_API_TOKEN="4G1oF9Qnovo73qZcVAl2mIEg_PqWnvJld6e7yx_Y" \
npx wrangler pages deploy ~/polymarket-sentiment-h5/ \
  --project-name=polymarket-sentiment
```

### 访问地址

部署成功后，访问：
```
https://polymarket-sentiment.pages.dev
```

## API 说明

### Polymarket API

**获取热门市场**
```javascript
GET https://gamma-api.polymarket.com/markets
参数：
  - limit: 50
  - closed: false
  - archived: false
```

**注意**：Polymarket API 免费且无需认证，但可能有速率限制。

### Coze API

**调用 Bot 分析**
```javascript
POST https://api.coze.cn/v1/chat
Headers:
  - Authorization: Bearer {PAT_TOKEN}
  - Content-Type: application/json
Body:
  {
    "bot_id": "...",
    "user_id": "...",
    "additional_messages": [...]
  }
```

**费用**：根据 Coze 计费规则，可能产生 API 调用费用。

## 文件结构

```
polymarket-sentiment-h5/
├── index.html              # 主应用文件（HTML + CSS + JS）
├── README.md               # 项目说明
├── COZE_BOT_SETUP.md       # Coze Bot 配置指南
└── .gitignore              # Git 忽略文件（如果需要）
```

## 开发说明

### 情绪指数算法

```javascript
情绪指数 = 基础概率分 + 交易量热度加成

基础概率分 = 当前概率 × 100
交易量热度加成 = min(交易量 / 100000 × 20, 20) × 0.2

最终分数限制在 0-100 之间
```

### 趋势图数据

**当前实现**：使用模拟数据（7天随机波动）

**TODO**：集成 Polymarket 历史价格 API
```
GET https://clob.polymarket.com/prices-history
参数：
  - market: {market_id}
  - interval: day
  - fidelity: 7
```

### AI Prompt 模板

详见 `buildAIPrompt()` 函数，包含：
- 事件描述
- 当前数据
- 4 个模块要求
- 输出格式规范

## 性能优化

### 已实现
- ✅ 单文件应用，无构建步骤
- ✅ CDN 加载 ECharts
- ✅ 按需加载 AI 解读
- ✅ 响应式设计

### 待优化
- ⏳ 缓存市场数据（减少 API 调用）
- ⏳ 图片懒加载
- ⏳ PWA 支持（离线访问）

## 浏览器兼容性

- ✅ Chrome/Edge 90+
- ✅ Safari 14+
- ✅ Firefox 88+
- ✅ 移动端浏览器

**注意**：需要支持 ES6+ 语法（async/await、fetch 等）

## 已知问题

1. **历史数据**：当前使用模拟数据，需要对接真实 API
2. **CORS**：如果本地打开 HTML 文件，可能遇到 CORS 问题（建议用本地服务器）
3. **API 限流**：频繁刷新可能触发 Polymarket 或 Coze 的限流

## 后续优化

### V2 功能
- 📱 PWA（添加到主屏幕）
- 🔔 Telegram 推送（情绪指数突变告警）
- 📊 更多可视化（对比图、相关性分析）
- 🎯 个性化（收藏关注的事件）
- 🌐 多语言支持

### 商业化方向
- 💰 高级解读（GPT-4 深度分析）
- 📈 历史数据查询
- 🤝 API 开放

## License

MIT

## 联系方式

如有问题或建议，欢迎反馈！

---

**开发时间**：33 小时（预计）
**开发进度**：MVP 完成 ✅
