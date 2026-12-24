---
title: "Gitkut: your GitHub profile, but it's 2004"
published: true
description: "An open source social network that turns your GitHub into an Orkut-style page, and what it took to let people say no without telling anyone."
tags: showdev, opensource, webdev, cloudflare
cover_image: https://raw.githubusercontent.com/teles/posts/main/gitkut-devto/cover.png
---

Before Facebook took over, Brazil lived on [Orkut](https://en.wikipedia.org/wiki/Orkut), a social network by Google. My strongest memory of it is a feature we used the wrong way.

Orkut had testimonials. A friend wrote something nice about you, and it only showed on your profile after you accepted it. So we used them to send secret messages: you wrote "don't accept this one", and then the gossip.

I missed that, so I built **[Gitkut](https://gitkut.com)**. You sign in with GitHub and get a page like the ones we had in 2004, with your mood, scraps, testimonials and friends. It is free, and the code is open source (MIT).

Here it is in 37 seconds:

{% embed https://youtu.be/hozsd9MBxZI %}

The motto is **"made for fun, not for addiction"**: if a feature only works by keeping you on the screen, it doesn't go in.

## A tour

**Your page.** The photo, the repositories and the numbers come from GitHub. The mood, the bio and the choice of repositories are yours.

![A Gitkut profile with mood, compliments, featured repositories, testimonials and friends](https://raw.githubusercontent.com/teles/posts/main/gitkut-devto/profile.png)

*In the screenshots, the friends are the Octocat and GitHub's bots, and the messages are made up.*

See the smileys, the ice cubes and the heart on the left? Friends can say how trusty and cool you are, and whether you have **sexy code**. Orkut had the same three. Here, the last one is strictly about the code.

**Scraps.** Public messages people leave on your page, from newest to oldest. That is the whole algorithm.

![A scrapbook with messages from Hubot, Dependabot and the Octocat](https://raw.githubusercontent.com/teles/posts/main/gitkut-devto/scraps.png)

**Testimonials.** Until you accept one, only you and the person who wrote it can read it. You know what to do.

![A testimonial waiting for an answer: "DON'T ACCEPT THIS! Did you hear who pushed straight to main?"](https://raw.githubusercontent.com/teles/posts/main/gitkut-devto/testimonials.png)

If a blank box scares you, five questions help you remember. They ask, and you write. There is no AI in it.

![The first of the five questions: where do you know Hubot from?](https://raw.githubusercontent.com/teles/posts/main/gitkut-devto/write-testimonial.png)

**A card for your GitHub README.** Pick up to three scraps, and they become an SVG that updates by itself:

![README card with three scraps](https://raw.githubusercontent.com/teles/posts/main/gitkut-devto/readme-card.png)

```md
[![My scraps on Gitkut](https://api.gitkut.com/api/profiles/YOUR_USERNAME/badge-scraps.svg?lang=en)](https://gitkut.com/YOUR_USERNAME/scrapbook)
```

The rest of this post is about a small feature that was harder than it looked.

## A quiet no

On Gitkut, a friendship needs a yes from both sides, and saying no is silent. If you ignore a request, the other person still sees it as sent. The same goes for a testimonial you decline: to its author, it is still waiting.

![The friends page: a request with Accept and Ignore, and a note saying that ignoring is silent](https://raw.githubusercontent.com/teles/posts/main/gitkut-devto/friends.png)

My first version was one more value in a column. Ignoring a request changed its `status` from `pending` to `ignored`, and the API kept telling the sender that it was `sent`.

It looked right, and it had a hole. The sender can cancel a request, because it is theirs. Cancelling deleted the row, and the "no" was in that row. So they could cancel, ask again, and show up as a brand new request to someone who had already ignored them. Testimonials had the same problem: delete the declined one, write another.

The obvious fix is to refuse the second request. But then the error message gives the secret away, and the "no" is not silent anymore.

What worked was to stop keeping the "no" inside the thing it was said to. It got its own table:

```sql
CREATE TABLE refusals (
  kind TEXT NOT NULL CHECK (kind IN ('friend_request', 'testimonial')),
  user_id TEXT NOT NULL,         -- who said no
  refused_user_id TEXT NOT NULL, -- to whom; they are never told
  created_at TEXT NOT NULL,
  PRIMARY KEY (kind, user_id, refused_user_id)
  -- foreign keys left out here
);
```

Now a new request is accepted as usual, and it is simply born ignored:

```sql
INSERT INTO friendships (user_low, user_high, requester_user_id, status, created_at)
VALUES (
  ?1, ?2, ?3,
  CASE WHEN EXISTS (
    SELECT 1 FROM refusals
    WHERE kind = 'friend_request' AND user_id = ?5 AND refused_user_id = ?3
  ) THEN 'ignored' ELSE 'pending' END,
  ?4
)
ON CONFLICT (user_low, user_high) DO NOTHING
```

To the sender, the answer is the same in both cases: sent.

Then come the rules about people, which no database can decide for you:

- **You can change your mind.** If you ask someone you had ignored to be your friend, the refusal is erased.
- **A declined testimonial is not forever.** That "no" lasts 30 days. After that, a new text from the same friend waits for your answer again.

If you store a decision inside the thing it is about, whoever can delete the thing can delete the decision. I will look for that in other projects.

## Other decisions

- **Signing in asks for no permission.** The OAuth request has no scope, so Gitkut only sees what is already public. The token is used once, to learn who you are, and then revoked.
- **The account id is the identity, not the username.** On GitHub, a username can go to someone else after a rename. The numeric id can't.
- **A README is data, not HTML.** If you have a public repository named `.gitkut`, its README shows on your page. The API turns it into a tree of allowed elements, so the site never renders markup someone else wrote.

**Stack:**

- **Front end:** Nuxt, rendered on Cloudflare Pages.
- **API:** Hono on a Cloudflare Worker, with D1 as the database.
- **Images:** the cards are written as SVG, and resvg (WebAssembly) turns the link previews into PNG.

{% embed https://github.com/teles/gitkut %}

There is no infinite feed, no ranking, no ads, no view counter and no third-party scripts. If you are done in five minutes, great. I don't know yet how to pay the bills if it grows: today it runs on Cloudflare's free plan. I wrote more about the reasons [on the blog](https://gitkut.com/blog/why-gitkut?lang=en).

Create your page at [gitkut.com](https://gitkut.com), and add me: I'm at [gitkut.com/teles](https://gitkut.com/teles).

**What do you miss from the social networks you grew up with, and what should have stayed in 2004?**

*Gitkut is an independent project, not affiliated with Orkut, Google or GitHub. There is a Portuguese version of this post on [TabNews](https://www.tabnews.com.br/teles/pitch-gitkut-o-seu-github-com-cara-de-orkut).*
