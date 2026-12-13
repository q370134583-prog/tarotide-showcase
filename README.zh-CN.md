# Tarotide

**一款娱乐向的自我反思应用 —— 抽一张牌，得到一段有结构的文字。**

[English](README.md) · **中文**

线上地址 **[mytarotide.com](https://mytarotide.com)** · English & 中文
· X: **[@Mytarotide](https://x.com/Mytarotide)**

---

## 这是什么

Tarotide 是一款娱乐向网页应用：你写下一个问题，它把这问题变成一段有结构的自省文字，其中的牌只作写作提示之用。

你写下自己的问题，亲手从背面朝上的牌里抽牌，应用据此生成一段分四层的文字：一句话结论、牌阵概览、逐张深读，以及三条具体可做的建议。你可以在同一组牌上继续追问，而不必反复重抽到出现自己想听的答案。

两个设计决定定义了这款产品：

**抽牌与解读分离。** 洗牌是确定的代码，模型从不接触抽牌环节。这就消除了「语言模型悄悄挑出顺你心意的那几张牌」这一失败模式。

**诚实优于安慰。** 提示词的写法是「牌说不行就说不行」。文字不用安抚的话凑长度，也从不承诺任何结果。

全部内容自动生成。没有真人解读师，没有通灵者，也不需要预约——它是软件，而且每一段文字里都这样写明。

## 截图

| English | 中文 |
|---|---|
| ![首页 — 英文](shots/home-en.png?v=3) | ![首页 — 中文](shots/home-zh.png?v=3) |

两个语言版本出自同一份构建——文案集中在一个双语字典里，切换语言不需要改动任何组件代码。

牌面：78 张共用一种版画风格——黑底金线，让整副牌看起来是一套，而不是一堆图。（牌面按这一风格由 AI 生成，再逐张挑选；抽牌与解读是两个独立系统，见下文。）

<img src="shots/card-fool.jpg" width="180" alt="愚人"> <img src="shots/card-magician.jpg" width="180" alt="魔术师"> <img src="shots/card-star.jpg" width="180" alt="星星">

牌面是满版版画：画面内的四角卷草纹本身就充当了边框。这里另加了一道细金线，是为了让卡片边缘在深色背景上仍然看得见。牌背是品牌标记，黑底金线：

<img src="shots/cardback.png" width="168" alt="牌背——弦月与潮"> <img src="shots/logo.png" width="112" alt="Tarotide 应用图标">

## 一段文字如何生成

```
question ──► draw (client, CSPRNG) ──► 78-card RWS knowledge base
                                              │
                                    prompt assembled server-side
                                              │
                              LLM (SSE stream) ──► structured JSON
                                              │
                          credit ledger commit ──► saved to account
```

Rider-Waite-Smith 体系的 78 张牌以结构化数据存储——正逆位牌义、元素、花色、画面要点。相关的那一部分会被拼进提示词，因此模型是从给定的知识库解读，而不是凭它碰巧记得的东西。

生成失败时额度会退回。失败的生成从不计费。

## 合规姿态

这是一款娱乐与自我反思产品，产品的行为也按这个定位实现：

- **不做预测。** 条款中明确写明本应用不预测未来、不承诺结果。宣传文案不使用任何准确性主张。
- **不构成专业建议。** 不是医疗、心理、法律或财务建议——条款中、每个页面的页脚、以及每一段生成的文字里都写明。
- **该拒绝的会拒绝。** 健康与诊断类问题会被拒绝并附上说明。出现自伤相关表述时，页面会给出危机热线，解读就此中止。
- **仅限 18 岁以上用户。**
- **AI 披露。** 每段文字都带一行说明，注明由 AI 生成。
- **数据。** 问题与文字属于用户本人，绝不出售、绝不用于广告投放、绝不用于训练模型。用户可导出或删除全部内容；删除在 30 天内完成。
- **即时交付。** 支付完成的瞬间额度即到账。没有人工发货环节。

完整文档：[条款](https://mytarotide.com/#/terms) ·
[隐私](https://mytarotide.com/#/privacy) · [退款](https://mytarotide.com/#/refund) ·
[联系方式](https://mytarotide.com/#/contact)

## 技术栈

React 19 · TypeScript · Vite · Tailwind CSS · Cloudflare Pages + Workers ·
Cloudflare D1 (SQLite) · Resend · DeepSeek（流式输出）

细节见 [ARCHITECTURE.md](ARCHITECTURE.md)。

## 源码

应用源码保存在私有仓库。本仓库是对产品的公开说明：它做什么、怎么搭起来的，以及在涉及用户与支付合作方的事情上如何处理。

## 联系

**support@mytarotide.com** —— 产品、支付、退款或数据相关问题。

---

<sub>Tarotide 由个人开发者运营。支付由 Dodo Payments 作为记录商户（merchant of record）处理。抽牌与生成的文字仅供娱乐与自我反思，不做预测、不提供建议、没有真人解读师。</sub>
