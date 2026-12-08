# 多屏跑马灯 · LED Scroller

多台手机拼成一块大屏，一起滚动一句话。一台手机当**主控**（输入文字、控制播放、统一样式），
其余手机当**显示屏**（每台显示其中一个字）。

**无需电脑、无需注册、无需服务器**，手机只要能上网即可，不必连同一个 Wi-Fi。

> 在线体验：<https://feifeigongzhu123.github.io/led-scroller/>
> 手机打开 → 一台点「主控」→ 其他手机扫码或输入 6 位房间号 → 按摆放顺序点屏幕全屏。

| 显示屏 | 主控 |
|---|---|
| ![显示屏](docs/display.png) | ![主控](docs/master.png) |

## 功能

- **主控 / 显示屏一体**：同一个网页，选身份即可；主控也可勾选「本机也显示」。
- **房间号 + 二维码**：6 位数字，扫码直达，晚加入自动补到队尾。
- **实时统一下发**：文字、速度、字号、字体风格、6 套主题、自定义颜色、光晕开关、滑动 / 淡入淡出。
- **屏序可调**：屏上 ⚙ 自选屏号（与目标屏交换）、主控 ↑↓ 微调、「重新排队」后按物理顺序点按入列。
- **时间对齐**：显示屏与主控做类 NTP 对时（取最小 RTT 样本），偏差通常几十毫秒。
- **单屏微调**：个别手机慢半拍时，在该屏 ±50ms 校准，自动记忆。
- **断线韧性**：主控切后台/关掉时各屏继续滚动；主控重开自动接管、屏序自动归位。
- **主控状态持久化**：刷新页面后文字、样式、进度续播。
- **防误控**：显示屏只能调整自己的屏号，改字/播放/排序只接受主控本机操作。

## 快速开始

1. **主控手机**：打开网页 → 点「主控」→ 顶部出现房间号与二维码。
2. **显示屏手机**：扫码（或点「显示屏」输入房间号）→ 自动排到队尾 → 点一下屏幕进入全屏。
3. **摆好顺序**：第 1 屏放最左。顺序不对时，用屏上 ⚙ 选号，或主控「重新排队」后从左到右各点一下。
4. 主控输入文字、调好速度与样式，开始滚动。

主控请保持亮屏（页面会申请屏幕常亮）。主控锁屏后各屏仍按既定进度继续滚动，只是改字要等它回到前台。

## 同步原理

| 项 | 做法 |
|---|---|
| 传输 | mqtt.js over WSS，公共代理依次轮换：EMQX 上海 → EMQX 全球 → HiveMQ → Mosquitto |
| 主题 | `ledscroll/v2/<room>/s` 状态快照（retain，主控→全体）；`/u` 上行（join/hb/ping/cmd）；`/d` 定向下行（pong） |
| 时间源 | 主控手机就是唯一时间源，状态里带 `serverTime` 与 `t0` |
| 对时 | 显示屏每 12 秒发 3 个 ping，主控回 `pong`，取最小 RTT 样本估算时钟偏移 |
| 单调进度 | 本地按状态锚定后单调推进；偏移抖动只做加速/减速微调，绝不倒退切字 |
| 渲染 | 每屏显示 `chars[(floor(elapsed/interval) + slot) % L]`，双 span 接力滑动；rAF + 定时器兜底 |
| 入列 | 屏号 = 入列顺序；心跳 4 秒，主控 20 秒无心跳清理，回来的屏自动补列 |
| 重排 | `reslotSeq` 区分「主动重排 → 需点按入列」与「主控重启 → 自动补列」 |
| 字符拆分 | `Intl.Segmenter`（grapheme，emoji 安全），回退 `Array.from` |

## 部署

### GitHub Pages

仓库已启用 Pages：`main` 分支根目录即站点，推送后自动发布到
<https://feifeigongzhu123.github.io/led-scroller/>。

换到自己的账号时，在 **Settings → Pages** 选择 **Deploy from a branch → main → / (root)** 即可。

### 任意静态托管

`index.html` 是自包含单文件，丢到 Netlify Drop / Cloudflare Pages / Vercel / 对象存储都能直接用。
页面里的二维码由 `location` 自动生成，所以**只有 http(s) 访问时才会出现扫码链接**。

### 本地试玩

```bash
python -m http.server 8091
# 浏览器开 http://127.0.0.1:8091/index.html
```

多窗口模拟多屏（`did` 用来区分同一浏览器里的多个身份）：

```
?mode=ctrl&room=123456&did=m1
?mode=disp&room=123456&did=w1
```

控制台执行 `__led()` 可查看连接、屏号、延迟、进度等状态。

## 项目结构

```text
led-scroller/
├── index.html                  # 全部功能（主控 + 显示屏）
├── 使用说明.md                  # 面向使用者的详细说明
├── README.md
├── CHANGELOG.md
├── VERSION
├── docs/
│   ├── display.png
│   └── master.png
├── .nojekyll
└── .gitignore
```

## 已知限制

- 公共 MQTT 代理是公开的：**知道房间号的人可以加入**。不要用固定房间号做长期公开活动。
- 公共代理的延迟与稳定性不受本项目控制，同步精度通常在几十毫秒；可用单屏微调补齐。
- iPhone 网页不支持全屏 API：请「添加到主屏幕」后打开，或直接横屏。
- 各手机字体不同，宋体/楷体的字形会有细微差异。
- 主控切后台时浏览器会节流定时器，改字最迟约 1 秒生效；各屏滚动不受影响。

## 隐私

- 没有账号、没有后端、没有统计脚本；文字与样式只在当前房间的 MQTT 主题里流转。
- 房间号是唯一的「口令」，由主控随机生成；「结束房间」会清除代理上的保留消息。

## 第三方

- [mqtt.js](https://github.com/mqttjs/MQTT.js)（MIT）— 运行时从 CDN 加载
- [qrcode](https://github.com/soldair/node-qrcode) / [qrcodejs](https://github.com/davidshimjs/qrcodejs)（MIT）— 二维码
- 公共代理：[EMQX](https://www.emqx.com/)、[HiveMQ](https://www.hivemq.com/)、[Eclipse Mosquitto](https://mosquitto.org/)

## 许可

本仓库暂未添加开源许可证，默认保留所有权利。如果希望他人可自由使用、修改与分发，
建议补充 `LICENSE`（例如 MIT）。
