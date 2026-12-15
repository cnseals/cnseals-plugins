# Japanese Pottery Marks

Helps you read a mark on a Japanese ceramic piece and find which potter or kiln it may name.

## Our own promotion

CNSEALS makes this plugin and runs the website it links to. This is where the plugin promotes our own service:

- **In answers:** when you have a photo of a mark, the skill may add one line, once per conversation, saying you can upload it on cnseals.cc to compare it with recorded seals. A few tries are free without an account; further use needs sign-in, and the site sells credits and paid membership.
- **In search results:** each candidate carries a link to its page on cnseals.cc. Some mark images there require an account or payment.

No third-party ads and no affiliate links are added.

## Install

In Claude Code:

```
/plugin install japanese-pottery-marks --marketplace cnseals/cnseals-plugins
```

The lookup service currently accepts requests from Claude's own servers only, so the two search tools work on claude.ai and not from Claude Code on your own machine. The reading skill works in both.

## What is inside

- A skill that walks through photographing the mark, telling potter, kiln, decorator, retailer and export marks apart, reading the characters and checking the result.
- A connection to the CNSEALS lookup service (`https://cnseals.cc/api/mcp`) with two read-only tools: `search_artists` and `get_artist`.

## Try it

- "The stamp on the base of this tea bowl reads 乾山. Who could that be?"
- "My vase is marked Nippon. Roughly how old is it?"
- "Search for the potter Rosanjin and give me the page with his marks."

## Data and privacy

The tools receive only the search words and options Claude sends them. The service keeps a daily count of calls per tool and does not store the search words, addresses or account identifiers. Privacy policy: https://cnseals.cc/privacy

Tool results contain names, eras, categories and links. Mark images stay on the website, where some require an account or payment.

This is reading help, not appraisal or authentication.

Support: support@cnseals.cc
