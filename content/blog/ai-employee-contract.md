---
title: "AI Employee Contracts: What to Check Before You Sign With a Provider"
seoTitle: "AI Employee Contract: What to Check Before You Sign"
description: "The clauses that matter in an AI Employee contract: scope, who owns your data, what happens when it makes a mistake, price changes, and how you get out."
keyword: "AI employee contract"
category: "AI Employee 101"
author: brandon
published: 2026-12-07
takeaways:
  - "The contract should list the duties, the systems it can log in to and what it must ask a person about first. A vague scope is the most common source of disputes later."
  - "Get it in writing that your data, your instructions and its logs belong to you, and that none of it is used to train anyone's models."
  - "You're responsible for what an AI Employee tells your customers, so read the mistakes and liability sections closely."
  - "Check how you leave before you sign: notice period, what you get back, and how fast they delete your data."
related:
  - ai-employee-cost
  - ai-employee-data-security
  - how-to-hire-an-ai-employee
faq:
  - q: "What should an AI Employee contract include?"
    a: "The duties it will handle, the systems it can access and with what permissions, what it must ask a person about first, who owns your data and its instructions, where your data is stored and who processes it, how mistakes are handled, who maintains it, how the price can change, and how you end the contract and get your data back."
  - q: "Who is responsible if an AI Employee gives a customer wrong information?"
    a: "Usually the business that put it in front of the customer. In Moffatt v. Air Canada, a Canadian tribunal held the airline responsible for what its website chatbot told a customer about a refund. Your contract with the provider decides whether they share any of that cost, so read the liability section closely."
  - q: "Can an AI provider use my business data to train its models?"
    a: "It depends on the contract. Some model makers say they don't train on business data by default, but your provider may use other services too. Ask for a clause that says none of your data, instructions or logs are used to train any model, by the provider or anyone it works with."
  - q: "How long should an AI Employee contract be?"
    a: "Long enough to cover setup and a few months of tuning, with a short notice period after that. Be careful with long fixed terms that renew automatically, and check what it costs to leave early."
syndication:
  cover: /blog/ai-employee-contract/01-cover.jpg
  linkedin_title: "Before You Sign an AI Employee Contract, Read These Seven Sections"
  substack_subtitle: "Scope, data, mistakes, maintenance, price changes and the way out: the parts of an AI Employee contract that decide how it goes."
  tags: ["Artificial Intelligence", "Small Business", "Contracts", "Data Privacy", "Automation"]
  share_text: |
    Most AI Employee contracts I read have a clause that lets the provider use your customer messages to "improve the service."

    That one line decides whether your client emails end up training someone else's product. It's usually on page six.

    I wrote up the seven sections I'd read before signing with any provider: scope, data ownership, where the data goes, mistakes, maintenance, price changes and how you get out.

    Full article below 👇
  page_caption: |
    An AI Employee logs in to your systems and talks to your customers, so its contract matters more than a normal software subscription. We wrote up what to check before you sign: the scope, who owns your data, who pays for mistakes, how the price can change, and how you leave.
---

A few lines into section six of most AI provider agreements, there's a sentence saying the provider may use "customer content" to improve its services. In a contract for a spreadsheet tool, that might not matter much. In a contract for an [AI Employee](/blog/what-is-an-ai-employee) that reads your client emails, books your patients and answers your tenants, it means your customers' messages could end up training someone else's product.

I've spent four years building AI systems and agents for businesses, and I've read a lot of these contracts. The problems that come up six months in almost always trace back to something the contract left vague: what the AI Employee was supposed to do, or what happens to the data when the owner wants out.

These are the sections I'd read before signing with any provider.

![Seven sections to read in an AI Employee contract](/blog/ai-employee-contract/02-checklist.jpg)

## Why this contract matters more than a software subscription

A normal software contract covers a tool your staff uses. An AI Employee acts on its own. It replies to customers and updates records, and every one of those actions happens in your business's name.

That changes who carries the risk. In [Moffatt v. Air Canada](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/), a customer asked the airline's website chatbot about bereavement fares and was told he could claim a refund after travelling. The actual policy said otherwise. The airline argued the chatbot was responsible for its own answers. The tribunal rejected that and ordered the airline to pay the difference, holding that a company is responsible for all the information on its website, whether it comes from a static page or a chatbot.

So assume that whatever your AI Employee tells a customer, you said it. The contract is where you decide how much of that risk the provider shares, and what they owe you when it goes wrong.

## The scope: what it's contracted to do

The first thing I'd read is the description of the work. A good one reads like a job description. It names the duties ("answers booking requests in the shared inbox, confirms appointments by text, sends intake forms"), the systems it can log in to, and what it's allowed to do in each one.

It should also list what the AI Employee must bring to a person first. At a law firm, that might be anything that sounds like legal advice and any new matter before a conflict check. At an online store, refunds over a set amount. At a property management company, any maintenance request that mentions water, gas or a lock. If the contract only says "AI-powered customer support", you have nothing to point to when it starts doing something you didn't expect, or stops doing something you assumed was included.

Before you get this far, it helps to know which role you're filling and which duties should stay with a person. Some websites offer [free assessments](/assessment) that check whether a role can be filled by an AI Employee, which gives you a starting list to compare against the provider's scope.

I'd also check the volume limits. Many contracts set a number of conversations, tasks or messages per month. Find out what happens when you go over: does it stop, does it slow down, or do you get a bill?

## Who owns your data, its instructions and its work

Three things get created once an AI Employee is running, and the contract should say you own all of them.

Your data is the obvious one: customer records, emails, documents and anything else it reads. The less obvious ones are the instructions it runs on (the written process for how your business handles a booking, a complaint or an invoice) and the log of everything it did. The instructions often take weeks of work from your own staff to get right. If the provider owns them, you'd be starting over if you ever switched.

Then there's training. Some model makers state their policy plainly. [OpenAI says](https://openai.com/business-data/) that by default it doesn't train its models on business data from its business products and API. But your provider may use more than one service, and its own terms can say something different. I'd ask for a single clause that covers everyone: none of your data, instructions or logs are used to train or improve any model, by the provider or anyone it works with.

![Pull quote](/blog/ai-employee-contract/03-quote.jpg)

## Where your data goes and who else touches it

An AI Employee almost never runs on one company's systems. A typical setup involves the provider, one or more AI model companies, a hosting service, and connections into your own tools like your practice management system, your CRM or your accounting software. Each of those is a place your data travels through.

![Questions to ask about your data, and what a good answer looks like](/blog/ai-employee-contract/04-data-questions.jpg)

The contract, or a data processing agreement attached to it, should list those other companies (often called subprocessors) and tell you before a new one is added. It should say where the data is stored, how long it's kept, how fast you'll be told about a breach, and how it's deleted when you leave. If you're in a regulated field like healthcare, finance or law, your own rules about client information apply to the AI Employee too, and the contract needs to meet them. I covered the security side in more detail in [AI Employee data security](/blog/ai-employee-data-security).

<!-- cta -->

## What happens when it makes a mistake

Every AI Employee will get something wrong eventually. The contract should describe what happens next.

I'd look for three things. First, how mistakes are reported and how fast the provider responds: a wrong reply to a patient on a Saturday shouldn't wait until Tuesday. Second, who fixes the cause. If it booked three appointments into a closed day because nobody told it about a holiday, someone has to update the instructions, and the contract should say whether that's included. Third, the liability cap. Most software contracts limit what the provider owes you to the fees you paid over a set period. That might be fine for a scheduling error. It's thin for a privacy breach involving your client files, so check whether data breaches have a separate, higher cap.

Also check the permissions it's given. The contract can only do so much. An AI Employee that can't issue refunds over a set amount, or can't delete records, can't make those mistakes in the first place.

## Who maintains it, and what counts as a change

Your business will change. You'll add a service, switch software, change your cancellation policy or hire a new office manager who wants things done differently. An AI Employee that nobody updates slowly drifts out of date.

The contract should say who keeps it current and what's included. Is updating the instructions for a new policy part of the monthly fee, or billed as a change request? How many changes a month are covered? How fast are they made? The AI models underneath also change. Providers swap or update them, which can change how the AI Employee writes and decides. I'd want notice before that happens and some testing before it goes live on my customers.

## How the price is set and how it can change

AI Employees are usually priced one of two ways. You can assemble one yourself from software subscriptions (an agent platform, model usage, connections to your tools) and have someone on staff build and maintain it. Or a provider builds and maintains it for a monthly fee. I went through what drives each in [what an AI Employee costs](/blog/ai-employee-cost).

Whichever you choose, the contract should spell out every charge: setup fees, the monthly fee, usage charges for messages or calls over the limit, and the price of change requests. Then look for the clause that lets the provider raise prices. How much notice do you get, and can you leave if you don't accept the increase? Usage-based charges deserve the most attention, because a busy month can double a bill nobody budgeted for.

![Red flags in an AI Employee contract, and what to ask for instead](/blog/ai-employee-contract/05-red-flags.jpg)

## How you get out

Read the exit before you sign. Check the length of the first term, whether it renews automatically, how much notice you need to give, and what it costs to leave early. A fixed term long enough to cover setup and a few months of tuning is reasonable. A multi-year term that renews on its own is a lot to commit to for something you haven't seen working in your business.

Then check what you get back. At minimum: a full export of your data, the written instructions it ran on and its activity log, in a format you can read without their software. The contract should also say how long the provider keeps your data after you leave and that you'll get written confirmation when it's deleted.

![What should happen when you end an AI Employee contract](/blog/ai-employee-contract/06-exit.jpg)

Access matters too. The AI Employee holds logins to your email, calendar and other systems. On the last day, every one of those should be revoked, and someone on your side should check.

## Before you sign

Ask the provider for their standard agreement and any data processing agreement before the sales call ends, and read them with the seven sections above next to you. Write down every place where the answer is missing or vague, and ask for it in writing. A good provider will have heard these questions before and will answer them without fuss.

If the contract covers client files, health information or anything else your own regulator cares about, have your lawyer read the liability, data and termination sections. That's a short review, and those three sections are where the expensive surprises sit.

*Case summary: [American Bar Association, Business Law Today](https://www.americanbar.org/groups/business_law/resources/business-law-today/2024-february/bc-tribunal-confirms-companies-remain-liable-information-provided-ai-chatbot/), February 2024. Training policy: [OpenAI, Business data privacy, security, and compliance](https://openai.com/business-data/). This article is general information from my own work reading and building around these agreements, not legal advice.*
