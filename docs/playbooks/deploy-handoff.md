# 部署信息交接卡（Deploy Handoff）

> 用途：把 hook-fishpond 的推送/部署关键信息抽取成一份可直接带到**新对话**的交接文档。
> 来源：`scripts/push-main.sh`（部署脚本本体）+ 知识库 `docs/playbooks/gotchas.md` §4.7。

## 项目路径与技术栈

- **本地路径**：`C:\Users\dnlct\WorkBuddy\hook-fishpond`
- **技术栈**：Next.js 16 + React 19 + Tailwind 4 + Prisma（Postgres）+ next-intl 三语（zh/en/th）
- **线上**：`https://www.hookfishpond.com`
- **流程**：git push → GitHub `cdh428/hook-fishpond` → Vercel 自动部署（约 3–5 分钟）
- **分支**：`main`

## 推送命令（唯一正确用法）

```bash
bash /c/Users/dnlct/WorkBuddy/hook-fishpond/scripts/push-main.sh
```

- **脚本已自定位**：顶部 `cd "$(dirname "$0")/.."`，从**任何目录、任意路径**调用都有效，**无需手动 cd**。
- **可选参数**：
  - `--dry-run` —— 只验证凭据通不通，不真推
  - `--verbose` —— 打印各级失败原因
  - `--level 2` —— 只用第 ② 级凭据
- **三级凭据自动回退**（第一级成功即停）：
  1. ① SSH Deploy Key（仓库级钥匙，不含可复制口令）
  2. ② Windows 凭据管理器（DPAPI 加密，git 自取用）
  3. ③ 本地凭据文件 `.workbuddy/secrets/github.local.env`（明文兜底，已 gitignore）
- **输出自动脱敏**：20 位以上字母数字串替换成 `***`。
- **远程**：`github.com/cdh428/hook-fishpond`。

## 关键 gotcha（曾踩坑 6 次，见 gotchas.md §4.7）

Bash 工具**每条调用是独立 shell 会话，工作目录不延续**，默认 cwd 是会话工作区（`WorkBuddy/2026-10-11-17-50-46`）而不是项目根。

| 操作 | 正确写法 |
|---|---|
| 推送 | 直接 `bash /abs/path/push-main.sh`（脚本自定位，无需 cd） |
| git 命令 | `git -C /c/Users/dnlct/WorkBuddy/hook-fishpond <子命令>` 指定仓库，绕开 cd |
| 其他相对路径脚本/构建 | `cd /c/Users/dnlct/WorkBuddy/hook-fishpond && <命令>`（cd 和命令放**同一条** `&&` 连接） |

**铁律**：同样问题失败 3 次 → 停下来查知识库 `docs/playbooks/gotchas.md` §4.7，别反复试同一错法。

## 部署验证

- 推送后等 3–5 分钟 Vercel 部署完成，再 `curl` 线上端点验证。
- **注意**：`curl` POST 到线上 API 可能返回 404 + HTML（Vercel 对 curl 的处理），**浏览器实测才准**。

## 相关知识库文件

- `docs/playbooks/gotchas.md` §4.7 —— Bash 独立会话 + git 推送完整教训
- `docs/playbooks/otp-social-login-research.md` —— OTP/社媒登录调研报告（P1–P3 方案）
