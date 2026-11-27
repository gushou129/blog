# blog

[jam142.me](https://jam142.me) 的源码。Hexo 8.1.1 + NexT 7.8.0。

## 目录速览

| 路径 | 作用 |
|---|---|
| `source/_posts/` | 所有文章，一篇一个 md |
| `scaffolds/` | 新建文章的模板，每个分类一个 |
| `themes/next/` | 主题 |
| `_config.yml` | 站点配置：标题、URL、分类映射、主题 |
| `public/` | 构建产物，nginx 直接读它。**不入库** |
| `deploy.sh` | 服务器上的构建脚本（不在本仓库，见下文） |

## 写一篇

```bash
cd ~/DSH/Blog/blog

hexo new nap "标题"            # 按分类建（见下面的表）
open -e "source/_posts/标题.md" # 编辑

npx hexo s                     # 本地预览 → http://localhost:4000
blog-publish                   # 发布上线
```

没装 `blog-publish` 就用完整写法：

```bash
git add -A && git commit -m "post" && git push origin main
ssh root@47.97.0.174 '/root/blog/deploy.sh'
```

## 分类：`hexo new` 的第一个参数

忘了有哪些分类，直接看 `ls scaffolds/`。

| 命令 | 中文分类 | 线上地址 |
|---|---|---|
| `hexo new poem "标题"` | 我不是个诗人 | `/categories/poem/` |
| `hexo new passion "标题"` | 最真情实感 | `/categories/passion/` |
| `hexo new nap "标题"` | 闲言碎语讲两句 | `/categories/nap/` |
| `hexo new study "标题"` | 还是学一点吧 | `/categories/study/` |
| `hexo new test "标题"` | 小孩子写着玩的 | `/categories/test/` |

另外两个特殊布局：

| 命令 | 作用 |
|---|---|
| `hexo new page "关于"` | 独立页面，放 `source/关于/index.md`，不出现在文章列表 |
| `hexo new draft "草稿"` | 草稿，放 `source/_drafts/`，发布前一直是隐藏的 |

### 新增一个分类要动三处

1. `_config.yml` 的 `category_map` 加一行：

   ```yaml
   "中文分类名": english-slug
   ```

2. `scaffolds/english-slug.md` 新建模板：

   ```yaml
   ---
   title: {{ title }}
   categories: 中文分类名
   date: {{ date }}
   ---
   ```

3. 之后就能 `hexo new english-slug "标题"`

## 文章的格式

```markdown
---
title: 诊疗碎语
categories: 闲言碎语讲两句
date: 2026-06-01 18:09:19
tags: [医院, 医保]
---

开头这几句会显示在首页列表里。

<!--more-->

后面的正文。
```

规则：

- **第一行必须是 `---`**，前面不能有任何字符。曾经有一篇被编辑器把 `---` 格式化成 `[---](---)`，导致全站构建失败
- `<!--more-->` 之前的算摘要，之后的点"阅读全文"才展开。不写的话首页会把全文铺开
- `categories` 只有一个就直接写；要层级分类写列表：`categories: [还是学一点吧, 前端]`
- `tags` 是多值，和分类互不影响，可以省略
- 想让 URL 好看就加 `permalink: 2026/my-slug/`；**不要靠改文件名**，文件名就是 URL 的一部分

## 发布是怎么走的

```
Mac: blog-publish
  └─ git add -A / commit / push origin main
       └─ ssh root@47.97.0.174 '/root/blog/deploy.sh'
            ├─ git fetch github main
            ├─ 有新提交才 git merge --ff-only
            └─ hexo g  →  写入 /root/blog/public  →  nginx 立刻生效
```

`deploy.sh` 的两个设计：

- **不跑 `hexo clean`**：构建失败时旧的 `public/` 原样保留，网站不会白屏
- **不只看退出码**：`hexo g` 构建失败时退出码仍是 0，所以脚本会检查输出里有没有 `files generated`、有没有 `ERROR`

## 线上环境

| 项 | 值 |
|---|---|
| 域名 | jam142.me / www.jam142.me → 47.97.0.174（阿里云） |
| Web 服务器 | nginx 1.20.1，站点根目录 `/root/blog/public` |
| 证书 | `/etc/ssl/certs/ssl.pem` + `ssl.key`，Let's Encrypt |
| 续期 | acme.sh 自动续，证书 2027-02-25 到期，提前一个月自动换 |

## 出问题怎么查

```bash
# 1. 线上没更新：手动跑一次部署，看它说什么
ssh root@47.97.0.174 '/root/blog/deploy.sh'

# 2. 本地构建报 YAMLException
npx hexo g 2>&1 | grep ERROR        # 会指出是哪一篇
head -1 source/_posts/那篇.md        # 第一行必须是孤零零的 ---

# 3. 证书情况
ssh root@47.97.0.174 'openssl x509 -in /etc/ssl/certs/ssl.pem -noout -dates'
```

## 纪律

- **不要在服务器上写文章或改配置**。服务器只是构建机，所有改动都从 Mac 提交
- **不要在服务器上跑 `hexo b`**。提交只能从 Mac 推，否则两边历史分叉，`deploy.sh` 会拒绝合并
- 提交前 `git status --short` 看一眼，别把临时文件混进去
