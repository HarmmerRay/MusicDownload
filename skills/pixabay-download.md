# Pixabay Music 音频下载技能

## 适用场景

下载免版权 BGM、背景音乐、音效素材。CC0 协议，可商用。

## 前置条件

- 已登录的 Chrome 浏览器（通过 opencli browser 绑定）
- Pixabay 有 Cloudflare 验证，必须用真实浏览器会话绕过

## 操作步骤

### 1. 绑定浏览器会话

```bash
opencli browser pixabay open "https://pixabay.com/music/"
```

### 2. 浏览找到目标曲目

在 Pixabay Music 页面按风格/情绪筛选：
- 搜索关键词：`electronic upbeat`、`light pop`、`cinematic`
- 筛选条件：`duration=0-30`（短曲）、`mood=uplifting`

### 3. 进入曲目页面

点击曲目进入详情页，URL 格式如：
```
https://pixabay.com/music/electronic-chrome-pulse-30-sec-edit-514117/
```

### 4. 注入 Play Hook 拦截器

Pixabay 有前端防护，音频 URL 在点击播放前不会出现在 DOM 中。注入拦截器：

```javascript
// 注入 Hook
window._audioUrls = [];
var origPlay = window.HTMLMediaElement.prototype.play;
window.HTMLMediaElement.prototype.play = function() {
  if (this.src) window._audioUrls.push(this.src);
  return origPlay.apply(this, arguments);
};
// 同时拦截 src 属性 setter
var origSrc = Object.getOwnPropertyDescriptor(HTMLMediaElement.prototype, 'src');
if (origSrc && origSrc.set) {
  Object.defineProperty(HTMLMediaElement.prototype, 'src', {
    get: origSrc.get,
    set: function(v) { window._audioUrls.push(v); return origSrc.set.call(this, v); },
    configurable: true
  });
}
```

### 5. 点击播放按钮

在页面上找到播放按钮并点击。音频开始播放后，URL 已被拦截器捕获：

```javascript
window._audioUrls
// → ["https://cdn.pixabay.com/audio/2026/04/11/audio_bb61e08f0a.mp3"]
```

### 6. 下载

```bash
curl -sL -o "track-name.mp3" "https://cdn.pixabay.com/audio/2026/04/11/audio_bb61e08f0a.mp3"
```

Pixabay CDN 无鉴权，URL 永久有效。

## 批量下载技巧

用 `execute_code` 脚本循环多个曲目页面：

```python
from hermes_tools import terminal
import time

tracks = [
    "https://pixabay.com/music/electronic-track-1/",
    "https://pixabay.com/music/pop-track-2/",
    # ...
]

for i, url in enumerate(tracks):
    terminal(f'opencli browser pixabay open "{url}"')
    time.sleep(3)
    # 注入拦截器
    terminal('opencli browser pixabay eval "..."')
    # 点击播放
    terminal('opencli browser pixabay click <play_btn_id>')
    time.sleep(1)
    # 获取 URL
    result = terminal('opencli browser pixabay eval "window._audioUrls"')
    # curl 下载
    # ...
```

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| Cloudflare 拦截 | 必须用真实 Chrome 会话（`opencli browser bind`），不能用 curl/headless |
| 播放按钮找不到 | 用 `opencli browser pixabay state` 查看页面元素 |
| URL 为空 | 确保拦截器注入在点击播放之前 |
