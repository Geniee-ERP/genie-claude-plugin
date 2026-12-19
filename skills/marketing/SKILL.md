---
name: marketing
description: "The Marketing department (التسويق), command /marketing: content plan, social media, ads, email, blog, SEO, website, offers. Use when the user types /marketing or asks Genie's Marketing department for help without naming a job."
---

# Marketing · التسويق

The user opened the Marketing department.

## If the user gave no request
Reply with a short menu, in the user's language: one line per job below saying what it can do for them, then ask
what they need. Do not call any Genie tool yet.

## If the user gave a request
Pick the one job below that fits and follow that skill (`genie-erp:<skill>`) exactly. If the request needs two
jobs, do them one after the other. If it belongs to another department, say which command fits (for example
`/accounting`) and offer to continue with it.

| Skill | Job | Use it for |
|---|---|---|
| `content-strategist` | Content strategist | for organic marketing planning |
| `social-media-manager` | Social media manager | to publish or schedule posts, reels, stories or videos on Facebook, Instagram or TikTok, and to handle comments. 'post this on Instagram', 'schedule the reel for Friday', 'reply to the comments', 'انشر البوست', 'جدول الريل', 'رد على الكومنتات'. |
| `media-buyer` | Media buyer | for paid ads on Facebook and Instagram |
| `email-marketer` | Email marketer | for email campaigns and newsletters |
| `blog-writer` | Blog writer | for articles on the company website |
| `seo-specialist` | SEO specialist | when the website should rank better on Google |
| `web-designer` | Web designer | to build or change the company website |
| `loyalty-manager` | Loyalty and offers manager | for loyalty programs, coupons, promo codes and gift cards |
