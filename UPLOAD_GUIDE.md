# 上传与更新指南 · jihan-shichun-market-signal

本仓库已在 GitHub 建好（**公开仓库**），本文说明如何把本地改动推上去。

---

## 一、日常更新（最常用）

仓库目录里自带一键推送脚本：

```bash
./push_to_github.command
```

脚本会：

1. 检查本地是否有新改动，没有就提示「没有新改动」并退出；
2. 提示你**粘贴 GitHub Token**（输入不回显，屏幕不显示字符，属正常现象）；
3. 提交并推送。

**Token 只在脚本运行时临时使用，不会写进任何文件，不落盘、不回显。**

---

## 二、首次创建 Token（如果还没有）

1. 打开 <https://github.com/settings/tokens>；
2. 点 **Generate new token → Generate classic token**；
3. 勾选 `repo`（读写仓库权限），其它不用勾；
4. **Expiration 选 No expiration**（免得过期后再折腾一次；classic token 可随时在页面上 Revoke）；
5. 生成后复制保存 —— **只显示一次**，之后在 GitHub 上也看不到明文。

> ⚠️ Token 等同于账号钥匙。任何截图、聊天记录里出现明文 token，立刻去 <https://github.com/settings/tokens> 点 **Revoke**，然后重新生成一个。已推送的代码不受影响。

---

## 三、网页上传（不想用命令行时）

1. 打开仓库主页 → **Add file → Upload files**；
2. 把 `index.html`、`tools/`、`hero-*.jpg` 等拖进去；
3. 底部填 commit 说明（例如 `update: 首页与恐贪页文案`）→ **Commit changes**。

> 注意：网页上传是逐文件覆盖，不适合整体目录结构变更；结构变了建议用脚本。

---

## 四、命令行手动推送（脚本之外的备选）

```bash
cd jihan-shichun-market-signal
git add -A
git commit -m "update: 你的说明"
git push origin main
```

若提示要求输入凭据：**Username** 填 GitHub 用户名，**Password** 填 Token（不是账号密码）。

---

## 五、公开仓库的纪律

- **真实密钥永不入库**：Token、API Key、服务器密码、服务器 IP 一律不进仓库；需要配置的东西走环境变量或部署时现填。
- 本仓库只放**前端展示层**，服务端判定逻辑与部署脚本留在服务器侧，不随仓库公开。
- 每次提交前扫一眼：`git status` 里若出现 `.env`、`*.log`、缓存目录，先加进 `.gitignore` 再提交。

---

## 六、常见报错

| 报错 | 原因与处理 |
|---|---|
| `Repository not found` | 仓库没建好，或用户名写错（用 URL 里的英文 slug，不是显示名）；token 需勾 `repo` |
| `Invalid username or token` | token 复制不全 / 选成细粒度（`github_pat_`）/ 没勾 `repo` → 用 classic（`ghp_`） |
| `Authentication failed` | token 已过期或被 revoke → 重新生成 |
| `remote origin already exists` | 已配置远端，用 `git remote set-url origin <地址>` 改 |
| `This repository has moved` | 仓库改名后的重定向提示，不是错误，推送照样成功 |

---

## 七、推完自查

```bash
grep -c 'ghp_' .git/config        # 应为 0（token 没有残留）
git config branch.main.remote    # 应为 origin
git ls-files | grep -E '\.env|\.log|__pycache__|\.bak'   # 应为空
```
