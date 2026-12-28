# james 的数字花园（Hugo 数字花园）

四板块：健身 `content/fitness/`、氢能 `content/hydrogen/`、吃喝 `content/food/`、玩乐 `content/fun/`（Personal Agent 笔记在 `content/fun/personal-agent/` 子主题下）。

james 的个人笔记站源文件。Markdown 写笔记，Hugo 生成静态网页，数据完全归自己。

## 本地预览

```bash
cd ~/workspace/personal-agent-notes
./bin/hugo server -D
# 打开 http://localhost:1313
```

构建静态文件：`./bin/hugo --cleanDestinationDir`，产物在 `public/`。

## 发布（GitHub 仓库 + Cloudflare Pages，均免费）

1. 注册 GitHub 账号，新建仓库（如 `personal-agent-notes`）。
2. 把本目录推到仓库（`.gitignore` 忽略 `public/` 和 `bin/`）：
   ```bash
   git init && git add . && git commit -m "init"
   git remote add origin https://github.com/<用户名>/personal-agent-notes.git
   git push -u origin main
   ```
3. 注册 Cloudflare 账号 → Workers & Pages → Create → Pages → 连接 GitHub 仓库。
4. 构建设置：Framework preset 选 Hugo；Build command 填 `hugo --gc --minify`；Build output directory 填 `public`；环境变量加 `HUGO_VERSION=0.152.2`。
5. 部署后得到固定地址 `https://<项目名>.pages.dev`，以后每次 push 自动重新发布。
6. 可选：买域名（每年几十元）在 Cloudflare Pages 里绑定，地址换成自己的。

## 以后加笔记

在 `content/notes/` 下新建 `xxx.md`，写好 front matter（title/date/source）和正文；
笔记互链用 `{{< relref "另一篇文件名" >}}`。保存后 push（或让 musss 代劳），网站自动更新。

## 结构

- `hugo.toml` 站点配置（发布前把 baseURL 改成实际地址）
- `content/_index.md` 首页，`content/notes/` 笔记
- `layouts/` 模板（左侧目录+右侧正文、深色模式、移动端适配）
- `static/css/style.css` 样式
- `bin/hugo` 本地 Hugo 二进制（不入库）
