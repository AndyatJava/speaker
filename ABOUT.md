# Speaker — Personal Research Client for Reddit

This page describes a **personal, non-commercial** tool used by one person to research topics for a knowledge / current-events show.

It is not a public product, not a bot farm, and not a commercial data service.

---

## What this app does

The operator reads public Reddit posts and comments to understand how English-speaking communities discuss a topic. Typical use:

- Open a subreddit (for example `r/technology`) and list recent or hot posts
- Search for a topic
- Read a post and its comments
- Look up a username only when checking who said something in a thread

The client runs locally on the operator’s computer. It talks to Reddit through [reddit-mcp-buddy](https://github.com/karanb192/reddit-mcp-buddy), a local MCP server. An AI assistant in the same local session may call that server. No data is resold. No third-party website is served from this app.

---

## What this app does **not** do

- Does not create, edit, or delete posts or comments
- Does not vote, award, message, or moderate
- Does not scrape at scale or archive Reddit
- Does not train a public model on Reddit data
- Does not run unattended bots or grow accounts
- Does not show Reddit content to other users as a product

Access is **read-only**. Rate limits and Reddit’s API rules are respected.

---

## Who uses it

A single human operator. There are no other users, no OAuth login for the public, and no hosted service.

App type on Reddit: **script** (personal use).

Redirect URI: `http://localhost:8080`  
This value is required by Reddit’s form. The app does not open a public website and does not send other people through that URL.

---

## Source

- Local MCP client: [reddit-mcp-buddy](https://github.com/karanb192/reddit-mcp-buddy)
- This about page is the public description of the personal client that holds the Reddit app credentials

---

# Speaker — 个人选题研究客户端（Reddit）

本页说明一个**个人、非商用**工具：用来给知识 / 热点口播做选题调研。

它不是面向公众的产品，不是群控或养号工具，也不是卖数据的服务。

## 做什么

操作者只读 Reddit 上的公开帖子和评论，了解英文社区怎么讨论一个话题。常见动作：

- 打开某个板块，看热帖或新帖
- 按关键词搜索
- 点进帖子读正文和评论
- 必要时查看发言用户的公开资料

程序只在操作者自己的电脑上运行，通过本地 MCP 服务器 [reddit-mcp-buddy](https://github.com/karanb192/reddit-mcp-buddy) 访问 Reddit。同一台电脑上的 AI 助手可以调用这个服务器。数据不转卖，也不对外提供网站。

## 不做什么

- 不发帖、不改帖、不删帖、不评论
- 不点赞、不私信、不管理板块
- 不批量抓取、不建 Reddit 镜像
- 不用 Reddit 数据训练对外模型
- 不跑无人值守机器人、不养号
- 不把 Reddit 内容做成给别人用的产品

权限为**只读**，遵守 Reddit 接口频率和开发者政策。

## 谁在用

仅操作者本人。没有其他用户，也没有对外登录。

Reddit 应用类型：**script**（个人脚本）。

Redirect URI 填 `http://localhost:8080`（表单必填；本应用不对外提供网页）。
