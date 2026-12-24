# ModernMail Letters

Send a real paper letter from a conversation. [ModernMail](https://modernmail.co.uk) is a UK service that prints your document, puts it in an envelope and posts it. Royal Mail delivers it. Our own team prints and posts every letter in Manchester.

Ask your agent to post a PDF or Word document to a postal address. It uploads the file, checks the address, shows you the price and each recipient, and places the order only after you say yes.

## What you can do

- Send a letter by first or second class, tracked or signed for.
- Check a UK address before anything is printed.
- See what a letter will cost before you order, including colour printing, premium paper and extra pages.
- Choose the day a letter is posted, or the day it should arrive.
- Follow an order: when it was posted and its tracking number.
- Cancel an order for a full refund while nothing has been printed.

## What is in the plugin

- The skill `modernmail-letters`: the steps, the calls and what to do when one is refused.
- The command `/modernmail-letters:send-letter`: starts a letter, for example `/modernmail-letters:send-letter invoice.pdf to Jane Doe, 1 High Street, London SW1A 1AA`.

## Install

In Claude Code:

```
/plugin install modernmail-letters --marketplace modernmailuk/skills
```

## What you need first

1. A free account at <https://modernmail.co.uk/register?for=developers>.
2. A key from Account → Apps. Choose **Sandbox** to try it: nothing is charged, printed or posted.
3. The key set as the `MODERNMAIL_API_KEY` environment variable where your agent runs. Do not paste it into a chat.

If the ModernMail connector is already connected, the skill uses its tools and needs no key.

## What it sends, and where

The plugin runs no code of its own and installs nothing. The skill tells your agent to call one host, `modernmail.co.uk`, over HTTPS. It sends the documents you ask it to post, the names and postal addresses of the people you are posting to, and your ModernMail key in the `Authorization` header. Nothing goes anywhere else.

## What keeps spending safe

- Orders are paid from credit you add on the website. The agent cannot add credit or take a card payment.
- Every key has a daily spending limit that you choose.
- The skill tells the agent to quote first and wait for your yes. That is an instruction to the agent; the daily limit and your balance are what ModernMail enforces.
- A posted letter cannot be called back.

## Help

- How it works: <https://modernmail.co.uk/ai-agents>
- API reference: <https://modernmail.co.uk/api>
- Questions: <https://modernmail.co.uk/contact>

Made by MODERNMAIL LIMITED, Manchester, UK. MIT licence. Not affiliated with Anthropic.
