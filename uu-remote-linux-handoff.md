# UU 远程 Linux 部署与性能排查 Handoff

## 目标

让新的 Agent 在不重新摸索的情况下，接手这台机器上的“网易 UU 远程 Linux 社区版”部署、飞书文档维护和当前性能问题排查。

当前结论：软件已安装并可上线；公司网络通过 `/etc/hosts` 直连官方 API，不使用 VPN/代理。当前未关闭的风险是远程画面卡顿，原因高度集中在 Linux 编码链路，而不是账号或公网带宽。

## 当前状态

- 主机：Ubuntu 26.04，x86_64，当前内核 `7.0.0-44-generic`
- 客户端：`uu-remote-linux 0.2.72`，Deb 包已安装且 `dpkg --verify` 无异常
- 被控服务：`uuremote-native.service`，用户级 systemd，`enabled`、`active`、`NRestarts=0`
- 桌面：GNOME Wayland，使用 xdg-desktop-portal；首次远程桌面连接需要本机屏幕共享授权
- 输入：`/dev/uinput` 已通过 udev `uaccess` 规则授权，当前登录用户可读写
- 登录：已登录，设备已注册；`base_url` 为 `https://api.nrd.nie.163.com`
- 网络：`/etc/hosts` 中 `123.58.184.232 api.nrd.nie.163.com`；服务无代理环境变量
- 编码偏好：`h264` + `vaapi`，保存在 `~/.config/uuremote/host_settings.json`
- NVIDIA：重启到新内核后，内核模块和用户态驱动均为 `595.112.07`，NVML 一致；NVENC 已具备恢复条件
- 当前没有已知的 API key、账号密码或 token 泄露；不要把 `config.json`、token、csrf、手机号或完整设备 ID 写入文档/日志

快速状态检查：

```bash
systemctl --user show uuremote-native.service \
  -p UnitFileState -p ActiveState -p SubState -p NRestarts \
  -p ExecMainPID -p Environment -p DropInPaths

jq '{base_url, signed_in:(.token|type=="string" and length>0),
     device_registered:(.device_id|type=="string" and length>0)}' \
  ~/.config/uuremote/config.json

getent ahostsv4 api.nrd.nie.163.com | head -n 3
uuremote-server doctor
```

## 已有交付物

优先阅读这些 artifact，不要在本文件中重复扩写其完整内容：

- 飞书文档：<https://qcn3wi057vzm.feishu.cn/docx/J1ozdJi5qovfw6xR3gXcYCiRnVf>
  - 当前可用基线、三套联网方案输入与切换原则、部署架构、运行流程、安装配置、运维手册、风险和验收证据
- 项目源码与 Release：
  - <https://github.com/VallierDev/uu-remote-linux>
  - <https://github.com/VallierDev/uu-remote-linux/releases/tag/v0.2.72>
- 本地飞书创作草稿和画板源文件：
  - `/home/rsi/work/default/draft_bf44bfa4_folder/draft.xml`
  - `/home/rsi/work/default/draft_bf44bfa4_folder/diagrams/architecture-v2.svg`
  - `/home/rsi/work/default/draft_bf44bfa4_folder/diagrams/runbook-flow-v2.svg`
  - `/home/rsi/work/default/draft_bf44bfa4_folder/diagrams/network-options.svg`
- 飞书文档中使用的新画板 token：
  - 架构：`NCbvw6NX5hYHVib4cufcuybinLf`
  - 流程：`Gt3twbc8LhQDVXbWCm6cLHfWn3b`
  - 三方案对照：`XD8bw33Wshb5gVbz0uycgnzrnHh`

临时画板校验文档是副产物，不属于正式交付：

- `FvuPdnSPXoGu7BxaPX6cg0FGn4g`
- `VIKmdfMDwowK9fxEJd1c8ytln3O`

## 从零复现的最短路径

### 1. 安装固定版本

```bash
curl -fL --retry 3 \
  https://github.com/VallierDev/uu-remote-linux/releases/download/v0.2.72/uu-remote-linux_0.2.72_amd64.deb \
  -o /tmp/uu-remote-linux_0.2.72_amd64.deb

curl -fL --retry 3 \
  https://github.com/VallierDev/uu-remote-linux/releases/download/v0.2.72/uu-remote-linux_0.2.72_amd64.deb.sha256 \
  -o /tmp/uu-remote-linux_0.2.72_amd64.deb.sha256

cd /tmp
sha256sum -c uu-remote-linux_0.2.72_amd64.deb.sha256
sudo apt install ./uu-remote-linux_0.2.72_amd64.deb
uuremote-server doctor
```

已验证的上游 SHA-256：

```text
fda6257e983ea3fa44a0fcee6468ca295d57c163de13cc24c2eb274f290f4f9f
```

安装会引入 FFmpeg 及其依赖。不要改用无校验的第三方二进制。

### 2. 公司网络配置官方 API 地址

当前公司网络会错误解析/阻断默认域名，因此使用 hosts：

```bash
printf '%s\n' \
  '123.58.184.232 api.nrd.nie.163.com' | \
  sudo tee -a /etc/hosts

getent ahostsv4 api.nrd.nie.163.com | head -n 3
curl --noproxy '*' \
  --resolve api.nrd.nie.163.com:443:123.58.184.232 \
  https://api.nrd.nie.163.com/
```

预期：证书域名为 `*.nrd.nie.163.com`，官方 nginx 返回根路径 404。必须保留 HTTPS 证书校验，禁止改成 HTTP 或关闭校验。

家庭网络没有公司的外层屏蔽：删除该 hosts 条目，恢复家庭 DNS，不需要 VPN。迁移网络后必须重新检查解析、TLS、Room/信令和设备在线状态。

### 3. 扫码登录

```bash
UU_BASE_URL=https://api.nrd.nie.163.com uuremote-server login
```

登录令牌与 `base_url` 绑定。切换入口必须重新扫码，禁止把旧令牌改写到另一个入口复用。

### 4. 启动与自启

```bash
systemctl --user daemon-reload
systemctl --user enable --now uuremote-native.service
systemctl --user status uuremote-native.service
```

桌面菜单“UU 远程 Linux 主机”的 `Exec` 是 `uuremote-server show`；它不是第二个独立服务，而是唤起现有的 `uuremote-native.service` 管理窗口。

### 5. uinput（需要虚拟键鼠/手柄时）

规则：

```text
KERNEL=="uinput", SUBSYSTEM=="misc", OPTIONS+="static_node=uinput", TAG+="uaccess"
```

已经安装到：

```text
/etc/udev/rules.d/60-uu-remote-linux-uinput.rules
```

注意：该权限允许向当前登录座位注入输入，包括锁屏/登录界面，属于高权限能力。无需虚拟手柄或 Wayland 内核级键鼠时应评估撤销。

## 网络方案决策

完整对照见飞书文档第 3 章。这里只保留接手所需结论：

1. **当前方案：hosts 直连。** 公司网络使用，保留官方域名和 TLS 校验，无 VPN/代理依赖。
2. **历史兜底：VPN 代理。** 仅当公司连官方公网 IP 也阻断且允许 VPN 时使用；曾通过 `UU_USE_PROXY=1` 和 `127.0.0.1:7890` 验证登录/信令可用，但 VPN 成为单点。当前已移除代理 drop-in。
3. **历史兜底：`api-ipv4`。** 仅当默认入口和 hosts 目标同时不可达、备用官方域名可直连时使用；必须重新扫码，入口与令牌绑定。当前不作为默认方案。

不要因为 VPN 客户端仍在运行就判断 UU 走代理。判断依据是服务环境变量、drop-in 和进程连接：

```bash
systemctl --user show uuremote-native.service -p Environment -p DropInPaths
pid=$(systemctl --user show uuremote-native.service -p ExecMainPID --value)
ss -tnp | grep "pid=$pid"
```

## 当前性能问题

### 已知证据

在重启到新内核之前，旧会话表现为：

- `uuremote-server` 选择 CPU `libx265`
- 单个 FFmpeg 进程约 330%～400% CPU
- 目标 60 fps，主机实际发送约 22～33 fps
- 控制端接收约 28 fps、渲染约 34 fps，主观明显卡顿
- 同条件合成负载：x265 2560×1440 约 24 fps；x264 约 60 fps
- 网络是 direct 路径，Wi-Fi 信号正常；短时出现过高 RTT/丢包，但不是持续主因
- 当时 NVIDIA 内核模块 `595.58.03` 与用户态 `595.99.02` 不一致，NVENC 探测失败

### 已做的处理

- 将编码偏好改为 `h264` + `vaapi`
- 重启服务
- 将系统重启到 `7.0.0-44-generic`
- 重启后 NVIDIA 内核/用户态均变为 `595.112.07`
- 服务已恢复 active，Room/信令可上线

### 下一步必须验证

发起一次新的远端连接后，检查实际使用的编码器和帧率：

```bash
journalctl --user -u uuremote-native.service --since '10 minutes ago' \
  --no-pager -o cat | \
  grep -E 'Desktop encoder|Desktop latest-frame stats|Viewer delay/frame|Video receiver report|Video bitrate cap|ICE path'

pid=$(systemctl --user show uuremote-native.service -p ExecMainPID --value)
ps -eo pid,ppid,pcpu,pmem,stat,args | \
  grep -E "ffmpeg.*(vaapi|libx26|nvenc)|uuremote-server" | grep -v grep
```

判断标准：

- 优先看到 `encoder=h264_vaapi` 或 `encoder=hevc_nvenc/h264_nvenc`
- 2560×1440 下稳定接近 50～60 fps，控制端 received/render fps 同步接近目标
- FFmpeg CPU 占用显著低于旧的 330%～400%
- `route=direct`，RTT/丢包没有持续恶化

若 VAAPI 仍不稳定，按此顺序继续：

1. 在驱动已一致的前提下测试 NVENC：
   ```bash
   uuremote-server set-encoder nvenc
   uuremote-server set-codec h264
   systemctl --user restart uuremote-native.service
   ```
2. 若 NVENC 仍失败，回退 CPU H.264：
   ```bash
   uuremote-server set-encoder cpu
   uuremote-server set-codec h264
   systemctl --user restart uuremote-native.service
   ```
3. 若仍需降低负载，降低控制端请求分辨率/码率，或用 X11 会话作为对照。
4. 采集端本身可能受 GNOME Portal 限制；判断时比较 `Portal frames: new/repeated`、`Desktop latest-frame stats` 和控制端 `received_fps/render_fps`，不要把采集、编码、传输混为一谈。

## 关键陷阱

- 不要把 `config.json` 连同 token 上传、复制或贴到 issue。
- 不要把 `10.122.11.69` 当成长期固定入口；公司网络曾把它解析到不可达地址。
- 不要在 hosts 方案和 `api-ipv4` 方案之间直接复用令牌。
- 不要重新添加代理 drop-in；只有公司明确阻断公网 IP 且有可用 VPN 时才考虑。
- 桌面 App 是现有服务的窗口入口，不要额外启动第二个 host 造成设备身份竞争。
- 首次远程屏幕共享授权必须在本机确认；仅服务 active 不等于 Portal 已授权。
- `doctor` 的 NVENC 探测结果有缓存；驱动/内核变化后要重启服务，再做新连接验证。
- 当前日志中的 IPv6/STUN 警告不一定阻断上线；以 Room、信令握手、`CONNECTED / ready` 和实际媒体路径为准。

## 建议的下一会话范围

1. 重新发起远端连接并收集 30 秒稳定窗口。
2. 比较 VAAPI 与 NVENC，选出 2560×1440/60 fps 下 CPU 最低且画面稳定的方案。
3. 如仍有卡顿，分别验证 Portal 采集帧率和控制端解码帧率，判断是否应降分辨率或切换 X11。
4. 将最终选择、证据和已知限制同步到现有飞书文档，而不是新建重复文档。

## Suggested Skills

Next agent should call the `Skill` tool for these skills when available in the runtime:

- `diagnosing-bugs` — for the remaining performance diagnosis and controlled A/B tests.
- `lark-doc` — to update the existing Feishu document rather than create a duplicate.
- `lark-whiteboard` — only if diagrams need to be modified or re-rendered in Feishu.
- `handoff` — only if handing off again after the performance work.

For this repository's skill files, the source is under `/home/rsi/.agents/skills/`. If a runtime does not expose a named skill through the `Skill` tool, read its `SKILL.md` directly and follow it; do not invent commands.

## Suggested commit message

```text
docs: add UU Remote Linux deployment handoff
```
