# 逐句复读机（v2 · 本地音轨 + 线上视频 + 朗读 三引擎）

配合库里的三套笔记用：**YouTube 40 集 / B 站 19 集 / 小猪佩奇 29 集**。
页面不引任何 CDN；本地模式只读本机文件，离线也能用。

---

## 一、日常怎么用（不用命令行、不用双击任何 bat）

| 入口 | 位置 | 说明 |
| --- | --- | --- |
| ▶ 逐句复读机 | Obsidian 左侧边栏图标 | 打开侧边栏播放器；本机服务没跑时**自动拉起**（约 2 秒） |
| ⏻ 启动本机后台服务 | Obsidian 左侧边栏图标 | 只启动后台服务，不开界面；已在跑会提示端口 |
| 每篇笔记里的播放器 | 「▶ 逐句精读 / ▶ 逐句精听」下方 | 单集嵌入版，左上角自带「音源」切换键 |
| 命令面板 | `Ctrl+P` → 搜「逐句」 | 打开 / 当前笔记定位 / 切音源 / 重启服务 / 打开大纲 / 浏览器打开 |

本机服务：`http://127.0.0.1:8848/`（`/health.json` 返回 `{"ok":true}` 表示在跑）。
开机登录自动启动，另有守护任务每 3 分钟探活、挂了自动拉起，平时完全不用管。

---

## 二、三种音源（每集都有切换键）

| 模式 | 声音从哪来 | 点句行为 | 适用 |
| --- | --- | --- | --- |
| **本地**（默认） | 本机 `media/yt|bili/*.m4a|webm|mp3`，原生 `<audio>` | 点句 → 跳到该句起点并**接着播**，高亮与声音同一条时间轴 | 最稳，离线可用 |
| **线上** | YouTube（`youtube-nocookie` + JS API）/ B 站官方播放器 | 点句 → `seekTo` 定位，接口不通时重载 iframe 兜底 | 换设备、或本机服务没起来时 |
| **朗读** | 系统英式发音（SpeechSynthesis，优先 Google UK / Microsoft Hazel） | 点句 → 逐句朗读，适合跟读、盲听 | 佩奇库默认；没有原声时间轴的场景 |

- 佩奇库（29 集）没有原声时间轴，固定走「朗读」；原片用笔记里的 B 站框。
- 本机音轨缺失时自动降级「朗读」，不会卡死。
- GitHub Pages 页面是 `https`，不能直接读 `http://127.0.0.1` 的音频；在那里点「本地」会新开本机版标签页。

---

## 三、实现要点（为什么以前"只换字幕不出声"）

1. **Range 支持**：Python 自带 `http.server` 不支持 `Range`，浏览器无法 seek，点句只能改高亮。现用 `tools/serve.py`，对 `bytes=a-b` / `bytes=-N` 返回 `206 + Content-Range`，并声明 `Accept-Ranges: bytes`。
2. **服务真的在跑**：计划任务用 `pythonw.exe -X utf8 tools/serve.py`，日志写文件（`pythonw` 没有 stderr，写 stderr 会直接崩）；`/health.json` 探活；守护任务 `EnglishLinePlayerKeepAlive` 每 3 分钟探一次。
3. **播放器重写**：本地模式用原生 `<audio>` + 80ms `tick()` 驱动高亮与句末判定；`playbackRate` 直接生效；进度条可拖；连播时直接接下一句不断档。
4. **手势**：`play()` 的 Promise 做了 catch，被浏览器拦时不报错；用户点任意按钮/句子即获得手势。

---

## 四、页面参数

- 完整版：`index.html?lib=yt|bili|peppa&n=01&mode=local|online|tts`
- 嵌入版（笔记里用）：再加 `embed=1`，隐藏库切换与选集，只留「音源」和「⤢ 独立窗口」
- `switch.html`：按 host 自动补 `mode` 后重定向（本地 → local，Pages → online）
- 线上站点：`https://xiongzihan020110.github.io/english-player/`

---

## 五、快捷键

| 按键 | 作用 |
| --- | --- |
| 空格 | 播放 / 暂停 |
| ← / → | 上一句 / 下一句 |
| R | 重播本句 |
| 1–5 | 速度 0.75 / 0.9 / 1.0 / 1.1 / 1.25 |
| H | 显示 / 隐藏中文 |

输入框、下拉框聚焦时不响应。

---

## 六、数据

| 库 | 集数 | 句数 | 音轨 |
| --- | --- | --- | --- |
| YouTube（`data/yt40.js`） | 40 | 8,950 | 24 个 `.m4a` + 16 个 `.webm`，与 `dur` 误差 < 1 秒 |
| B 站（`data/bili19.js`） | 19（第 03 集需大会员，已剔除） | 3,916 | 19 个 `.mp3` |
| 佩奇（`data/peppa.js`） | 29 | 1,023 | 无（朗读模式） |

中文只译每集关键句（YouTube 覆盖率 11.81%、B 站 15.40%），未匹配的句子显示「（本条无对应中文译文）」，不是漏译。

---

## 七、目录结构

```
逐句复读机/
├── index.html              播放器（CSS/JS 全内联）
├── switch.html             双源重定向壳
├── site-config.js          可选 BASE_URL
├── 启动复读机.bat           手动兜底：起服务并开浏览器
├── data/{yt40,bili19,peppa}.js
├── media/yt/*.m4a|webm     YouTube 音轨（≈580MB）
├── media/bili/*.mp3        B 站音轨（≈134MB）
├── tools/
│   ├── serve.py            本地服务（Range + /health.json）
│   ├── keepalive.ps1       探活拉起
│   ├── install-autostart.ps1 / uninstall-autostart.ps1
│   ├── repair.ps1          一键重注册任务 + 自检
│   └── deploy-gh-pages.ps1 推到 GitHub Pages
└── _site/                  Pages 用静态站（不含 media）
```

---

## 八、出问题怎么办

| 现象 | 处理 |
| --- | --- |
| 笔记里框是空白 | 点左侧 **⏻** 图标一次，2 秒后 `Ctrl+R` |
| 点句只跳字幕没声音 | 确认左上角「音源」在 **本地**；看 `http://127.0.0.1:8848/health.json` 是否 `ok` |
| 某集本地没声音 | 该集音轨可能缺失，会自动切「朗读」；也可切「线上」 |
| 线上模式显示「前往平台观看」 | 平台禁止第三方内嵌，只能本机版或浏览器打开原片 |
| 侧边栏没看到图标 | Obsidian 里 `Ctrl+R` 重载一次（装/改插件后必须重载） |
