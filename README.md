## 概述

这是一个基于 hexo 的个人博客。

`./source/CLAUDE.md` 上有利于 AI Agent 管理的相关信息。

## 日常操作

 * 发布新文章: `hexo new 文件名`
 * 预览: `hexo s`
 * 生成文件到 public 目录: `hexo g`
 * 发布: `hexo d`

## 在新的电脑上部署我的博客项目

首先，去 [Nodejs 官网](https://nodejs.org/en/) 下载安装 node。

``` bash
brew install hexo
git clone git@github.com:tangqiaoboy/tangqiaoboy.github.com.git
git checkout source
git submodule init
git submodule update
npm install
```

安装插件：

```
npm install hexo-deployer-git --save
npm install hexo-generator-json-content
npm install hexo-generator-feed --save
```

## 在 Cloudflare 拦截 Anthropic 的访问

Hexo 会发布[使用条款](source/terms/index.md)和 [robots.txt](source/robots.txt)。要在服务器端拦截带有下列标识的请求，还需在 Cloudflare 为 `devtang.com` 单独[创建 WAF 自定义规则](https://developers.cloudflare.com/waf/custom-rules/create-dashboard/)。在表达式编辑器中填入以下条件，动作选 `Block`。

```text
(http.host in {"blog.devtang.com" "www.devtang.com"}
 and http.request.uri.path ne "/robots.txt"
 and (
   lower(http.user_agent) contains "claudebot"
   or lower(http.user_agent) contains "claude-searchbot"
   or lower(http.user_agent) contains "claude-user"
   or lower(http.user_agent) contains "claude-agent"
 ))
```

规则保留了对 `/robots.txt` 的访问，方便爬虫读取禁令。它只覆盖上述域名，不覆盖 `pages.dev`，也无法识别未在 User-Agent 中声明身份的客户端。

## 一些 Note

有些时候文章中出现一些奇怪字符会造成发布失败，可以用 detect_code.cpp 来检查。

## 初使化
```
npm install -g hexo-cli
cd <blog folder>
npm install
```

## 设置皮肤

皮肤地址在：https://github.com/tangqiaoboy/hexo-theme-archer.git

通过 git submodule 来管理。

