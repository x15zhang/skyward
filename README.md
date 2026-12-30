# 扶摇观世 · Skyward

独立博客源文件（仅公开选稿，不属于 Steven Context）。两个首刊使用公共原始资料，示意图和例子均标明非客户实测。所有公开文章必须经过内容、事实与权限核验，AI 生成内容注明。

## 构建
无需安装依赖，Node.js 18+ 即可运行：
```sh
SITE_URL=https://x15zhang.github.io/skyward/ node scripts/build.cjs
```
输出为 docs/。GitHub Pages 的发布源为 main 分支的 /docs 目录。正式访问地址：https://x15zhang.github.io/skyward/ 。预览使用 PREVIEW=1 生成 noindex 和 robots 拒绝抓取。内容源在 content/*.md，元数据在 content/posts.json；图形、样式和 JS 在 docs/assets/。源文件相互独立，禁止复制私有知识库或私聊数据至此仓库。
 
## 编辑流程
1. 从公开资料起草或经用户确认选择公开文章。
2. 检查事实、引用链接、客户隐私、AI生成标识及图示版权。
3. 添加 Markdown 与 posts.json，构建并核验移动及桌面。
4. 发布通过审核的静态文件；渠道接入后再通过官方 API 同步至微博或博客园。
