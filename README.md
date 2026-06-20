# 🎵 MusicDownload

通用音乐/音频下载工具集 — 通过浏览器音频拦截技术，从各大平台获取音频文件。

## ✨ 支持平台

| 平台 | 状态 | 音质 | 协议 | 说明 |
|------|------|------|------|------|
| **Pixabay Music** | ✅ 可用 | 高（256kbps+） | CC0 免版权 | 免登录，适合 BGM 素材库 |
| **酷狗音乐** | ✅ 可用 | 标准（128kbps） | 受版权保护 | 需登录，个人使用 |

### 即将支持

| 平台 | 状态 | 备注 |
|------|------|------|
| QQ音乐 | 🔨 开发中 | NCM 加密格式，需解密 |
| 网易云音乐 | 🔨 开发中 | 同样使用浏览器拦截法 |
| 酷我音乐 | 🔨 开发中 | — |

## 🔧 技术原理

### 浏览器音频拦截法

所有流媒体平台的 Web 播放器最终都必须将音频 URL 交给浏览器的 `<audio>` 元素播放。**不管前端代码怎么加密、混淆，最终 Audio 元素的 `src` 属性一定会暴露真实 URL。**

两种拦截策略：

**策略一：直接读取（适用于酷狗等）**

页面加载时，`<audio>` 元素已包含完整 MP3 地址，直接读取即可：

```javascript
const audioUrl = document.querySelector('audio').src;
// → "https://webfs.kugou.com/202606201346/.../song.mp3"
```

**策略二：Play Hook 拦截（适用于 Pixabay 等有防护的平台）**

注入 JS Hook，拦截 `HTMLMediaElement.prototype.play`，用户点击播放后捕获 URL：

```javascript
window._audioUrls = [];
const origPlay = window.HTMLMediaElement.prototype.play;
window.HTMLMediaElement.prototype.play = function() {
  if (this.src) window._audioUrls.push(this.src);
  return origPlay.apply(this, arguments);
};
// 用户点击播放后 → window._audioUrls 里就是真实 CDN 地址
```

### 下载流程

```bash
# 拿到 URL 后直接 curl
curl -sL -o "song.mp3" "https://cdn.example.com/audio/xxx.mp3"
```

### 注意事项

- ⚠️ **URL 时效性**：酷狗等平台的音频 URL 包含时间戳签名，有效期通常数小时
- ⚠️ **音质限制**：酷狗 Web 端默认 128kbps，更高音质需要 VIP 或客户端
- ⚠️ **版权声明**：下载的受版权保护的音乐仅供个人学习使用，请勿用于商业用途

## 📁 项目结构

```
MusicDownload/
├── README.md                  # 本文档
├── skills/
│   ├── pixabay-download.md    # Pixabay Music 下载技能
│   └── kugou-download.md      # 酷狗音乐下载技能
└── examples/
    └── (示例脚本)
```

## 🤝 贡献

欢迎提交 Issue 或 PR，支持更多平台！

## 📄 License

MIT
