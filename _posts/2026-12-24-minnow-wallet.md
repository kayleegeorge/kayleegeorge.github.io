---
layout: post
title: "Minnow: a tiny AI wallet"
date: 2026-12-24
permalink: /blog/minnow-wallet/
description: "A Chrome extension that lets websites use your own AI API keys without seeing them."
---

🚨🚨🚨 ***Experimental. Use at your own risk.*** 🚨🚨🚨 *Minnow is a personal project and hasn't been audited. Only add keys you don't care about, and give each key its own spending cap at the provider justtt in case.*

Minnow is a tiny AI wallet: a Chrome extension that lets websites use your AI API keys (Claude, Gemini, OpenAI, OpenRouter or a local Ollama) without ever seeing them.

It's a bit like a crypto wallet (e.g. MetaMask, Phantom). A site asks to connect, you approve it and choose a spending limit, and from then on Minnow calls the model with your key and sends the site only the answer. The site never sees your key, and you can revoke it at any time.

Minnow grew out of a hackathon project I made in 2023 (and won first place lol). You don't actually need something like this anymore because model providers offer "Sign in with ChatGPT" or "Sign in with OpenRouter", but it was still fun to build it out for some toy apps of mine (final slop push of the year!).

[Get Minnow on the Chrome Web Store](https://chromewebstore.google.com/detail/minnow/fpndlbpcagpdonmclgblobkofgoghijd)

Try it with [The Anti-Slop Slop Shop](https://slopshop.fly.dev).

**

## How it works

### Components

<div class="align-col">
  <img src="/public/minnow/architecture.svg" width="100%" style="max-width: 820px" alt="Minnow's components: the web page talks to the extension's content script over postMessage, which relays to the service worker over a runtime port. The service worker holds the vault and calls the AI provider over HTTPS. Keys never cross from the extension to the page." />
  <i>Only the service worker ever holds a decrypted key.</i>
</div>

- The web page (the app, the SDK and a small `window.minnow` shim) is untrusted. Any script on it can call Minnow.
- The content script only relays messages from the page's own window to the service worker. It holds no secrets.
- The service worker owns the encrypted keys, each site's allowance and the spending ledger. It's the only part that talks to providers.
- The approval window is a separate extension window the page can't draw over or read, so what you see there is what you approve.

There's no Minnow server. The only network traffic goes to the providers you've added a key for.

### A request

<div class="align-col">
  <img src="/public/minnow/request-flow.svg" width="100%" style="max-width: 820px" alt="Sequence diagram of a site connecting to Minnow and streaming a reply." />
  <i>Connecting happens once per site; the rest happens for every request.</i>
</div>

1. The site calls `connect()`. Minnow opens the approval window, showing the site's address as Chrome reports it.
2. You pick a key, a model and a spending limit. The site gets back its allowance, never the key.
3. For each request the site sends only the conversation. It can't name a server or add headers.
4. Minnow checks the site, reserves the most the request could cost, decrypts the key, and calls the provider itself.
5. The reply streams back to the page, and Minnow charges the actual cost.

### What a site can and can't do

A connected site _can_ send prompts within your limits and read the replies, see its own limits and spend, and ask for more (which opens the approval window again).

It _cannot_:

- read your key, since no message ever contains it and provider errors are scrubbed
- send your key anywhere else, since each key only goes to its provider's fixed address
- spend past its limit, even with many requests at once
- run from a background tab or an embedded frame
- see your other keys, other sites or your activity

What Minnow doesn't protect against: an approved site can still send prompts you wouldn't, within your limits. Every script on that site shares its allowance. Providers see your prompts. And nothing an extension does helps if your computer or browser is compromised.

### Keys and limits

Keys are encrypted with a passphrase (PBKDF2, 600,000 rounds, then AES-256-GCM) and never leave this browser profile. Minnow locks after 30 idle minutes.

Each site's limit is checked before a request goes out, using the worst-case cost, so parallel requests can't sneak past it. The dollar figures are estimates from a built-in price table. For a hard ceiling, also set a spending cap on the key at the provider.

| Provider | Only place the key is sent |
| --- | --- |
| Anthropic | `api.anthropic.com` |
| Google Gemini | `generativelanguage.googleapis.com` |
| OpenAI | `api.openai.com` |
| OpenRouter | `openrouter.ai` |
| Ollama | `localhost:11434` (no key) |

### For developers

An app using Minnow needs no backend, accounts or billing. It usually doesn't name a model, so each person gets the one they picked.

```ts
import { detectMinnow } from '@minnow/sdk';

const minnow = await detectMinnow();   // null if the extension isn't installed
await minnow.connect({ appName: 'My App', suggestedBudget: { maxUsdPerSession: 0.5 } });

for await (const chunk of minnow.stream({
  messages: [{ role: 'user', content: 'Explain DNS like I am five.' }],
})) {
  if (chunk.type === 'text_delta') output.textContent += chunk.text;
}
```

### Checking it yourself

Open Minnow's service worker from `chrome://extensions` (under _Inspect views_) and watch the network tab: the only outgoing requests go to providers you've added. The manifest asks for three permissions (`storage`, `alarms`, `activeTab`) and host access to just those provider addresses. You can also read the full architecture spec and source code on [GitHub](https://github.com/kayleegeorge/minnow-wallet).

### How you (might?) actually do this

Minnow has a pretty bug flaw: since the browser makes every call, the app's prompts have to live in the browser too, so anyone can read them. That's fine for toy apps, but a real product usually wants to keep its prompts on its server.

In practice, this should probably be a custodial relay, a trusted server in the middle. Say Notion wants to offer AI features but it's too expensive to pay for everyone's usage. You could connect your OpenRouter account to the relay instead. The relay keeps your key, mints Notion a scoped service key, makes the calls for Notion's server (prompts stay private), and sends the results back to you. 

But this also kind of breaks down because of company incentives: model providers like OpenAI probably want to own the product layer too, so they'd rather build their own Notion than let Notion run on your account.

Also, a relay is way too annoying to do for a toy project. Custodying people's keys is a huge security risk (especially right now). If it takes payments and uses its own keys instead, it's holding people's money and has to deal with stolen credit cards and chargebacks. So OpenRouter will very much suffice :)
