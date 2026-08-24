---
title: RSSHub 与信息订阅
updated: 2026-08-20
---

# RSSHub 与信息订阅

RSSHub 可以把网页、平台动态和站点内容转换成 RSS 源，再交给 FreshRSS 等阅读器订阅。家庭服务器场景中，它适合和 FreshRSS、反向代理、浏览器渲染环境一起部署。

## 典型链路

```text
网站 / 平台 --> RSSHub 路由 --> FreshRSS / RSS 阅读器 --> 统一阅读入口
```

## 信息源线索

| 信息源 | 地址 | 说明 |
| --- | --- | --- |
| FinancialJuice | <https://www.financialjuice.com> | 全球实时金融信息平台，可作为后续 RSSHub 路由或抓取线索 |

## RSSHub 抓取注意事项

- 部分站点依赖浏览器渲染，需要 RSSHub 运行环境具备 Chrome / Chromium。
- 部分站点有图片防盗链，需要在抓取、代理或阅读器侧处理 `Referer` 等请求头。
- 站点路由经常变化，建议把“稳定订阅源”和“临时抓取线索”分开记录。

参考：

- [解决少数派图片防盗链](https://syu.im/Docker/%E8%A7%A3%E5%86%B3%E5%B0%91%E6%95%B0%E6%B4%BE%E5%9B%BE%E7%89%87%E9%98%B2%E7%9B%97%E9%93%BE/)

## RSSHub 找不到 Chrome

访问依赖浏览器渲染的路由时，可能出现类似错误：

```text
Error: Could not find Chrome (ver. 136.0.7103.49). This can occur if either
 1. you did not perform an installation before running the script (e.g. `npx puppeteer browsers install chrome`) or
 2. your cache path is incorrectly configured.
```

### 先确认 Puppeteer 包

```powershell
npm list puppeteer
npm list puppeteer-core
```

有些项目使用的不是标准 `puppeteer`，而是 `rebrowser-puppeteer` 等替代包。安装命令需要按实际依赖调整。

### 安装浏览器

```powershell
# 标准 puppeteer
npx puppeteer install

# @puppeteer/browsers
npx @puppeteer/browsers install chrome

# rebrowser-puppeteer
npx rebrowser-puppeteer browsers install chrome
```

### 使用系统 Chrome

如果系统已经安装 Chrome，可以直接指定可执行文件路径，避免重复下载浏览器。

```powershell
Get-ChildItem -Path "C:\Program Files\Google\Chrome\Application" -Name "chrome.exe" -Recurse
$env:PUPPETEER_EXECUTABLE_PATH = "C:\Program Files\Google\Chrome\Application\chrome.exe"
```

设置后需要重启 RSSHub 服务。

### 排查要点

- 安装 Chrome 需要稳定网络，可能需要代理。
- 检查 `node_modules\.cache\puppeteer` 或实际缓存目录权限。
- Chrome 版本要和错误信息里要求的版本匹配。
- 容器部署时，应优先把 `PUPPETEER_EXECUTABLE_PATH` 写入 compose 环境变量，并确保容器内路径存在。

## 后续可补充

- RSSHub / FreshRSS 的 compose 配置。
- 常用 RSSHub 路由清单。
- 图片代理、防盗链处理和全文抓取策略。
