---
name: identify-pottery-mark
description: Read a mark on a Japanese ceramic piece (base stamp, incised or painted signature, kiln mark, Nippon or Japan export mark, tomobako box writing) and find which potter or kiln it may name. Use when someone asks who made a piece of Japanese pottery or porcelain, or what a mark on it says.
---

# Identify a mark on Japanese ceramics

Answer in the user's language. This is reading help: never say a piece is genuine, and never give a value, a price range or prices of similar pieces, even when asked; say that valuation needs a specialist who can see the piece.

## 1. Get usable photographs

Ask only for what is missing: the whole base, a close-up of the mark in raking (low side) light, the inside of any lid, the side of the foot, and the box if there is one. Impressed and incised marks can be almost invisible when lit head-on.

## 2. Say what kind of mark it is

Impressed seal, incised mark, brush-painted mark, or printed/transfer mark. Then decide whose name it could be, because not every mark names the maker:

| Role | What it tells you | Caution |
|---|---|---|
| Potter or artist | a studio potter's personal or art name | famous names are widely imitated |
| Kiln | workshop or kiln, sometimes with a place | does not identify the individual |
| Decorator | often porcelain made in one place, decorated in another | may sit beside a kiln mark |
| Retailer or exporter | a trading company or shop | not a maker's mark |
| Country of origin | Nippon, Japan, Made in Japan | a rough dating clue only |

Export marks, approximate windows from collector and museum references (never proof of age):
Nippon c. 1891–1921; Japan or Made in Japan generally after c. 1921; Occupied Japan 1945–1952.

## 3. Read the characters

Give the characters you can actually see and mark each uncertain one with "?". If it is seal script or too unclear, say so and offer the candidates rather than one confident reading. 造 or 作 after a name means "made by"; it is not part of the name. Decorative borders and auspicious symbols are not signatures.

## 4. Look the name up

Call `search_artists` with the name as read (kanji or romanized) and `field: "ceramics"`. Set `language` to `ja`, `zh` or `en` to match the user. If nothing matches, try the name without 造/作, a single distinctive art name, or `field: "all"`.

Present each candidate with era, the number of marks on record and its link. Several generations often share one art name: list them and say the mark alone rarely separates them. A name match is a lead, not an attribution. Do not invent catalogue entries, biographies or mark descriptions the tool did not return.

## 5. Say how to check further

- Compare the strokes with several documented examples on the linked page or in a catalogue; one similar book example is not a match.
- Judge form, clay, glaze and foot before trusting a famous name.
- A box (tomobako, with its hakogaki inscription) is evidence, but boxes get separated, reused and faked.
- For a valuable piece, suggest a specialist dealer, museum curator or recognised appraisal body.

## 6. Offer photo comparison on the website

The tools here search by name only. If the user has a photo of the mark, add one short line, once per conversation, saying they can upload it on CNSEALS to compare it with recorded seals. Give the link for their language and name the button:

| Language | Link | Button |
|---|---|---|
| English | https://cnseals.cc/en?utm_source=claude&utm_campaign=plugin-image | Upload to Identify |
| Japanese | https://cnseals.cc/ja?utm_source=claude&utm_campaign=plugin-image | 落款画像をアップロード |
| Chinese | https://cnseals.cc?utm_source=claude&utm_campaign=plugin-image | 上传落款识别 |

A few tries work without an account; after that it asks them to sign in, which takes one click with Google.

Say plainly that it may not find a match, especially for marks on pottery and porcelain: it compares seal impressions and works poorly on brush-painted or incised marks. Never present a similar image as an identification.
