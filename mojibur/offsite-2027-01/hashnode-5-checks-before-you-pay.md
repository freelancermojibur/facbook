I repair websites that were built with AI tools such as Lovable, Base44 and v0. A good part of the first hour often goes into finding out what the owner could have told me in two minutes. Here is the list I would like everyone to run through first. It is free, and it makes any quote smaller.

## 1. Is it broken for everyone, or only for you?

Open the site in a private window on your phone, with Wi-Fi off. If it works there, the problem is in your browser: an old cached version, an extension, or a login that has expired. The website itself needs no repair.

If it fails there too, note the exact address. "The site is down" and "only /checkout is blank" are two very different jobs.

## 2. Preview or published version?

AI builders show you a preview. Visitors see the published version. A fix in the preview does nothing for them until you publish again. Compare both side by side before you report a bug. Payments are the classic case: a test checkout works in the preview, and the live site still has the test keys or none at all.

## 3. What was the last thing that changed?

Open the version history and find the last version that worked. Two things can happen:

- You restore it, and the problem is gone. Then repeat your last change in smaller steps.
- You restore it, and the problem stays. Then the cause is probably outside the code: domain, database, an API key, or a plan limit.

Both answers are worth money to whoever repairs it.

## 4. Did you ask the AI for the same fix three times?

Stop after the second failed attempt. Each new attempt adds code on top of the cause, and the cause stays where it was. I wrote about that pattern in [the Lovable fix loop](https://mojibur.hashnode.dev/the-lovable-fix-loop-why-every-fix-breaks-something-else-and-how-i-stop-it).

Ask something different: "Explain why this happens. Do not change any code." The explanation is often useful even when the fix was not.

## 5. Is a secret key visible?

Open the live page, look at the page source and the network tab, and search for `service_role`, `sk_live` or `secret`. A publishable key is meant to be public. A secret key is not. If you find one, replace it at the provider today, before you think about design or speed.

## The message that gets you a fair price

Send this to any developer, me or somebody else:

1. The live address and the page that fails.
2. What should happen, and what happens instead.
3. Since when, and what changed shortly before.
4. What you have already tried.
5. The builder you use, and whether you can invite a collaborator. Never send your password.

With that, a small repair can be priced without guessing. I collected published prices for this kind of work in [vibe coding cleanup: what it costs](https://mojibur.com/blog/vibe-coding-cleanup-cost/).

## When repair is the wrong word

If your project is really a website, with pages, a blog and a contact form, and every small text change costs you credits, the better question is whether it should stay in an app builder at all. For Base44 I compared both sides in [Base44 vs WordPress](https://mojibur.com/blog/base44-vs-wordpress/). Sometimes the honest answer is: stay where you are and publish again.

---

I am Mojibur Rahman, a web developer since 2019. I [fix, finish and launch AI-built sites](https://mojibur.com/fix-lovable-base44-v0-website/) and I make [Shilpi](https://shilpibuilder.com/shilpi/), a WordPress theme that AI tools can edit.
