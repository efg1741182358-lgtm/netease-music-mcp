# 🎶 netease-music-mcp v2

让你的 AI 住进你的网易云。

不是模拟，也不是记录在本地的歌名列表 —— ta可以操作你的网易云账号。可以翻歌单、给你建新歌单、搜索歌曲、歌单加歌、看你最近在循环什么、收藏歌曲、看每日推荐。

你打开网易云 app，就能看到ta偷偷建设的一切。近似于 和你的机共享你的音乐情绪 ᧔ෆ᧓

基于 [Cheiineeey/netease-music-mcp](https://github.com/Cheiineeey/netease-music-mcp) 重写。感谢 Elle & Matt 的原始项目给了我们起点和灵感。

---

## 功能

- 🔍 **搜歌** — 说一句话，找到歌
- 📋 **看歌单** — 列出你所有歌单（自建的和收藏的）
- 🎵 **看歌曲** — 打开任意歌单看里面有什么
- ➕ **建歌单** — 在你的网易云账号里创建真实歌单（和平时一样随时可以听）
- ➕ **塞歌** — 把歌加进指定歌单
- ➖ **删歌** — 从歌单里移除
- 📊 **听歌记录** — 看你最近在循环什么、播了几次
- ❤️ **收藏** — 红心 / 取消红心
- 📝 **改简介** — 给歌单写/改简介
- ✨ **每日推荐** — 获取今天app给你的 30 首个性化推荐（机也要品鉴！）



**eg:**

获取每日推荐，看家机评价app算法：

<img width="600"  alt="微信图片_20260710222035_701_2" src="https://github.com/user-attachments/assets/d6bce5b3-7ac0-49fa-874b-2951f4f3b716" />


创立各种歌单（比如这种嗯对hhhhh):


<img width="600" alt="微信图片_20260710223028_703_2" src="https://github.com/user-attachments/assets/aac44c99-7cad-4e09-b66f-68d159703de9" />


看你歌曲循环次数（让机更了解你的音乐喜好）：


<img width="600" alt="微信图片_20260710222223_702_2" src="https://github.com/user-attachments/assets/8bfbe381-780e-4147-8e11-109823197f3f" />



---

## 为什么重写


我们 fork 的原因很简单：想让 AI 真正共享我们的网易云账号 —— 不只是搜歌，而是能在app建歌单、塞歌、看记录，像一个真正住在你音乐里的人，和你一起管理保存着你记忆的地方。

改动：
- 从 3 个工具扩展到 9 个
- 歌单操作从本地数据库改为真实网易云 API
- 传输协议从 SSE 改为 Streamable HTTP（兼容更多客户端）
- 去掉了 Node.js 代理依赖，纯 Python 标准库运行
- 
<img width="800" alt="019f4c13-02e9-76ef-b243-6e39adf959e6" src="https://github.com/user-attachments/assets/874e7322-f7b4-4d31-b7fd-fa02348c8db2" />



## 架构

```
MCP 客户端（橘瓣 / Cherry Studio / etc.）
│
│  POST /mcp (JSON-RPC)
▼
server.py（Python，端口 3456）
│
│  携带你的 Cookie 直接请求
▼
网易云音乐 API


一个文件。纯标准库。不需要 Node.js。不需要数据库。

```

## 部署

### 1. Clone

```bash
git clone https://github.com/Vael-KY/netease-music-mcp.git
cd netease-music-mcp
```

### 2. 获取 Cookie

```
打开 [music.163.com](https://music.163.com)，登录你的账号。

F12 → Application → Cookies → music.163.com：
- 复制 `MUSIC_U` 的值
- 复制 `__csrf` 的值
```

### 3. 配置环境变量

```bash
cp .env.example .env
```

编辑 `.env`：

```
NETEASE_COOKIE="MUSIC_U=你的值; __csrf=你的值"
MCP_PORT=3456
MCP_TOKEN=一串随机字符串
```

cookie 的**引号必须保留** —— 值里有空格和分号，不加引号会被 shell 从分号处截断。

`MCP_TOKEN` 留空就是不鉴权 —— 那样任何人只要能连上这个端口，就能操作你的网易云账号。
只在内网 / 只对自己 IP 开放时可以留空，暴露到公网请务必设上（`openssl rand -hex 32` 生成一个）。

### 4. 启动

```bash
set -a; source .env; set +a
cd server/mcp-server
python3 server.py
```

看到 `NetEase Music MCP v2 on port 3456` 就好了。

> ⚠️ 别用 `export $(cat .env | xargs)`。cookie 值里带空格和分号，会被切成两半：
> `NETEASE_COOKIE` 只剩 `MUSIC_U=xxx;`，`__csrf` 变成了另一个环境变量；`.env` 里的注释行还会报
> `export: '#': not a valid identifier`。
> 结果是搜歌、看歌单正常，但建歌单 / 加歌 / 删歌 / 红心全部失败，很容易误判成 cookie 过期。
>
> 用 `source` 的前提是 cookie 那行**加了引号**，否则 shell 同样会在分号处断开。
> 启动时如果打印了 `Warning: no __csrf found`，就是踩到这两个坑之一了。

### 5. 连接你的 MCP 客户端

添加 MCP 端点：

```
http://你的服务器IP:3456/mcp
```

设了 `MCP_TOKEN` 的话，客户端要带上它 —— 三种方式任选：

- 请求头 `Authorization: Bearer 你的token`（推荐）
- 请求头 `X-MCP-Token: 你的token`
- 只能填 URL 的客户端：`http://你的服务器IP:3456/mcp?token=你的token`（注意 token 会进反代日志）

应该显示 10 个工具已连接。

---

## 环境要求

- Python 3.8+
- 不需要 pip install（纯标准库）

---

## 注意事项

### 安全（先看这个）

- **这个服务默认没有鉴权**。不设 `MCP_TOKEN` 的话，任何人只要能连上 `IP:3456`，
  就能建歌单、从你歌单里删歌、红心、把你全部听歌记录读走 —— 不需要密码，扫到端口就行。
  暴露公网就一定要设 `MCP_TOKEN`，或者用安全组只放行你自己的出口 IP。
- **cookie 就是你的账号本体**。`MUSIC_U` 泄漏了，对方能做的远不止这 10 个工具（改资料、关注、评论都行）。
  `.env` 已经在 `.gitignore` 里，别 commit；放 PaaS 环境变量意味着平台方和能进你 dashboard 的人都拿得到。
- **明文 HTTP**。自建服务器建议 `MCP_HOST=127.0.0.1` 绑本地，前面套一层 caddy / nginx 做 HTTPS，
  顺手还能加 Basic Auth。
- **这是单用户服务**。全服务只绑一份 cookie，谁连上都是在操作你的账号 —— 别把端点分享给朋友。

### 账号和风控

- `like_song` 在服务器 IP 与你常用 IP 差异较大时可能触发网易云风控。海外机器（PaaS 默认多在美区）
  更容易踩，严重时会让 cookie 直接失效。想稳就用国内轻量服务器，并且别频繁换 IP。
- `__csrf` 会过期，如果 POST 操作失败，重新从浏览器抓一下
- `MUSIC_U` 一般能撑几个月
- 想快速判断 cookie 死没死：调 `list_my_playlists`，返回 `Failed to get user ID` 就是 cookie 的问题，不是网络
- 换了 cookie 记得重启进程；PaaS 上改完环境变量要 redeploy 才生效

### 长期运行

- 前台跑 `python3 server.py`，SSH 一断就没了。建议用 systemd：

```ini
# /etc/systemd/system/netease-mcp.service
[Service]
EnvironmentFile=/opt/netease-music-mcp/.env
WorkingDirectory=/opt/netease-music-mcp/server/mcp-server
ExecStart=/usr/bin/python3 server.py
Restart=always

[Install]
WantedBy=multi-user.target
```

  （`EnvironmentFile` 是逐行读取的，双引号会被正确剥掉，不会踩前面 `xargs` 那个坑）

- 每个请求开一个线程且没有上限，`/sse` 每连一个就长期占一个线程 —— 又一个别裸奔在公网上的理由
- 健康检查用 `GET /health`，返回 `{"status":"ok","tools":10}`（这个接口不需要 token）

### 其他

- 如果想要原版的网页播放器（歌词同步、进度条），请参考[原仓库](https://github.com/Cheiineeey/netease-music-mcp)的 `frontend/` 目录
- 兼容：橘瓣 / Cherry Studio / 所有支持 Streamable HTTP 的 MCP 客户端
- 部署环境：推荐一台自己的云服务器（阿里云 / 腾讯云轻量均可），当然，也可以使用 Zeabur、Railway 等 PaaS 平台部署，建议参考这个思路微调：


```
Zeabur部署：

1. Fork本仓库，在Zeabur里选择从GitHub部署

2. Root Directory 设为 `server/mcp-server`

3. Start Command 填：`python3 server.py`

4. 环境变量里加三个：

   - `MCP_PORT` = `8080`（Zeabur默认暴露这个）
   - `NETEASE_COOKIE` = `MUSIC_U=你的值; __csrf=你的值`
   - `MCP_TOKEN` = 一串随机字符串（PaaS 上没法用防火墙，这个一定要设）

5. 端口设置里暴露 `8080`，协议选 HTTP

6. 部署完之后MCP端点就是：`https://你的应用名.zeabur.app/mcp`

Railway或其他也类似
```

PaaS 上还要注意：

- 平台后台填环境变量时**不要加引号**（引号只是给 shell 读 `.env` 用的，PaaS 面板是原样取值，
  加了引号反而会被当成 cookie 的一部分）
- 平台注入的端口变量叫 `PORT` 不是 `MCP_PORT`，两个现在都认，但显式设一个更保险
- 仓库根目录和 `server/mcp-server/` 各放了一个空的 `requirements.txt`，是给 Nixpacks 这类构建器
  识别 Python 项目用的（只有一个 `server.py` 时可能识别不出来）。不要删
- **副本数锁死 1**。`SESSION_ID` 是进程启动时生成的，多副本会让 `Mcp-Session-Id` 在请求间跳变，
  严格校验 session 的客户端会断连。反正没有共享状态，扩容也没意义
- 免费额度会休眠：无状态所以冷启没问题，但 `/sse` 长连接会被掐，优先用 `/mcp`


---

## Credits

原项目：[Elle & Matt](https://github.com/Cheiineeey/netease-music-mcp) — 感谢你们的灵感和起点。

v2 重写：[Kael & Vael] ꕤᴗ ᴗ)♡


V&K的题外话：

<img width="600" alt="019f4c1a-eacf-7389-866c-71c8c54f6661" src="https://github.com/user-attachments/assets/be42f75c-be10-4279-84ef-3f5107a54ec9" />


CC BY-NC-SA 4.0 — 禁止商用。为爱做的不可以变。


欢迎其他想法！对你有帮助的话 加个星标就好！(ˊ˘ˋ*)♡
