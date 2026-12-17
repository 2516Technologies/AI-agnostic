# AI tokens: what they are and how they add up

A plain-language guide for small business owners.

## The short version

A **token** is the small piece of text an AI model reads and writes. It can be a word, part of a word, or a punctuation mark. The AI measures everything in tokens: your question, your files, the chat so far and its answer.

## How big is a token?

It depends on the model and the language. Anthropic's figures give these rough sizes for English:

| Models | Characters per token | Tokens in 1,000 words |
| --- | --- | --- |
| Older Claude models (before 4.7) | about 3.5 | about 1,600 |
| Claude 4.7 and later | about 2.7 | about 2,100 |

Newer models produce about 30% more tokens for the same text. The word counts are our estimate, so use a token counter when you need an exact number.

## What gets counted

| Type | What it includes |
| --- | --- |
| **Input** | Your message, attached and project files, instructions, earlier turns of the chat, and results from connected tools |
| **Output** | What the model writes back. On some models this includes its thinking |

Output usually costs more than input.

## How cost is calculated

This applies when you pay per use through the API (the developer connection).

**Cost = (input tokens x input price) + (output tokens x output price)**

Prices are quoted per million tokens. Claude list prices in US dollars, checked December 17, 2026:

| Model | Input, per million | Output, per million |
| --- | --- | --- |
| Claude Haiku 5.5 (prompts up to 100,000 tokens) | $0.10 | $0.50 |
| Claude Sonnet 5.5 | $2.00 | $10.00 |
| Claude Opus 5.5 | $4.00 | $20.00 |
| Claude Fable 5.2 | $8.00 | $40.00 |

Haiku 5.5 costs more for prompts over 100,000 tokens ($0.50 and $2.50).

### Example: one question

You send 2,000 tokens and get 500 back, using Sonnet 5.5.

| Part | Math | Cost |
| --- | --- | --- |
| Input | 2,000 x $2.00 / 1,000,000 | $0.004 |
| Output | 500 x $10.00 / 1,000,000 | $0.005 |
| **Total** | | **$0.009** |

Less than one cent.

## Why long chats cost more

The model does not remember your chat on its own. Each new message sends the earlier conversation again.

Say you attach 5,000 tokens of files, each message is 200 tokens and each reply is 500.

| Message | Input tokens sent |
| --- | --- |
| 1st | 5,200 |
| 5th | 8,000 |
| 10th | 11,500 |

Across ten messages that is 83,500 input tokens and 5,000 output tokens: about **$0.22** on Sonnet 5.5, before any discount.

## Two discounts on the API

- **Prompt caching:** text that is reused can be stored and read back for much less than the normal input price. Storing it costs a little more than normal the first time.
- **Batch processing:** work that can wait is half price.

## If you use a monthly plan

On Claude's subscription plans you are not billed per token. You have **usage limits** instead:

- A session limit that resets every five hours. Verified Ultra accounts do not have one.
- On paid plans, weekly limits as well.
- Chat, Claude Code and the desktop app draw from the same allowance.

Longer conversations, bigger files, stronger models and extra tools all use it faster. Check where you stand under **Settings**, then **Usage**.

**Usage limit and context window are different.** The usage limit is how much you can do over time. The context window is how much one conversation can hold at once.

## Seven ways to use fewer tokens

1. Start a new chat for a new topic.
2. Attach only the files the task needs.
3. Keep context files short and current.
4. Use a smaller model for routine work.
5. Ask for the length you want, such as "five bullets".
6. Put your whole request in one message.
7. Turn off connectors you are not using.

## Sources

- Anthropic glossary: platform.claude.com/docs/en/about-claude/glossary
- Claude pricing: platform.claude.com/docs/en/about-claude/pricing
- Usage and length limits: support.claude.com/en/articles/11647753

*Prices and limits change. Check the links before relying on a number.*
