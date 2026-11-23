---
title: "How do you prepare a knowledge base for your AI assistant?"
seoTitle: "How to Prepare a Knowledge Base for an AI Assistant"
description: "An AI assistant is only as accurate as the information you give it. What goes in the knowledge base, how to write it, keep it current and test it."
answer: "A knowledge base is the single approved source the assistant draws on when it answers. It holds prices and what they include, policies such as cancellation and deposits, opening hours, FAQs taken from real messages, and the topics the assistant must hand to your team. Each entry should be short, dated and unambiguous, and tested with real questions before launch."
date: 2026-11-23
tr: "yapay-zeka-asistani-bilgi-bankasi-nasil-hazirlanir"
draft: true
faqs:
  - q: "Do I need separate software for a knowledge base?"
    a: "Not to begin with. A single shared document or spreadsheet is enough. What matters is that the assistant and your team look at the same file, and that it is clear who is responsible for it."
  - q: "Should daily prices and availability go into the knowledge base?"
    a: "No. Anthropic's customer support guide recommends that, for questions needing real-time information, the assistant connects to the relevant system and fetches the data from there. Write the rule in the knowledge base and take the current figure from your booking or appointment system."
  - q: "How often should the knowledge base be updated?"
    a: "On the day a price, policy or opening time changes. Beyond that, a monthly review of the conversations the assistant could not answer or handed to your team is a good way to find missing entries."
---

## Your assistant is only as accurate as the information you give it

Everything an AI assistant tells your customer comes either from the information you have given it or from the model's general knowledge. The general knowledge knows nothing about your business. Your room rates, your deposit rule or the time you close on Saturdays can only come from the knowledge base you prepare.

OpenAI's guide to accuracy compares this to an exam: either the model has learned the material beforehand, or it has the textbook open in front of it. For business-specific information, the answer is to put that textbook, meaning the relevant information, in front of the model. The same guide separates two kinds of failure: give the model the wrong information and it cannot answer correctly; give it too much irrelevant information and the real facts get drowned out, which leads to made-up answers.

## What actually went wrong in the Air Canada case?

Moffatt v. Air Canada (2024 BCCRT 149) is usually summed up as "the company was held responsible for what its chatbot said". Reading the decision itself gives a more specific lesson about knowledge bases.

In November 2022, after his grandmother died, a customer asked the chatbot on Air Canada's website about bereavement fares. The chatbot said he could apply for the reduced fare within 90 days of the ticket being issued. The "Bereavement travel" page that the chatbot's own link opened said the policy did not apply to requests made after travel had been completed. The same website gave two different answers on the same subject.

In its decision of 14 February 2024, the British Columbia Civil Resolution Tribunal wrote that the company is responsible for all the information on its website, and that it makes no difference whether the information comes from a static page or a chatbot. The tribunal also noted that Air Canada did not explain why customers should have to double-check information found in one part of its website on another part. An Air Canada representative had admitted in correspondence that the chatbot had used "misleading words". Air Canada was ordered to pay a total of CAD 812.02.

The lesson: what your assistant says, what your website and brochures say, and what your team says should all come from the same source.

## What goes into the knowledge base?

| Section | What to write | Who approves it? |
|---|---|---|
| Services and prices | Service name, duration, price or price range, what is and is not included | Owner |
| Policies | Cancellation, deposit, refunds, late arrival, check-in and check-out times, rules on children and pets | Owner |
| Practical information | Opening hours, public holidays, address, directions, parking, payment methods | Operations lead |
| FAQs | Questions drawn from real messages in recent months, with approved answers | The team that handles customer messages |
| Topics not to answer | Topics the assistant passes to your team instead of answering, and who receives them | Owner |

The last row gets the least attention and matters most. For discounts outside your stated policy, complaints, questions about suitability given someone's health, or billing disputes, the assistant passes the conversation to the right person. Anthropic's customer support guide also recommends making sure the assistant does not make promises or enter into agreements it is not authorised to make.

Information that changes daily should stay out of this table. In the same guide, Anthropic recommends that for questions needing real-time information, the assistant connects to the relevant system and takes the data from there. Room availability or free appointment slots should come from your [booking and appointment system](/en/ai-assistants/appointments-reservations); the knowledge base holds only the rule.

## How should entries be written?

**Keep a single source.** The knowledge base should be the one file that also feeds your website copy and the saved replies your team uses. When something changes, this file is updated first, then everything else.

**Date every entry.** A "Valid from: [date]" line stops an old promotion from lingering in answers after it has ended.

**Keep entries short and unambiguous.** One entry should cover one subject. Words such as "usually" or "it depends" push the assistant to guess; if there is an exception, write the exception out.

**Remove contradictions.** If the cancellation window is 48 hours in one place and 24 hours in another, the assistant will pick one of them. That was the problem in the Air Canada case.

**Add examples.** Show, with one or two examples, how customers phrase the question and how you want it answered.

An example entry for a hotel:

> **Early check-in** (valid from: [date])
> Standard check-in time is [time]. Early check-in depends on availability and is confirmed on the morning of arrival. Do not promise it. Charge: [amount or "free"]. If the guest insists, hand over to the front desk.

An example entry for a beauty salon:

> **Appointment cancellation** (valid from: [date])
> If an appointment is cancelled at least [hours] in advance, the deposit is refunded or moved to a new appointment. For later cancellations the deposit is not refunded. If the customer asks for an exception, do not answer; hand over to the salon manager.

For examples in your sector, see our [Hospitality and Tourism](/en/industries/hospitality-tourism) and [Beauty and Aesthetics](/en/industries/beauty-aesthetics) pages.

## What should the assistant do when it does not know?

The first recommendation in Anthropic's guide to reducing hallucinations is to give the model permission to say "I don't know". According to the guide, this single step can drastically reduce false information. The same guide also recommends explicitly instructing the model to use only the information in the documents provided and not its general knowledge.

In business terms: when a question comes in that the knowledge base does not cover, the assistant should not guess. It should say it does not know and pass the conversation to your team. The guide also points out that these techniques reduce hallucinations without eliminating them entirely, and that critical information should always be validated. That is why the handover route is built in from the start.

## Who updates it, and how often?

The knowledge base needs an owner. On the day a price, policy or opening time changes, that person updates the file. Each time, a dated copy of the previous version is kept, so that if an answer causes a problem you can see which information the assistant was working with that day.

Once a month, review the conversations the assistant could not answer or handed to your team. If a question keeps coming up, it becomes a new entry.

## Test with real questions before going live

OpenAI's guide treats a test set of real questions with correct answers as the foundation of the work, and describes a set of 20 or more questions as a good baseline. Pick questions from your messages in recent months, write the correct answer for each, and put them to the assistant.

Make sure the test set includes:

- The same question asked in different ways
- Questions at the edge of a policy, such as a cancellation in the last hour of the window
- Questions the assistant should not answer
- A question the knowledge base does not cover at all

If the assistant's answer does not match your knowledge base, the cause is usually a missing or vague entry. Fix the entry and run the test again.

## Short checklist

1. Is the knowledge base a single file with a named owner?
2. Is every entry dated?
3. Is there any entry left that contradicts your website or saved replies?
4. Are the topics not to answer, and the people they go to, written down?
5. Is the assistant set up to say "I don't know" and hand over?
6. Is there a test set of at least 20 questions from real messages?

Once the knowledge base is ready, the assistant can work from the same information across channels such as [WhatsApp](/en/ai-assistants/whatsapp-assistant) and your [website](/en/ai-assistants/website-assistant). We describe how this works in hotels in our post on the [AI receptionist](/en/blog/hotel-ai-receptionist).

## Sources

- Moffatt v. Air Canada, 2024 BCCRT 149, Civil Resolution Tribunal (British Columbia), 14 February 2024: [decisions.civilresolutionbc.ca](https://decisions.civilresolutionbc.ca/crt/crtd/en/525448/1/document.do)
- Reduce hallucinations, Anthropic, Claude Platform documentation, accessed 23 November 2026: [platform.claude.com](https://platform.claude.com/docs/en/test-and-evaluate/strengthen-guardrails/reduce-hallucinations)
- Customer support agent, Anthropic, Claude Platform documentation, accessed 23 November 2026: [platform.claude.com](https://platform.claude.com/docs/en/about-claude/use-case-guides/customer-support-chat)
- Optimizing LLM Accuracy, OpenAI, API documentation, accessed 23 November 2026: [developers.openai.com](https://developers.openai.com/api/docs/guides/optimizing-llm-accuracy)
