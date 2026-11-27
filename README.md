**[Quora Question Finder](https://apify.com/dz_omar/quora-question-finder?fpr=smcx63)** finds Quora questions worth answering in your niche. Start from one or a few questions, and it walks the related questions Quora lists under each one, returning every question with its answer and follower counts, topics, the top answers with their views, and an opportunity score. Paste question links, click **Start**, download JSON, CSV or Excel. No Quora account, no cookies.

Perfect for **Quora marketing**, **SEO and content research**, and **audience research** when you need a list of real questions people ask, ranked by how worth answering they are.

## What does Quora Question Finder do?

Every Quora question page lists dozens of related questions. This Actor follows them, closest first, so a single starting question turns into a map of your niche.

- **Opportunity score (0–100)** on every question: followers and top-answer views raise it, the number of answers already written lowers it.
- **Low-competition filter**: keep only questions with at most N answers, including unanswered ones.
- **Top answers** Quora shows on each question: author, credential, views, upvotes, shares, comments and a text preview.
- **Topics** Quora files each question under, and the full list of **related questions** with their links.
- **Many starting questions** per run, and language editions such as `fr.quora.com` or `es.quora.com`.

### What data can you extract from Quora questions?

| Category | Fields |
|---|---|
| Question | `title`, `url`, `questionId`, `topics`, `isUnanswered` |
| Demand and competition | `followerCount`, `answerCount`, `topAnswerViews`, `topAnswerUpvotes`, `opportunityScore` |
| Top answers | `topAnswers` (author, credential, views, upvotes, shares, comments, date, words, text preview), `hasAiAnswer` |
| Related questions | `relatedQuestions` (title, link, unanswered), `relatedCount` |
| Where it was found | `depth`, `foundFrom`, `inputUrl` |

### Why use Quora Question Finder on Apify?

Running it on Apify gives you **API access**, **scheduling**, **monitoring** and **integrations** (Make, Zapier, n8n, webhooks) without managing anything. Schedule it weekly from the same starting questions to see new questions in your niche as they appear.

## How to find Quora questions to answer

1. Open Quora Question Finder in Apify Console.
2. Paste one or more questions from your niche, for example `https://www.quora.com/How-do-I-start-a-small-business`. To find a starting question, search your keyword on Quora or Google and copy a question's link.
3. Set **Maximum questions** (start with `50`).
4. Optional: set **Only questions with at most this many answers** to `10` to focus on low-competition questions.
5. Click **Start**, then sort the results by `opportunityScore` and download them as JSON, CSV or Excel.

## How much does it cost to find Quora questions?

You pay per question delivered, plus a small start fee. Prices depend on your Apify plan:

| Event | FREE | BRONZE | SILVER | GOLD and up |
|---|---|---|---|---|
| Question | $0.0050 | $0.0045 | $0.0040 | $0.0035 |
| Actor start (once per run) | $0.0005 | $0.0005 | $0.0005 | $0.0005 |

- **100 questions** cost about **$0.50** on the FREE plan and **$0.35** on GOLD.
- Every question is a full row: counts, topics, top answers and about 50–70 related questions each.
- Links that are not questions, removed questions and notice rows are never charged.
- Questions left out by the answer-count filter are never charged.
- Set **Max cost per run** to cap spending: the Actor stops at the cap and delivers exactly what was charged.

## Input and output examples

### Input

```json
{
    "startUrls": [
        { "url": "https://www.quora.com/How-do-I-start-a-small-business" }
    ],
    "maxQuestions": 100,
    "followRelatedQuestions": true,
    "maxAnswerCount": 10,
    "includeTopAnswers": true
}
```

| Field | What it does |
|---|---|
| `startUrls` | Quora question links to start from. An answer link counts as its question. |
| `maxQuestions` | How many questions to return in total, starting questions included. |
| `followRelatedQuestions` | `true` (default): keep going with related questions. `false`: only the questions you pasted. |
| `maxAnswerCount` | Optional. Only return questions with at most this many answers. Empty = every question. |
| `includeTopAnswers` | `true` (default): add the top answers shown on each question. |

### Output

```json
{
    "questionId": 1794202,
    "url": "https://www.quora.com/How-do-I-start-a-good-small-business",
    "title": "How do I start a good small business?",
    "answerCount": 14,
    "followerCount": 40,
    "isUnanswered": false,
    "topics": ["Business", "Startups", "Small Local Business", "Entrepreneurship", "Small Businesses"],
    "topAnswerViews": 452,
    "topAnswerUpvotes": 0,
    "hasAiAnswer": false,
    "opportunityScore": 42,
    "topAnswers": [
        {
            "answerId": 1477743923445318,
            "url": "https://www.quora.com/How-do-I-start-a-good-small-business/answer/NicoleHunter",
            "authorName": "NicoleHunter",
            "authorCredential": "BUSINESS at Business Owners (2022-present)",
            "views": 452,
            "upvotes": 0,
            "commentsCount": 2,
            "createdAt": "2026-11-09T07:46:44.784Z",
            "wordCount": 43,
            "textPreview": "Start by choosing a product or service that people actually need. Research your local market, make a simple business plan…"
        }
    ],
    "relatedQuestions": [
        { "questionId": 76252653, "title": "How can I start a small business that thrives from the ground up?", "url": "https://www.quora.com/How-can-I-start-a-small-business-that-thrives-from-the-ground-up", "isUnanswered": true },
        { "questionId": 25617004, "title": "What is an easy small business to start?", "url": "https://www.quora.com/What-is-an-easy-small-business-to-start", "isUnanswered": false }
    ],
    "relatedCount": 54,
    "language": "en",
    "depth": 0,
    "foundFrom": null,
    "inputUrl": "https://www.quora.com/How-do-I-start-a-small-business"
}
```

The dataset has two ready-made views: **Questions** and **Top answers**. A row with a `notice` field instead of a question explains a link that could not be read, and is free.

## Other Actors you might need

<!-- RECOMMENDED:START (generated by apify-actor-forge/tools/recommend.py; edits inside are overwritten) -->

| Actor | What it adds |
|---|---|
| **[Facebook Ads Scraper Pro](https://apify.com/dz_omar/facebook-ads-scraper-pro?fpr=smcx63)** | Extract Facebook Ad Library data: creatives, targeting & metrics. |
| **[Facebook Comment Scraper](https://apify.com/dz_omar/facebook-comment-scraper?fpr=smcx63)** | Comments & threaded replies from Facebook reels, videos, photos, posts & groups |
| **[Google Ads Scraper](https://apify.com/dz_omar/google-ads-scraper?fpr=smcx63)** | Google Ads Transparency Center ads by advertiser or domain: creatives, regions & impressions |
| **[Instagram Comment Scraper](https://apify.com/dz_omar/instagram-comment-scraper?fpr=smcx63)** | Comments from public Instagram Reels: usernames, text, likes & timestamps, no login |
| **[Skool Scraper Pro](https://apify.com/dz_omar/skool-scraper-pro?fpr=smcx63)** | Skool communities by keyword: courses, lessons, posts, comments & video downloads |

<!-- RECOMMENDED:END -->

## Frequently asked questions

### How is the opportunity score calculated?

It weighs three things a Quora marketer looks at: **demand** (followers, 40%; 10,000 followers counts as full), **traffic** (views of the most-viewed answer on the question, 30%; 1,000,000 views counts as full) and **competition** (answers already written, 30%; 0 answers counts as full, 10 answers as half). Higher is better. Sort by it to see the best questions first.

### Can I search Quora by keyword?

Quora only lets signed-in visitors search, so this Actor starts from question links instead. Search your keyword on Quora or Google, paste a few of the questions you find, and the Actor finds the rest through related questions.

### How many questions can I get from one starting question?

Each question lists about 50–70 related questions, and each of those lists more, so one starting question usually leads to thousands. The run stops at **Maximum questions**.

### Why do some questions have no top answers?

Unanswered questions have none, and for some questions Quora shows only a machine-generated answer, which is not counted as a top answer (`hasAiAnswer` tells you it is there).

### Is it legal to scrape Quora?

The Actor reads only information that is public to any visitor. You are responsible for how you use it; follow Quora's terms and data-protection law such as GDPR and CCPA, especially for author names. This is not legal advice.

### Do I need a Quora account or cookies?

No. Question links are all it needs.

### Can I use it in Make, Zapier, n8n or my own code?

Yes — through Apify's integrations, webhooks and the API (JavaScript and Python clients).

## Support

- 🌐 **Website:** [flowextractapi.com](https://flowextractapi.com)
- 📧 **Email:** [support@flowextractapi.com](mailto:support@flowextractapi.com)
- 💬 **GitHub:** [FlowExtractAPI](https://github.com/FlowExtractAPI)
- 💼 **LinkedIn:** [flowextract-api](https://www.linkedin.com/in/flowextract-api/)
- 🐦 **X (Twitter):** [@FlowExtractAPI](https://x.com/FlowExtractAPI)
- 📱 **Facebook:** [flowextractapi](https://www.facebook.com/flowextractapi)
- 🎵 **TikTok:** [@flowextractapi](https://www.tiktok.com/@flowextractapi)

## Legal & compliance

- **Public data only** — processes publicly available data.
- **Rate limiting** — respects source-service limits and terms of use.
- **Data protection** — no storage of personal information or unauthorized data collection.
- **Commercial use** — suitable for business intelligence and research.
- No affiliation with or endorsement by Quora is implied.

---

*Quora Question Finder — by FlowExtract API. Turn any website into structured data.*
