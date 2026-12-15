# 云信 IM 账号封禁工具（H5）

纯静态单页工具，用于通过浏览器**批量封禁 / 解禁**网易云信 IM 账号：

- **封禁账号**：`POST https://api.netease.im/nimserver/user/block.action`
- **解禁账号**：`POST https://api.netease.im/nimserver/user/unblock.action`

## 功能

- 账号列表支持换行、逗号、空格、分号分隔，自动去重
- 逐个账号调用 API，实时显示进度条与每个账号的成功/失败结果
- 可配置请求间隔（默认 200ms），避免触发云信频控
- 封禁时可勾选 `needkick=true` 同时踢出账号
- 危险操作二次确认；操作记录仅保存在本机（最近 30 批）
- 一键复制批量执行的 curl 脚本作为备用方案

## 为什么不用新版 PATCH 接口

云信新版封禁接口为 `PATCH /im/v2/accounts/{account_id}/actions/disable`，实测云信服务端 CORS 预检明确拒绝 PATCH（返回 `403 Invalid CORS request`），浏览器无法跨域调用。因此采用旧版 POST 接口，功能等价（均支持封禁+踢出），可在浏览器中直连。

## 本地使用

直接用浏览器打开 `index.html` 即可。也可在本目录启动静态服务：

```bash
python3 -m http.server 8080
# 浏览器访问 http://localhost:8080
```

## 部署到 GitHub Pages

1. 在 GitHub 创建一个新仓库（例如 `yunxin-im-tool`），Public 或 Private 均可。
2. 推送本目录内容：

```bash
cd yunxin-im-tool
git remote add origin https://github.com/<你的用户名>/yunxin-im-tool.git
git branch -M main
git push -u origin main
```

3. 在仓库页面进入 **Settings → Pages**，Build and deployment 选择 **Deploy from a branch**，分支选 `main`，目录选 `/ (root)`，保存。
4. 等待部署完成，访问 `https://<你的用户名>.github.io/yunxin-im-tool/`。

> 若仓库设置了访问限制或组织策略禁用 Pages，可改用 Vercel / Netlify 导入仓库，零配置发布。

## 安全说明

- AppKey / AppSecret 由使用者在页面中手动填写，**不写死在代码中**；勾选"记住配置"后仅保存在本机浏览器 localStorage。
- 凭据只用于在本机浏览器生成 `CheckSum = SHA1(AppSecret + Nonce + CurTime)` 并直连云信接口，不经过任何第三方服务器。
- 请勿在公用电脑勾选"记住配置"。批量封禁影响面较大，执行前请仔细核对账号列表。

## API 参考

- 封禁/解禁账号（旧版）：https://doc.yunxin.163.com/messaging/outdated_articles/Dc2NTM1NzI
- 封禁账号（新版文档）：https://doc.yunxin.163.com/messaging/server-apis/TUzOTA4NTY
- 调用方式与鉴权：https://doc.yunxin.163.com/messaging2/server-apis/zcwODA3MTU
