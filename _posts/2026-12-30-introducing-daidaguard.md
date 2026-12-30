---
layout: post
title: Introducing DaidaGuard - A Data Contract for Your dataLayer
description: DaidaGuard checks your dataLayer events against rules you define, in the browser, in CI and in production. Why we built it, how it works and how a data contract changes the way teams work together.
author: gunnar
date: 2026-12-30 09:00:00 +0100
categories: [GA4, GTM]
tags: [ga4, gtm, ai]
image: /assets/images/blog/introducing-daidaguard.jpg
comments: true
toc: true
lang: en
excerpt: "Tracking errors are usually found at the very end, when somebody looks at a report. DaidaGuard moves that check to where the data is created."
---
Tracking errors are usually found at the very end, when somebody looks at a report and wonders about a number. DaidaGuard moves that check to where the data is created. It does so by putting one thing at the center of your tracking: a data contract.

![Tracking pipeline from development to reports: without a contract, errors are found in reports, with a data contract they are checked in development, CI and on the live website](/assets/images/daidaguard-launch/shift-left.png)
_Shift left: moving the check from the report to where the data is created_

In July 2024, I wrote a post about [ensuring data quality for GA4 at scale](https://gunnargriese.com/posts/ga4-data-quality-at-scale/). Part of it described how to validate a website's dataLayer against JSON Schemas: a custom HTML tag that picks up the events, a validation service on Cloud Run, the results in BigQuery and a dashboard on top. The catch is that you have to build every piece of that yourself (and then keep it running).

A few lengthy dataLayer implementation projects throughout 2026 made the need for this urgent. I found myself checking developers' work, spotting simple bugs, reporting them, and spending a significant amount of time on it. So I developed the first prototypes of what are now DaidaGuard's components, started using them myself and eventually decided to wire them up into one product suite.

Today, we're launching [DaidaGuard](https://daidalytics.com), so that you don't have to build any of this yourself. It checks your dataLayer events in the visitor's browser against rules you define, and shows you which field broke, since when and on which pages. It's free for up to 10 million checked events a month - which should be plenty for the average website out there!

Below, I'll go through the problem it solves, how it works, what it changes for the teams involved and what it won't catch.

{% include newsletter-cta.html %}

## Where Tracking Documentation Falls Short

One Black Week, a client's `purchase` event disappeared overnight. Their payment provider had changed its redirect and dropped the order ID. For two days of the year's most expensive week, every ad platform optimized on zero conversions. The client hadn't noticed, and I only caught it because I happened to look.

Tracking documentation doesn't help you in a case like that. For years, I wrote it myself, in GitBook, Google Docs, Confluence and Excel. And it worked - kind of, mostly. It was brittle, cumbersome to maintain and hard to collaborate on with developers. A document can tell you what a `purchase` event should look like, but it can't tell you whether the one that just fired looks like that (or whether it fired at all). We built DaidaGuard so that catching this doesn't depend on luck.

This matters more now that all of us are handing more of our data work to AI. I [wrote in August](https://gunnargriese.com/posts/analytics-in-the-age-of-ai/) that AI raises the cost of bad inputs, because they now get processed, summarised and distributed much faster than before. A model takes the data as it comes. So the checking has to shift left, to the place where the data is created.

## From a Document to a Data Contract

A data contract takes what you'd write in that documentation and puts it in a form that a machine can check. In DaidaGuard, each event gets a set of rules, stored as a JSON Schema. For a `purchase` event, that could look like this:

```json
{
  "type": "object",
  "required": ["event", "ecommerce"],
  "properties": {
    "event": { "const": "purchase" },
    "ecommerce": {
      "type": "object",
      "required": ["transaction_id", "currency", "value", "items"],
      "properties": {
        "transaction_id": { "type": "string", "pattern": "^T-\\d+$" },
        "currency": { "enum": ["EUR", "DKK", "SEK"] },
        "value": { "type": "number", "minimum": 0 },
        "items": { "type": "array", "minItems": 1 }
      }
    }
  }
}
```

If the website now pushes `value: "129.00"`, the event fails, because the contract asks for a number and got a string. (You don't have to write the JSON by hand, there's a form editor for it.)

Everything else in DaidaGuard follows from putting this contract at the center. Developers test against it, the browser checks live traffic against it, the documentation is generated from it, and your AI assistant can work on it. You define the rules once, and when you publish a change, it reaches all of them.

## How DaidaGuard Works

### Start With What Your Site Already Sends

You install DaidaGuard with a Google Tag Manager template or an HTML snippet. As soon as it's live, the events from your site show up in a discovery inbox, together with sample payloads. From there, you can let AI draft the rules based on those samples, or start blank for events that don't fire yet.

![Discovered Events list with three events and a Draft Schema button for each](/assets/images/daidaguard-launch/discovered-events.png)
_Discovered events, ready to be turned into rules_

Please review what the AI drafts, though. It describes what your site sends today, which isn't always what it should send. If `value` has been a string all along, the draft can't know that you wanted a number.

### Catch Errors Before They Ship

Your rules stay in a workspace until you publish them. In the meantime, developers can add `?daida_bundle=<workspace ID>` to the URL of any page that has DaidaGuard installed, and that tab checks every push against your draft. They don't need a login, and nothing they test is sent to DaidaGuard. The same check can run in CI, for example as part of your Playwright tests, so a broken event can fail the build like any other bug.

![Developer preview dialog with the workspace ID, the URL parameter and the CI bundle link](/assets/images/daidaguard-launch/developer-preview.png)
_Developer preview settings for a workspace_

### Find Out When Something Breaks in Production

Once the rules are published, DaidaGuard checks the events of your real visitors. The original push always runs first, and the script (about 10 KB, loaded asynchronously) never blocks or changes an event.

The check itself runs in the visitor's browser, not on a server of ours. Every event is validated client-side against the published rules, so everything that passes stays on the page and never reaches us. That's a deliberate choice, and a more privacy-friendly one than routing every payload through a third-party checkpoint for validation. Only the events that fail are sent to DaidaGuard's infrastructure, and before they leave the browser we redact a set of fields by default (email addresses and credit card numbers); you can also name your own key-value pairs that should always be redacted, so anything else sensitive in your dataLayer never travels either.

Our demo shop shows what this looks like. The shop moved to new product IDs, `NW-` plus five digits, and published a rule for them. Some product pages kept sending the old `SKU-` format, and the share of valid `view_item` events dropped from 100% to about 80%.

![Health over time chart for view_item, dropping from 100% to about 80% when version 3 was published](/assets/images/daidaguard-launch/health-over-time.png)
_Health of `view_item` after version 3 of the rules was published (simulated data)_

You can see when it started, which pages are affected and, in the actual payload, which field failed:

![A view_item payload with item_id SKU-841633 highlighted because it does not match the pattern NW- plus five digits](/assets/images/daidaguard-launch/failing-field.png)
_Failing payload with the old product ID_

You don't have to sit and watch the dashboard for this. If an event stays below its target (90% by default) for six hours in a row, or doesn't arrive at all for three days, DaidaGuard opens an issue and you get an email the next morning.

Then it's your call whether the site is wrong or the rule is. Here it's the site, so the developer gets a ticket with the failing payload in it, which beats "the numbers look off".

### Read the Documentation That Comes From the Same Rules

The documentation is generated from the schemas, so there's no second document to keep in sync. For each event, it lists the fields, their types, which ones are required and which values are allowed, together with an example push that developers can copy. This is the `view_item` event from above:

![Documentation page for view_item with a table of its fields, types, required flags, rules and examples](/assets/images/daidaguard-launch/documentation.png)
_Documentation of `view_item`, generated from its schema (simulated data)_

The `NW-` pattern that the old product IDs failed is right there in the table, because it's the same rule. Next to the event name, you see how healthy the event is at the moment, and a changelog shows what changed and when. You can add your own descriptions, for example when an event is supposed to fire.

Events that show up on your site without a schema are listed as undocumented, so you can also see what's missing. And for everybody who just wants to read the tracking plan, you can export it as a PDF or Markdown file.

### Let Your AI Assistant Help

DaidaGuard also comes with an [MCP server](https://daidalytics.com/docs/ai-assistants), so you can connect Claude or Cursor to your account. With read-only access, you can ask things like "Why is `view_item` failing, and on which pages?" or "Does this payload pass our purchase rule?". With full access, you can also use it to manage the schemas themselves. The assistant can create new ones, change or remove existing ones, write the descriptions for your documentation, compare your draft with the live version and publish it. So "Make `coupon` an optional text field on `purchase` and show me what changes" is a perfectly fine way to update your data contract.

The changes go into your draft first, and if publishing them could reject events that pass today, the assistant is told to ask you before it does.

## How This Changes the Way Teams Work Together

Measurement teams, developers and business stakeholders all depend on the same events, but they usually look at different things: a spreadsheet, a ticket, the code, a dashboard. With the data contract at the center, they all work from the same definition:

| Step | With a tracking document | With a data contract |
| --- | --- | --- |
| Plan a change | The measurement team updates the document and writes a ticket | The measurement team changes the rules in a workspace |
| Build it | Developers read the document and interpret it | Developers test their pushes against the draft |
| Check it | The measurement team clicks through staging and reports bugs | The check runs locally and in CI, and names the field that's wrong |
| Monitor it | Somebody notices a strange number in a report | DaidaGuard opens an issue with the failing payload |
| Look it up | Stakeholders ask around or find an outdated page | The documentation shows the rules that are live |

With that, we're creating a "true" source of truth. Many tracking documents are called that, but nothing happens when the website stops matching them. Here, the rules that people read are the same rules that every event is checked against, so you find out when the two drift apart.

In the projects I mentioned at the beginning, the third row was me. I was the check, and every simple bug had to go through me before it got back to the developer. And if I didn't catch one (which, believe it or not, sometimes happened), it slipped through and negatively affected the data in the receiving systems.

The way we envision it, a tracking change starts with the contract, before anybody writes code. The measurement team and the developers agree on the rule, the developers build against it and see for themselves when it passes, and the stakeholders can read what was agreed on. That leaves the measurement team with more time for deciding what's worth measuring, instead of checking whether a value is a number or a string.

A tool alone won't get you there, of course. DaidaGuard has no approval step, for example, so you still need to agree on who signs off a change.

## What DaidaGuard Won't Catch

A green dashboard doesn't prove that your tracking is flawless, so here's what to keep in mind:

- **It checks the dataLayer, and only that.** `gtag()` calls, server-side events, native apps and the Measurement Protocol aren't covered.
- **Valid doesn't mean correct.** If the order was 129 EUR and the site pushes 119, the event passes.
- **It can't tell that a single event is missing.** DaidaGuard notices when an event stops arriving altogether, but not when one visitor's `purchase` never fired.
- **It reports, it doesn't enforce.** Broken events still reach your tags. If you want to drop or reroute them, the server-side GTM approach from my 2024 post is still a good option.
- **Alerts aren't instant.** They come in a daily email, so a broken event usually reaches your inbox the next morning. For an event that stops arriving, it takes three days.

Also, a word on privacy: failing events, and samples of events you don't have a rule for yet, are sent to DaidaGuard with a copy of the payload. Email addresses and credit card numbers are redacted in the browser before that happens, but names or phone numbers aren't recognised automatically. If those end up in your dataLayer, add the keys to the PII redaction list during the setup.

## Try It Out

The quickest way to get an impression is the [demo account](https://app.daidalytics.com/demo). It runs on simulated data, you don't need to sign up, and the `view_item` example from above is in there.

If you want to use it on your own site, [create an account](https://daidalytics.com) and follow the [install guide](https://daidalytics.com/docs/install). The free plan doesn't ask for a credit card. If you go over the 10 million events, checking pauses until the next month and your site isn't affected.

And don't try to cover everything on day one. Pick the event that would hurt the most if it broke (it's probably `purchase`), write the rules for it, and see how much of your live traffic passes.

If you have questions, want a demo or find something that doesn't work as it should, ping me on [LinkedIn](https://linkedin.com/in/gunnar-griese).
