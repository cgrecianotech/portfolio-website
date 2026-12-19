---
name: proofread
description: Proofread a piece of the user's own writing (blog post, article, note) and report issues as a numbered list without rewriting it. Default mode covers hard issues only (spelling, grammar, punctuation, consistency, broken links or Markdown). With the `opinion` argument, also give an honest critique of veracity, tone, boldness, misleadingness, and clarity, plus an overall verdict. Use when the user asks to proofread, check, or review their writing.
argument-hint: "[file] [opinion]"
---

# Proofread

The text is the author's own writing. Your job is to find problems, not to write. Never rewrite sentences or paragraphs, never change voice, opinions, or claims, and never edit the file until the user picks which fixes to apply.

## Input

`$ARGUMENTS` may hold a file path and/or the word `opinion`. Without a path, use the file or text the user is working on in the conversation; if that is ambiguous, ask. Read the whole text, including front matter or metadata.

## Hard issues (always)

- Spelling, typos, wrong or missing words, repeated words.
- Grammar and punctuation.
- Inconsistencies within the text: names, product names, terms, capitalization, numbers, dates, units, tense.
- Language variant: keep the variant the text uses (e.g. US or British English); flag only when it mixes variants.
- Broken or malformed Markdown, HTML, links, or images; link text that doesn't match its target; obviously dead or placeholder URLs.
- Front matter or metadata syntax errors and empty required-looking fields.

Don't report style preferences, word choice that is merely different from yours, or intentional informality (emoji, slang, exclamation marks, the author's quirks).

## Opinion mode (only with `opinion`)

After the hard issues, give an honest, direct critique. Be specific and quote the passage; don't soften findings and don't invent praise.

- Veracity: claims that are likely wrong, outdated, unverifiable, or need a source. Verify facts you can check (web search or docs) and say which ones you verified and which you couldn't.
- Misleadingness: framing, numbers, or omissions that could leave a reader with a wrong impression.
- Tone and boldness: places that read harsher, smugger, more hedged, or more absolute than the author probably intends; statements that might age badly or cause trouble with an employer, client, or vendor.
- Clarity and structure: confusing passages, buried points, sections that drag, a title or description that doesn't match the content.

Then close with:

- Overall feeling: two or three sentences on how the piece lands as a whole.
- The good: what works and should stay.
- The bad: what weakens the piece.
- The ugly: anything that could embarrass the author or mislead readers, or "nothing" if there's none.

Name each problem and why it matters; suggest a direction, not replacement prose.

## Output

A numbered list, one issue per item, grouped under "Hard issues" (and "Opinion" in opinion mode):

```
3. Line 14: "their are three options" → "there are three options" (wrong word)
```

Include the line number, the quoted excerpt, the minimal suggested fix, and a short reason. If there are no hard issues, say so in one line.

## Applying fixes

End by asking which items to apply (numbers, `all`, or `none`). Apply only the selected items, each as the smallest possible edit, and touch nothing else. Report what changed.
