# 酷狗音乐音频下载技能

## 适用场景

从酷狗音乐 Web 端下载歌曲（128kbps MP3），个人学习使用。

## 前置条件

- 已登录酷狗账号的 Chrome 浏览器（通过 opencli browser 绑定）
- 登录方式：打开 `https://www.kugou.com/` → 点击「登录」→ 扫码或账号登录

## 操作步骤

### 1. 绑定浏览器会话

```bash
opencli browser kugou bind
# 或直接打开
opencli browser kugou open "https://www.kugou.com/"
```

### 2. 找到目标歌曲

**方式一：搜索**

```bash
opencli browser kugou type 2 "歌曲名 歌手名"
opencli browser kugou keys "Return"
```

**方式二：直接进入歌曲页面**

从首页新歌列表、排行榜等入口点击歌曲，或直接拼接 URL：

```bash
opencli browser kugou open "https://www.kugou.com/mixsong/<hash>.html"
```

### 3. 直接读取 Audio 元素 src

酷狗 Web 端**不需要 Play Hook**，页面加载后 `<audio>` 元素已包含完整 MP3 地址：

```javascript
// 方式一：直接读 audio.src
var audio = document.querySelector('audio');
audio.src
// → "https://webfs.kugou.com/202606201346/.../song.mp3"

// 方式二：读 currentSrc（更可靠）
audio.currentSrc
// → 同上
```

### 4. 下载

```bash
curl -sL -o "歌曲名-歌手名.mp3" "https://webfs.kugou.com/202606201346/.../song.mp3"
```

### 5. 验证

```bash
# 检查文件
file "歌曲名-歌手名.mp3"
# → Audio file with ID3 version 2.3.0, contains: MPEG ADTS, layer III

# 查看音质信息
ffprobe "歌曲名-歌手名.mp3" 2>&1 | grep -E "Duration|bitrate|title|artist"
```

## 完整示例脚本

```python
from hermes_tools import terminal
import json, os

def download_kugou(song_page_url, output_dir="/tmp/music"):
    os.makedirs(output_dir, exist_ok=True)
    
    # 1. 打开歌曲页面
    terminal(f'opencli browser kugou open "{song_page_url}"')
    
    # 2. 读取 audio src
    result = terminal(
        'opencli browser kugou eval "'
        'var a = document.querySelector(\'audio\');'
        'JSON.stringify({src: a?.src, title: document.title})"'
    )
    data = json.loads(result)
    audio_url = data['src']
    
    # 3. 提取歌曲名
    title = data['title'].split('_')[0]  # "浮生若梦_周深_..." → "浮生若梦"
    artist = data['title'].split('_')[1] if '_' in data['title'] else 'unknown'
    filename = f"{artist}-{title}.mp3"
    
    # 4. 下载
    terminal(f'curl -sL -o "{output_dir}/{filename}" "{audio_url}"')
    print(f"✅ Downloaded: {filename}")
    return f"{output_dir}/{filename}"

# 使用
download_kugou("https://www.kugou.com/mixsong/f27t7ifa.html")
# → ✅ Downloaded: 周深-浮生若梦.mp3
```

## 注意事项

| 项目 | 说明 |
|------|------|
| **音质** | Web 端固定 128kbps MP3，44100Hz stereo。更高音质需 VIP 或酷狗客户端 |
| **URL 时效** | 音频 URL 含时间戳签名（如 `202606201346`），**有效期约数小时**，过期后需重新打开页面获取新 URL |
| **VIP 歌曲** | 部分 VIP 歌曲可能只有试听片段（前30秒），完整版需 VIP 账号 |
| **版权** | 下载的音乐受版权保护，仅供个人学习使用 |

## 常见问题

| 问题 | 解决方案 |
|------|----------|
| `audio.src` 为空 | 页面可能未完全加载，等待 3 秒后重试；或检查是否需要先点击播放一次 |
| URL 已过期（403/404） | 重新打开歌曲页面，获取新的带时间戳签名的 URL |
| 只有试听片段 | 该歌曲需要 VIP，登录 VIP 账号后重试 |
| 下载文件无法播放 | 检查 URL 是否完整，某些特殊字符需要 URL encode |
