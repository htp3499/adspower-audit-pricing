# Is AdsPower Legit? What the SOC 2 Audit Covers, What the Wallet-Extension Hack Changed, and What 100 Profiles Really Cost (Pricing, Free Plan and Refund Rules)

AdsPower is a real company with a documented security failure. Both halves of that sentence matter if you're about to run client accounts, ad accounts or storefronts through it.

The company is real: Sunflower Tech Pte. Ltd. sits in the site footer, the product dates to 2019, and there are apps for Windows, macOS, Linux, iOS and Android. The core claims hold up too. Profiles are isolated from each other, more than 50 fingerprint parameters are configurable, and you can import up to 1,000 profiles in a single spreadsheet batch. The failure is specific: in January 2025, attackers replaced the MetaMask and OKX wallet extensions distributed through AdsPower's in-app extension center with malicious builds that sent recovery phrases to an outside server. Blockchain security firm SlowMist estimated the losses at about $4.7 million.

AdsPower removed the code, fixed the download links and now sends extension installs to the Chrome Web Store. It has since published SOC 2 Type II (audited in 2025), ISO 27001 and ISO 27701 certificates. None of that erases the incident, and none of it protects you from what you install inside a profile.

The commercial side is where most "is AdsPower legit" answers get vague. There are no refunds once a paid package is confirmed. The free plan gives you 2 profiles and none of the automation you'd want to test. And the subscription does not include proxies, which at scale is the bigger bill.

> **Most readers should test on the free 2-profile plan, then buy Professional at 10 profiles: $9/month, or about $5.40/month billed yearly. Pay monthly for the first cycle, because fees are non-refundable and the free tier has no API, no cloud sync and no batch tools.** 👉 [Start with the 2 free profiles and check current pricing](https://www.adspower.net/share/coupons)

## Who is behind AdsPower, and does the "10M users" claim hold up?

The operating entity is Sunflower Tech Pte. Ltd. in Singapore; AdsPower's own timeline traces the product to a 2019 start in Hong Kong. The number quoted in nearly every review is "10M+ users," and AdsPower defines it precisely: cumulative users who have tried the product as of October 2026. That is not monthly actives. It counts everyone who ever signed up, which is a normal way to market a freemium tool but a weak proxy for how many teams run it daily. The company separately said it had managed over 2.2 billion browser profiles by 2025.

For a legitimacy question, the more useful signals are structural. Payment options include Visa, Mastercard, American Express, UnionPay, PayPal, Alipay, WeChat Pay, Pix, VietQR and MoMo, with no crypto listed. There is a public bug bounty program and a security team that takes down sites impersonating AdsPower, which matters because phishing clones of antidetect browsers are common and a fake download is one of the realistic ways to get your credentials stolen.

## The January 2025 hack: what happened, who was hit, and what changed

Between 21 January 10:00 and 24 January 10:00 UTC, users who installed cryptocurrency wallet extensions through AdsPower's in-app extension center received malicious versions. The code harvested wallet recovery phrases and private keys, with MetaMask and OKX extensions among those targeted. AdsPower's statement, quoted in press coverage at the time, scoped the affected window to those specific days. SlowMist's ~$4.7 million estimate is the most-cited loss figure.

The remediation was concrete: malicious packages removed, download links fixed, affected extensions uninstalled, users notified, and recommended extensions moved to direct Chrome Web Store downloads.

Two things are worth separating. The attack came through the extension distribution channel, not through the profile isolation engine, so it does not mean profiles leak into each other. It does mean a browser that hosts an extension marketplace inside its own app is an attractive target, and the trust chain there extends beyond the browser vendor.

Practical rules if you sign up:

- Never store seed phrases, private keys or exchange logins inside a browser profile.
- Install extensions only from the official Chrome Web Store, not from any in-app recommendation.
- Turn on two-step verification and the login IP allowlist, both available on paid plans.
- Give team members only the permissions their work needs, and remove access when people leave.

## What the certifications prove, and what they don't

SOC 2 Type II is the strongest of the three, because a CPA firm audits whether controls over security, availability and confidentiality actually operated over a period, not just whether they exist on paper. ISO 27001 covers the information security management system and ISO 27701 extends it to privacy and GDPR-aligned data handling. AdsPower says profile data stays encrypted on the user's device and syncs only with explicit consent.

What none of these certificates cover: the extensions you install, the proxies you route through, or whether a platform decides to ban your account. AdsPower cannot guarantee account survival, and any review telling you otherwise is selling something. Platforms weigh payment details, content, behavior patterns, login history and IP reputation alongside the browser fingerprint.

If the security history is acceptable for your risk tolerance, the cheapest way to verify the basics is the free tier. 👉 [Create a free AdsPower account and test one login end to end](https://www.adspower.net/share/coupons)

## Every AdsPower plan and the current price (December 2026)

| Plan | Profiles included | Price | Main limits | Get started |
| --- | --- | --- | --- | --- |
| Free | 2 | $0, no card required | 1 super admin, no team members, no Local API, no cloud sync, no batch tools | [Open the free plan](https://www.adspower.net/share/coupons) |
| Professional | 10 / 20 / 50 / 100 | $9 / $12 / $21 / $36 per month; about $5.40/month at 10 profiles billed yearly | Local API at 120 requests/minute, RPA, Synchronizer, team seats available | [Choose a Professional tier](https://www.adspower.net/share/coupons) |
| Business | 200 to 5,000 | $61/month for 200 profiles, priced per profile; about $126 for 500 and $197 for 1,000 by its tier table | Local API at 300 requests/minute | [Compare Business tiers](https://www.adspower.net/share/coupons) |
| Enterprise | 5,000+ | Custom quote | Local API at 600 requests/minute | [Request Enterprise pricing](https://www.adspower.net/share/coupons) |

Notes that change the arithmetic:

- **Extra team members cost $5 each per month** on paid plans. A five-person team on Professional 100 adds $20/month on top of $36.
- **Proxies are not included.** AdsPower sells partner proxies inside the app at $4.99 per static IP (SOCKS5 only) and $1.60 per GB rotating, or you bring your own provider over HTTP, HTTPS, SOCKS5, SSH, IPv4 or IPv6.
- **Longer terms are cheaper and less forgiving.** Quarterly billing takes about 15% off, yearly takes roughly 40% off, and the deepest discounts come with the longest lock-in. All of it is non-refundable.

## What the free plan actually lets you test

Two profiles, one super admin, no expiry, no credit card. That is enough to confirm a proxy works, a fingerprint renders, and a login sticks across sessions. It is not enough to evaluate the features you'd pay for. The free tier excludes the Local API, cloud sync, batch creation and editing, bulk import and export, and additional team members. Fully randomized fingerprints are a paid feature as well.

That gap matters if automation is your reason for buying. You can build a profile, log into an account and watch it behave normally on the free plan. You cannot connect Selenium, Puppeteer or Playwright, because the Local API isn't there. Budget one paid month for an honest test rather than assuming the free tier represents the product.

## The real monthly cost of running 100 profiles

Take the most common agency setup: 100 profiles, one dedicated IP each.

- **Browser:** Professional 100 is $36/month paying monthly, or about $21.60/month on annual billing, roughly $259 for the year.
- **Proxies through AdsPower's marketplace:** $4.99 per static IP means about $499/month for 100 IPs, or roughly $5,988 a year.
- **Proxies from an outside ISP vendor:** tier pricing I've seen runs about $1.49 per IP per month at 100 IPs and $0.99 at 1,000, so roughly $149/month at your size.
- **Team seats:** $5 per person per month beyond the included super admin.

The browser is the cheap part. Buying static IPs inside the app costs more than ten times the subscription at 100 profiles, and even a cheaper external provider runs several times the browser bill. Budget proxies first and pick the browser tier second, not the other way round.

For comparison, the 10-profile tier at $9/month plus 10 IPs is a realistic small-team starting point before you scale anything. 👉 [See how the 10, 50 and 100 profile tiers are priced](https://www.adspower.net/share/coupons)

## Refunds, auto-renewal and the billing terms nobody quotes

Fees are non-refundable once a paid package is confirmed, under AdsPower's Terms of Use effective 19 November 2026. Plans auto-renew unless you cancel two working days before expiry. There is no money-back window and no prorated exit.

That combination argues for a specific order of operations: pay monthly for the first cycle, verify that your proxies, fingerprints and automation hold up on real accounts, then switch to annual billing once you know you're staying. Committing to the cheapest per-month rate before you've tested anything is the one mistake the discount structure actively encourages.

One more check for readers outside the US: confirm your card handles international payments, or use PayPal, Alipay or one of the other listed methods. A failed renewal near expiry is a bad way to lose access to 200 profiles.

## Where the product is strong, and where it's thin

The fingerprint engine is the strongest part. More than 50 parameters across roughly 25 categories, including Canvas, WebGL, WebGPU, fonts, User-Agent, time zone, language, resolution and geolocation, with Windows, macOS, Linux, Android and iOS fingerprint sets and controls for WebRTC UDP and TLS features. Time zone, language and geolocation can follow the profile's proxy, which is why a static IP per profile keeps a profile consistent week to week. Batch import of 1,000 profiles from Excel or TXT, with duplicate checking on credentials or cookies, is ahead of what most competitors offer.

Automation is genuinely built in rather than bolted on: a no-code RPA recorder, a multi-window Synchronizer that mirrors your clicks across profiles, a Local API with published rate limits, and an MCP server that lets AI coding tools drive profile management. Two browser kernels, SunBrowser on Chromium (Chrome 158 at the end of November 2026) and FlowerBrowser on Firefox (156), let you match whatever the account normally looks like.

The thin parts: proxies are a separate purchase and a separate vendor to manage, the interface is dense enough that new users lose an afternoon to it, and leaving fingerprints on default is usually safer than hand-tuning them into unusual combinations. Fast or identical RPA actions still look like automation to a platform, and no amount of fingerprint work fixes a bad IP or a policy-violating campaign.

## AdsPower vs Multilogin: which fits which job

Multilogin starts at $19/month, offers 5 free profiles on a limited cloud plan, bundles residential, ISP and mobile proxies into the subscription, and includes dedicated Android cloud phones alongside browser profiles. It supports API, ADB, Selenium, Puppeteer and Playwright workflows but no built-in visual RPA.

AdsPower is cheaper at entry, includes RPA and the Synchronizer at no extra cost, and covers iOS fingerprints as well as Android. It does not offer native Android cloud phones, and proxies cost extra.

The split is straightforward. If your work lives in Android apps on cloud phones and you want one bundled vendor for profiles plus proxies, Multilogin's higher monthly price buys real convenience. If you run browser-first workflows with your own proxy supply and want automation included, AdsPower costs less per profile. For a small operation, the ~$10 gap at entry level is less than one month of a decent proxy.

## What real reviews say, and what to discount

On G2, reviewers tend to praise profile management and support responsiveness. Complaints that show up in the same pool concern update bugs, cache issues, translation quality and the learning curve. That mix is typical for a product shipping kernel updates monthly.

Trustpilot needs careful reading. AdsPower's own blog cites 90%+ four- and five-star reviews there, while Trustpilot has displayed a notice on the company's page that the score was unavailable after a number of reviews were removed as fake. Both things can be true at once, but it means star ratings are the least reliable input for this decision. Read recent reviews about refunds, payment handling and support response times instead, since those reflect how the commercial terms are enforced in practice.

## Who shouldn't buy AdsPower

- **You only publish and schedule to social accounts.** A scheduler that connects through official platform logins does that job without fingerprints or proxies, and costs less.
- **You manage one or two accounts you own.** Account isolation solves a problem you don't have.
- **You need Android cloud phones.** AdsPower simulates mobile fingerprints; it doesn't rent you phones.
- **You can't budget for proxies.** The browser alone won't keep accounts separate on shared or recycled IPs.

## FAQ

**Is AdsPower legal?** Buying and using an antidetect browser is legal in most jurisdictions. What you do with the accounts is governed by each platform's terms of service, and violating them can get accounts closed regardless of which browser you used.

**Is it safe after the January 2025 incident?** The vector was the in-app extension channel, which AdsPower closed and redirected to the Chrome Web Store. The residual risk is what you install and what you store inside a profile. Keep wallets out of browser profiles entirely.

**Can I get a refund?** No. Fees are non-refundable once a paid package is confirmed, and plans auto-renew unless cancelled two working days before expiry.

**Is the free plan really 2 profiles?** Yes. Some reviews say 5; the official page says 2, with no team members, no API and no cloud sync.

**Does the price include proxies?** No. AdsPower sells partner proxies in-app at $4.99 per static IP or $1.60 per GB rotating, and supports third-party HTTP, HTTPS, SOCKS5, SSH, IPv4 and IPv6 proxies.

**Will it stop my accounts getting banned?** No tool can promise that. Fingerprint separation is one input among payment history, content, behavior and IP reputation.

**Does it run on my machine?** Windows 10 or later, macOS 11 or later on Apple Silicon or Intel, Ubuntu Desktop 22.04 or later, plus iOS and Android apps.

## How to decide

Two profiles you want to keep separate, or a first paid test of automation: start on the free plan, then Professional 10 at $9/month. Five or more client accounts with a team logging in: Professional 50 at $21/month and a $5 seat for each additional person. Two hundred profiles and above: Business, where per-profile pricing drops and the API rate limit triples. Anyone running less than 50 profiles on Business is paying for headroom they won't use.

Before you pay, confirm two things: the proxy plan and its real monthly cost, and whether you're starting monthly or annual. Monthly first, always, given there is no refund path. 👉 [Open AdsPower's pricing page and pick the tier that matches your profile count](https://www.adspower.net/share/coupons)
