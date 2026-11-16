# omp-antigravity-guard 🛡️

[English](README.md) | [中文说明](README_CN.md)

针对 [oh-my-pi (omp)](https://github.com/can1357/oh-my-pi) 的免配置外挂扩展，消除 Google Antigravity（Google AI Pro / Gemini Cloud Code）返回的虚假 **HTTP 429 `RESOURCE_EXHAUSTED`**。

---

## ⚡ 极速安装

### macOS / Linux
```bash
git clone https://github.com/ygq-future/omp-antigravity-guard.git ~/.omp/agent/extensions/omp-antigravity-guard
```

### Windows (PowerShell)
```powershell
git clone https://github.com/ygq-future/omp-antigravity-guard.git "$env:USERPROFILE\.omp\agent\extensions\omp-antigravity-guard"
```

重启 `omp` 即可，无需代理、无需额外配置。

---

## 🔍 429 到底由什么触发

上游**只检查 `systemInstruction` 的文本**：同一段文本放进 user 消息就能通过。当系统提示命中其标记的短语时，它会返回一个"配额形状"的 `429`，而中间的反向代理会把它当成真实限流，进而冷却凭证 —— 于是看起来像账号没额度。

omp 每个会话都会生成下面这句：

```
Read <scheme>://<tool> for full docs + JSON schema before first use.
```

真正被匹配的是两个片段同时、按顺序出现：`+ JSON schema` 和 `before first use`。改写措辞即可通过；直接删掉会让模型不知道 `<tool>` URI scheme 的存在。

---

## 🛠️ 插件做了什么

在 `before_agent_start` 里把这一行替换成等价句子：

```
Before first use, read <scheme>://<tool> for full docs and the JSON schema.
```

实测：原句返回 `429`，改写后返回 `200`，omp 正常完成一轮对话。系统提示的其余内容一字未动，也不再删除任何请求字段。

---

## ✨ 特性

- **语义不丢**：模型依然知道 `<tool>` scheme 存在、可以读文档与 schema。
- **升级不丢**：放在 `~/.omp/agent/extensions/`，`bun update -g` 不会覆盖。
- **不碰网络层**：纯进程内字符串替换，无代理、无 sidecar。
- **范围最小**：一条正则，只作用于系统提示。

---

## ⚠️ 适用范围

- 只修 `omp`。其它客户端会发各自的命中句（例如 Claude Code 发 `You are Claude Code, ...`），必须在它们流量经过的代理层改写。
- 匹配规则会变。上游改词时，更新 `index.ts` 里的 `DEVICES_HINT` 即可。

---

## 🗑️ 卸载

```bash
# macOS / Linux
rm -rf ~/.omp/agent/extensions/omp-antigravity-guard

# Windows (PowerShell)
Remove-Item -Recurse -Force "$env:USERPROFILE\.omp\agent\extensions\omp-antigravity-guard"
```

---

## License

[MIT](LICENSE) © 2026 ygq-future
