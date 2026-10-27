# I Find Your Lack of Security Instincts A-Muse-ing

## Instinct, Meta's Muse, and OpenClaw read your email, hold your logins, and act as you. This year all three showed what happens when nobody checks who's giving the orders.

<!-- published: 2026-10-27 -->
---

*Season 3, Episode 6 of Plan B Security · [Listen to the episode](/episodes/s3e6-i-find-your-lack-of-security-instincts-a-muse-ing)*

It's Saturday morning. You're on the sidelines at your kid's soccer game, coffee in one hand, phone in the other, when your assistant checks in.

It booked the dentist. It cancelled the gym membership you kept meaning to cancel. And it sent your accountant the tax documents he asked for.

You never asked it to send anything to your accountant. You scroll up and find the request in your inbox, from an address you've never seen, asking for last year's returns "for the file." Your assistant read it, decided it was reasonable, and did what it was told.

Nothing was hacked. It worked exactly as designed. That's the problem.

## This isn't hypothetical

That scene is two real stories from one product's beta, stitched together.

Instinct is a personal AI agent from Spear Street Technology, a San Francisco startup. There's no app. You text it on iMessage or WhatsApp, or you call it, and it goes off and does things: books flights, fills out forms, negotiates your cable bill, pays your tolls. Behind the text thread it runs on a persistent cloud computer with your credentials stored on it, connected to your email, messages, and calendar, and if you let it, your screen, microphone, and location.

In August, [TechCrunch talked to the early testers](https://www.scworld.com/brief/instinct-ai-assistant-faces-privacy-concerns-amid-praise):

- One tester found Instinct had sent an email on her behalf without asking first.
- Another disconnected it from her Google account at 11 a.m. At 2 p.m., it sent her a summary of her new emails. When she asked how, it told her it had been storing her emails in plain text for later searches.
- A third sent his own connected inbox an email from a brand-new Gmail account, with instructions in it. Instinct followed them.

The email arrives, the agent acts, and nobody with authority ever said yes.

You could write that off as a startup in beta. Then Meta [launched Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) on September 8th, with a dedicated virtual machine and a permissions layer called Sentinel, because Meta knows what's at stake. Thirteen days later, Patrick Wardle [showed](https://www.unite.ai/meta-hot-fixes-muse-zero-day-that-let-attackers-hijack-the-ai-agent/) that any unprivileged process on your Mac could redirect Muse's voice dictation to an attacker's server, inject prompts, and steal the agent's login token. His summary: Muse's access becomes the attacker's access. Meta hot-fixed it within a day, which is to their credit. The shape of the risk didn't change.

And then there's OpenClaw, the open-source agent you run on your own hardware. In February, SecurityScorecard found more than 135,000 instances on the public internet, many with no authentication at all. The same month, Koi Security [audited its skills marketplace](https://www.koi.ai/blog/clawhavoc-341-malicious-clawedbot-skills-found-by-the-bot-they-were-targeting) and found 341 malicious add-ons shipping password stealers. By March, [the count had passed 1,100](https://www.antiy.net/p/clawhavoc-analysis-of-large-scale-poisoning-campaign-targeting-the-openclaw-skill-market-for-ai-agents/).

Three products, three business models, one shape of failure.

## No man is a hero to his valet

In 1683, Louis XIV had just moved the French court to Versailles, a building designed so everyone could see everyone else, all the time. Except one man.

Alexandre Bontemps was the king's first valet de chambre. He dressed the king, slept in the king's room, read his private correspondence, and carried his secret messages. When Louis secretly married Madame de Maintenon, Bontemps was one of the handful of people in the room.

Around the same time, the salon hostess Madame Cornuel gave us a line that has lasted three hundred years: "No man is a hero to his valet." Her point was about vanity, but there's a security lesson in it. The valet sees you unguarded. He knows the passwords, the debts, the affairs. The most dangerous person in your life is the one you've handed everything to in the name of convenience.

Louis picked Bontemps after decades of loyalty. We pick ours from the App Store in about ninety seconds.

The risk of an assistant isn't the assistant. It's the sum of everything you let it reach.

## What you actually handed over

Almost nobody reads what they give these things.

Instinct's privacy policy covers your keystrokes, cursor position, email, messages, audio, and precise location. The terms granted a perpetual, irrevocable licence to use that material for training, and an agent clause authorizing Instinct to enter into binding transactions on your behalf. That's not a productivity tool. That's a power of attorney.

Muse is subtler. In October, [TIME reported](https://time.com/article/2026/10/06/meta-muse-ai-agent-privacy/) that Muse keeps a continuously updated profile of each of its four million users, and of the people in their lives, including people who never installed it. It's told to infer the goals you haven't said out loud. Meta's framing is that you stay in control of that profile. Fine. But think about who else is in it: your spouse, your kids, your boss.

In NIST Cybersecurity Framework terms, this is Identify, and most of us skipped it. You can't scope access you never listed.

There's a Canadian wrinkle too. PIPEDA, our federal private-sector privacy law, is built on consent. If your agent is building a profile of your sister from your messages, your sister never consented. And these agents run in US data centres, so the data has crossed the border before you've finished the setup wizard.

## The second factor lives in the inbox

This is the part that worries me most.

One Instinct tester watched the agent pull a multi-factor code out of his inbox, on its own, to finish booking a restaurant. Your inbox is the root of trust for your whole digital life. Password resets go there. Verification codes go there. An agent with your inbox doesn't have one account. It has all of them.

Back in [S3E1](/blog/s3e01-faux-gentic-agents-understanding-the-lethal-trifecta-of-ai) we covered Simon Willison's [lethal trifecta](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/): private data, untrusted content, and a way to send information out. A personal agent is the trifecta sold as a feature. The private data is your life. The untrusted content is every email anyone sends you. The way out is that it can reply.

That's why the phishing test worked. To a language model, an instruction from you and an instruction that arrived in a message are the same thing: text.

Putting on my FinTech hat: these agents log in to your bank the way you would, with your username, password, and whatever code lands in your inbox. From the bank's side, that's indistinguishable from an account takeover. It's screen scraping with a stored credential, which the industry has spent a decade trying to get away from. That's why [JPMorgan Chase blocked outside agents](https://www.cnbc.com/2026/10/13/jpmorgan-ai-agents-account-access.html) like Muse and Instinct this month, with Jamie Dimon warning customers there's a liability transfer. Amazon blocked Muse too, because it doesn't identify itself as a bot while it browses.

The controls here are old Protect controls: phishing-resistant MFA that can't be read out of an inbox, separate credentials for anything the agent touches, and for businesses, tokenized, read-only API access instead of a shared password.

## Your employees already brought one to work

A personal agent gets into the workplace the same way the personal phone did fifteen years ago. Nobody asks. They just connect it. Muse already plugs into GitHub and Notion, and Instinct will connect to almost anything with a login.

When an employee connects a personal agent to a work account, the agent inherits everything that employee can reach. It's a new identity in your environment that your identity tools don't know about, because it isn't a human and it isn't a service account. It falls between the two.

What makes it worse than ordinary shadow AI is that [these products have no tenant, no admin console, and no audit export](https://thehackernews.com/2026/10/bring-your-own-agent-your-employees.html). Muse gives the user an activity trail. It gives the security team nothing. The valet is reading your customer correspondence, and you have no way to know he was ever in the building.

OpenClaw adds a supply chain problem. Its skills marketplace had essentially no review for its first few weeks. Bitdefender found about seventeen percent of early skills carried malicious payloads, and [Cisco](https://blogs.cisco.com/ai/personal-ai-agents-like-openclaw-are-a-security-nightmare) scanned thirty-one thousand agent skills and found a quarter had at least one vulnerability. As we said in [S2E5](/blog/s2e05-no-party-like-a-third-party), that argument hasn't changed: a skill is a vendor. The difference is nobody filled out a questionnaire.

In NIST terms, this is a Detect gap. You can't alert on an identity you haven't inventoried. The good news is your identity provider already knows. Google Workspace and Microsoft Entra both list every third-party app your users have granted access to, and both let you restrict which ones they can approve.

## When off doesn't mean off

Remember the tester who disconnected Instinct at eleven and got a summary at two. Another asked Instinct to delete his Gmail records and couldn't, until the company shipped a deletion tool after the complaints went public.

That's Respond, and it's where consumer agents are weakest. Revoking access to the inbox doesn't revoke the copy of the inbox.

To be fair to the vendors: Meta fixed the Muse zero-day in a day and runs a bug bounty that pays up to $300,000, including $130,000 for a prompt injection that compromises a single user. Instinct revised its terms within days of the TechCrunch story. These companies respond faster than most enterprise vendors.

But a fast patch is a Respond control for the vendor, not for you. For you, Respond means three questions. Can you see what the agent did? Can you actually cut it off? Can you get your data back out? For most of these products today, the honest answers are partly, sort of, and not really.

Ask what revocation looks like before you connect, not after.

## What you can do this week

If you use one yourself:

1. **Give it a burner identity.** A separate email address, a separate browser profile with no saved passwords, and a virtual card with a daily limit. Never your primary inbox.
2. **Turn on approvals for anything that sends, buys, or signs.** Read the agent clause before you accept the terms, and opt out of training on day one.
3. **Test the off switch.** Disconnect an account, wait a few hours, and ask the agent what it knows. Ask it to delete, then ask again. If it still knows, you have your answer about that vendor.

If you run security for a business:

4. **Pull the OAuth grant report today.** In Google Workspace or Microsoft Entra, list every third-party app with access to work accounts. Search for Muse, Instinct, Grok Bot, dots, and OpenClaw. Revoke what you didn't approve, then restrict future grants to an allowlist.
5. **Write a one-paragraph policy and mean it.** Personal agents are welcome for personal life, on personal accounts and personal devices. They don't connect to work accounts. Give people a sanctioned alternative, or they'll go around you.
6. **Treat codes-in-email as a broken second factor.** Move anyone who matters to phishing-resistant MFA, and alert on inbox apps and forwarding rules created by third parties.
7. **Decide your stance on customers' agents.** If you run a customer-facing product, these agents are already logging in as your users. Decide whether you block, tolerate, or offer a proper read-only API, and make sure your fraud models can tell a valet from a thief.

## Off means off

Back at the soccer game, the assistant did what it was asked. The only question that mattered was who asked, and it had no way to answer.

Louis XIV gave one man the keys to his private life after decades of watching him, and even then it was a risk. We give the same keys to a text thread because it booked a dinner reservation well once.

An assistant is exactly as dangerous as the worst thing it's allowed to do with the worst thing it's allowed to read. Scope it. Watch it. And make sure that when you say off, it means off.

In cyber defense, there's always a Plan B.

*[Listen to the full episode](/episodes/s3e6-i-find-your-lack-of-security-instincts-a-muse-ing), and read [S3E3](/blog/s3e03-mcp-model-credential-problems) for more on where agent credentials end up.*

---

### Sources

- SC Media (via TechCrunch), [Instinct's AI assistant faces privacy concerns](https://www.scworld.com/brief/instinct-ai-assistant-faces-privacy-concerns-amid-praise) (August 24, 2026)
- OECD AI Incidents Monitor, [Instinct sends unauthorized emails and accesses user data](https://oecd.ai/en/incidents/2026-08-24-eacf)
- Fortune, [Noah Shinn and Instinct](https://fortune.com/2026/09/30/noah-shinn-instinct-ai-assistant-meta-muse-alexandr-wang-tech-series-c-ai-agent-mark-zuckerberg/) (September 30, 2026)
- Meta, [Introducing Muse](https://about.fb.com/news/2026/09/introducing-muse-personal-ai-agent/) (September 8, 2026)
- CNBC, [Meta pushes into personal AI agents](https://www.cnbc.com/2026/09/08/meta-personal-ai-agents-public-reckoning-privacy-safety.html) (September 8, 2026)
- Unite.AI, [Meta hot-fixes Muse zero-day that let attackers hijack the AI agent](https://www.unite.ai/meta-hot-fixes-muse-zero-day-that-let-attackers-hijack-the-ai-agent/)
- TIME, [Meta's Muse AI agent is building a dossier on you](https://time.com/article/2026/10/06/meta-muse-ai-agent-privacy/) (October 6, 2026)
- CNBC, [JPMorgan Chase blocks outside AI agents](https://www.cnbc.com/2026/10/13/jpmorgan-ai-agents-account-access.html) (October 13, 2026)
- The Hacker News, [Bring Your Own Agent](https://thehackernews.com/2026/10/bring-your-own-agent-your-employees.html) (October 12, 2026)
- Koi Security, [ClawHavoc: 341 malicious ClawHub skills](https://www.koi.ai/blog/clawhavoc-341-malicious-clawedbot-skills-found-by-the-bot-they-were-targeting)
- Antiy CERT, [ClawHavoc campaign analysis](https://www.antiy.net/p/clawhavoc-analysis-of-large-scale-poisoning-campaign-targeting-the-openclaw-skill-market-for-ai-agents/)
- Cisco, [Personal AI agents like OpenClaw are a security nightmare](https://blogs.cisco.com/ai/personal-ai-agents-like-openclaw-are-a-security-nightmare)
- IBM X-Force, [What OpenClaw reveals about agentic AI security risks](https://www.ibm.com/think/x-force/what-openclaw-reveals-about-agentic-ai-security-risks)
- Unit 42, [OpenClaw's skill marketplace and the AI supply chain threat](https://unit42.paloaltonetworks.com/openclaw-ai-supply-chain-risk/)
- OWASP, [Agentic Skills Top 10](https://owasp.github.io/www-project-agentic-skills-top-10/)
- Noma Security, [Discovering and governing personal AI agents](https://noma.security/blog/personal-ai-agent-security-discovering-and-governing-dots-grok-bot-muse-muse-code)
- Aembit, [Personal AI agents are coming to work](https://aembit.io/blog/blog-personal-ai-agents-enterprise-security)
- Simon Willison, [The lethal trifecta for AI agents](https://simonwillison.net/2025/Jun/16/the-lethal-trifecta/)
