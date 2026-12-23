# statistics

匿名访客统计采集脚本，零依赖单文件 IIFE，采集 PV/UV、滚动深度、停留时长与自定义事件并上报到服务端。

## 接入方式

```html
<script>
  window.__STATS_CONFIG = {
    endpoint: 'https://你的外网域名/api/logs/visitor.html',
    debug: false
  };
</script>
<script src="statistics.js"></script>
```

也可以用 data 属性，避免内联脚本：

```html
<script src="statistics.js"
        data-endpoint="https://你的外网域名/api/logs/visitor.html"></script>
```

`endpoint` 未配置时脚本会输出一条 `console.warn` 并停止，不会发起任何请求。地址优先级：`window.__STATS_CONFIG.endpoint` > `data-endpoint` > 文件顶部 `DEFAULT_ENDPOINT`。

## 自定义事件

```js
window.Stat.track('signup_click', { plan: 'pro', source: 'pricing' });
window.Stat.getVisitorId(); // 当前访客 ID
```

## 上报字段

| 字段 | 类型 | 说明 |
|---|---|---|
| `type` | string | `pv` 浏览 / `ev` 自定义事件 / `stay` 停留离开 |
| `vid` | string | 访客 ID（localStorage 持久） |
| `sid` | string | 会话 ID（sessionStorage） |
| `url` | string | 当前完整 URL |
| `path` | string | pathname |
| `title` | string | 页面标题 |
| `ref` | string | referrer |
| `lang` | string | 浏览器语言 |
| `screen` | string | 屏幕分辨率，如 `1920x1080` |
| `tz` | string | IANA 时区 |
| `name` | string | 事件名（`ev`） |
| `props` | string | 事件属性 JSON（`ev`） |
| `dur` | int | 停留秒数（`stay`） |
| `scroll` | int | 最大滚动百分比 0-100（`stay`） |
