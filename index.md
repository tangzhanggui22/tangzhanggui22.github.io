---
layout: home
title: 首页
---

# 老唐的白嫖博客

只写实测过的免费东西：免费 AI 工具、免费服务器、免费域名。不花一分钱，每一篇都写明要不要注册、能不能商用、有什么坑。

## 我的频道

- [DJ Nana Dance](https://www.youtube.com/@DJNanaDance) — AI 跳舞短视频，每天 2 条短视频 + 1 条长视频
- [SuWan Style](https://www.youtube.com/@SuWanStyle) — 换装变装，生活向

## 我的导航站

- **白嫖站**（导航站，69 个免费资源，11 个品类）——单独部署在 Cloudflare Pages 上，域名申请中，好了这里会放链接。

## 最新文章

<ul>
  {% for post in site.posts %}
    <li>
      <span>{{ post.date | date: "%Y-%m-%d" }}</span> —
      <a href="{{ post.url | relative_url }}">{{ post.title }}</a>
    </li>
  {% endfor %}
</ul>
