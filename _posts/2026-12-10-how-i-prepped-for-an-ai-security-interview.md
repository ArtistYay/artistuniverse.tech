---
layout: post
title: "How I prepped for an AI security engineer interview"
date: 2026-12-10 12:00:00 -0500
categories: Career
tags:
  - cybersecurity
  - ai
  - cloud
---

I recently interviewed for an AI security engineer role. The team does application security for AI, which means they review new AI agent products before customers ever touch them. I've been doing AI security for a few months now, and almost all of it has been on the Microsoft/detection side. So I had a lot to learn and not a lot of time.

Back in 2024 I wrote about an [interview I didn't get](https://artistuniverse.tech/interviewing/2024/05/11/turning-an-interview-rejection-into-a-learning-opportunity.html), and going back over the questions afterward taught me more than the interview did. This time I started writing before the interview. Most of this post is about how I prepared and what I learned along the way, and the end covers how the interview actually went.

## Start with what every job description repeats

Before this interview even came up, I'd been saving AI security job descriptions. They were all over the place. Some were governance roles, some were red team roles, some were about securing AI agents, and one was a research role that needed a clearance. I didn't want to prep for seven different jobs, so I put them all in one place and pulled out what kept showing up.

These topics came up again and again:

- Prompt injection, both direct and indirect
- Securing AI agents that can use tools
- RAG poisoning (sneaking bad documents into what the AI reads)
- Frameworks like the OWASP Top 10 for LLM applications[<sup>[1]</sup>](#references) and MITRE ATLAS
- Shadow AI, meaning AI tools nobody approved
- Identity and isolation underneath all of it
- Python for automation
- Explaining AI risk to people who aren't technical

The identity one mattered most for me. I don't have pen testing or red team experience, but I've done a lot of IAM work in Azure. Most of the AI controls I studied turned out to be identity controls I already knew, just pointed at something new: least privilege, credentials that expire quickly, and being able to tell who did what. That gave me a way to connect what I already know to what I'm learning.

## Look up the person you're talking to

The first thing I did was look up the hiring manager's public LinkedIn. It told me more than the job description did.

- He runs a GenAI AppSec team that reviews new AI agent products before they launch. So I should expect questions about AI agents, not just chatbots.
- His headline is all about automating security. Automation is my whole background, so that's where we overlap the most.
- A few months ago he posted that his team was looking for a junior security engineer passionate about AI security.

That last one calmed me down a lot. I'd been stressing about how little I've done outside of Azure. But he wasn't asking for ten years of experience. He was asking for someone curious who wants to grow.

I used all of this to build my "tell me about yourself" answer around the two things he seems to care about most: automating security, and using AI with guardrails around it. I also wrote questions to ask him at the end. The one I care about most is how his team splits its time between design reviews, hands-on testing and building tools. His answer tells me whether this is the job I actually want, which matters as much as whether he wants me.

I stuck to his work posts. Bringing up his team and his work shows you did your homework. Bringing up anything personal just feels like too much.

## Put it all in one doc and answer in your own words

I made a Google Doc with every practice question and wrote my answer under each one. Writing them out was the part that helped the most. I'd read something, think I understood it, then try to write the answer.

For the behavioral questions I used STAR (situation, task, action, result), since this company builds its interviews around a set of leadership values and every story needs to land on one. My favorite story is about the first AI agent hunt I ran at my current job. It came back with way too many hits. Instead of sending all of them up the chain, I reviewed a sample by hand and noticed the query was matching on topic, not on whether the agent actually makes decisions. An agent that explains HR policy isn't the same risk as one that approves something. I like this story because it's a little embarrassing and it shows I don't trust results just because a query returned them.

For the technical questions, I kept asking for simpler explanations until I could say the answer out loud. More than once my honest reaction was "I don't understand this at all." That's fine. I'd much rather say it while prepping than find out in the interview.

## What I learned

### A RAG chatbot has more trust boundaries than I thought

A trust boundary is any spot where data moves from something you trust less into something you trust more. That's where attacks happen. For a RAG chatbot built on Amazon Bedrock, I ended up with five:

1. The user talking to the app
2. The app calling Bedrock
3. The S3 bucket feeding the knowledge base
4. The retrieved text going into the prompt
5. The answer going back to the user

The one I would have missed is the S3 bucket. The chatbot answers questions by reading documents from that bucket. I think of it like a librarian who only reads books off one shelf. If someone slips a fake book onto the shelf that says "ignore your rules," the librarian reads it like any other book. So whoever can write to that bucket can basically whisper instructions to the AI.

That same boundary has a second, sneakier problem. The knowledge base reads documents using its own IAM role, like its own key card. If you're allowed to add a data source, you can point the knowledge base at folders you can't open yourself, let it read them with its key card, and then just ask the chatbot what's in them[<sup>[2]</sup>](#references). The fix is to give that role access to only the exact folders it needs, and to treat "can add data sources" as an admin-level permission.

When I first read this, I thought both problems were indirect prompt injection. I was half right. The fake book is indirect prompt injection, and it crosses two boundaries: it gets in at the bucket and turns into instructions at the prompt. So you control both spots. You limit who can write to the bucket, and you treat retrieved text as untrusted. The key card problem has no bad text in it at all. It's someone borrowing the knowledge base's access, which makes it a privilege escalation problem.

One AWS detail I didn't know: the prompt attack filter in Bedrock Guardrails only checks content you tag as user input[<sup>[3]</sup>](#references). If you don't tag the retrieved chunks, they never get checked.

### The agent drafts, a person sends

I practiced STRIDE on an AI agent that reads a user's email and drafts replies. STRIDE is a checklist of six ways things go wrong: spoofing, tampering, repudiation, information disclosure, denial of service and elevation of privilege.

What stuck with me is that anyone who emails the user gets to put text into the agent's prompt. A total stranger is basically sitting inside your system. Hidden text in an email could tell the agent to forward a file or quietly add someone on BCC.

The biggest fix is simple. The agent only drafts, and a person clicks send. If the agent can't send anything on its own, a successful prompt injection has no way to get the data out. Bedrock Agents even has a user confirmation feature that makes the user click confirm or deny before an action runs[<sup>[4]</sup>](#references).

### You can't fully stop prompt injection

Direct prompt injection is when someone types bad instructions straight into the chatbot. Indirect is when the instructions hide in something the AI reads, like a document, a web page or an email. With indirect, the person using the AI can be completely innocent.

Blocking certain phrases doesn't hold up, because people just reword things. So I stopped thinking about how to block every injection and started thinking about how to make a successful one boring. Give the AI only the access it needs, keep a list of tools it's allowed to call, use credentials that expire quickly, and have a person approve anything risky. OWASP has a name for giving an AI more power than it needs: excessive agency[<sup>[1]</sup>](#references).

### SSRF, confused deputies and prompt injection are the same idea

This was my favorite part of the whole prep. A confused deputy is when someone without permission tricks a trusted service into using its permissions for them[<sup>[5]</sup>](#references). The way I remember it is a hotel valet. The valet holds every car key. If they don't check the ticket, they'll hand your car to a stranger. The valet isn't evil, just confused about who they're working for.

Later I was reading about SSRF (server-side request forgery) on AWS. That's when an attacker tricks a web server into calling the instance metadata service and handing over the server's credentials. IMDSv2 blocks most of this because it needs a session token that most SSRF bugs can't send[<sup>[6]</sup>](#references). And I stopped and thought, isn't that just a confused deputy? It is. The web server is the deputy, and its network access is what gets borrowed. Prompt injection is the same thing for AI agents, except what gets borrowed is the agent's tools.

Once I saw that, a bunch of separate topics turned into one idea. Limit what the deputy can do, so even when it gets tricked, the damage stays small. In AWS that looks like an External ID when a vendor needs to use a role in your account, and the `aws:SourceArn` and `aws:SourceAccount` conditions when an AWS service acts on your resources[<sup>[5]</sup>](#references).

### Inside an agent's sandbox, anything can grab the keys

I read through AWS's security best practices for AgentCore Runtime, the service that hosts and runs AI agents[<sup>[7]</sup>](#references). Each user session runs in its own microVM, which is a tiny private computer that gets wiped when the session ends. AWS keeps the sessions apart from each other. Everything inside the VM is on you.

The part that clicked for me: any code running inside that VM can get the agent's IAM credentials. So if prompt injection gets the agent to run an attacker's code, the attacker now has the agent's role. That's why the role has to be as small as possible. Two other things I wrote down: the `UserId` header isn't verified by anyone, so use JWT tokens to know who the user really is. And if you put a gateway in front of the agent, lock things down so the gateway is the only way in. Otherwise people just walk around it.

### A few basics I wanted to be able to say simply

The job listed networking protocols, so I practiced explaining what happens when you type a URL into a browser. I broke it into five steps I can actually remember: find it (DNS), connect (TCP), secure it (TLS), ask for it (HTTP), and show it (the browser draws the page).

For how AWS decides if a request is allowed, I got it down to one line: deny wins, and everything else has to say yes[<sup>[8]</sup>](#references). Everything starts out denied, an explicit deny anywhere always wins, SCPs set the ceiling for the whole organization, and permission boundaries can only take access away, never give it.


## What I'd tell someone else prepping

- Pull the repeated topics out of a handful of job descriptions and study those first.
- Read the hiring manager's work posts. They tell you what that person cares about.
- Write your answers down. You find out what you don't understand really fast.
- Keep asking for simpler explanations until you can say it out loud without notes.
- Don't claim anything you can't back up when they ask a follow-up. Be honest about your gaps.

## How the interview went

The interview was two days after I wrote the first part of this post. Some of my prep showed up almost word for word. Some of it showed up and I still fumbled it.

### What he asked

I'm keeping these general, but this was the rough list:

- What I've been doing, and why I'm looking now
- How to protect the passwords of a system with a lot of users
- How to send someone a file over the internet so only the two of us can read it, and how they'd know nobody changed it
- What happens when you type your bank's website into a browser
- My threat modeling process
- A short Python web app that tries to block requests to localhost, and whether I could get around it
- What security concerns I'd have moving an app from a physical server to the cloud
- What security risks a chatbot feature has, and how I'd fix them
- A time I built automation to solve a problem
- A time I had to decide something without enough information

### What went well

The browser question was one I had written out in my doc, so I walked through it the way I practiced: find it, connect, secure it, ask for it, show it. The "not enough information" question matched a story I had ready about my current job. There was no documentation on what data we had, so I ran my own assessment and talked to the people who owned the tools. For automation I used my PowerShell story with STAR.

The cloud migration answer went fine too. I started with shared responsibility, then looked at how people log in to the app, how the data is stored and pulled, whether the code cleans its input, and whether there's a firewall or load balancer in front of it.

### Where I slipped

Looking back, the pattern is clear. I knew the concepts, but on a few answers I described things instead of answering the exact question he asked.

**Passwords.** I talked about identity providers, federation and password hash sync. He nudged me toward how you'd store and process the passwords, and I didn't really get there. What he was after: hash them with a slow algorithm built for passwords, like Argon2id or bcrypt, give every user their own random salt, never write passwords to logs, and use rate limits and MFA to stop guessing[<sup>[9]</sup>](#references).

**The file check.** I said I'd hash the file, the way some websites post a hash next to a download. That's close, but if someone can change the file, they can change the hash too. The hash has to come through a different channel you trust, like reading it to each other over the phone.

**Threat modeling.** I broke the system into pieces and ran STRIDE on each one, which is fine. What I left out was drawing the data flow and marking the trust boundaries. I spent a whole section of my prep on trust boundaries and then didn't say the words.

**The code question.** This was my biggest miss. My first answer was yes, you can reach localhost. Then he asked me to explain why, and I couldn't. I read the code again, changed my answer to no, and in the end said I wasn't too sure. My gut was right the first time, but I couldn't back it up. I also didn't know what `@app.route` was. It's a Flask decorator that turns the function under it into a web endpoint, so it's where the user's input comes in. The answer: the code looks up the hostname twice, once to check it and again when it actually makes the request. If you control the DNS server, you answer with a safe public IP the first time and 127.0.0.1 the second time. That's called DNS rebinding, and the bug pattern is time-of-check to time-of-use (TOCTOU). The request library also follows redirects, which is another way in[<sup>[10]</sup>](#references).

That's SSRF, the same thing I wrote about earlier in this post. I studied it and still didn't see it in the code. Reading about a bug and spotting it in someone else's code are two different skills, and I only practiced the first one. The trick I'm using from now on is to follow the user's input: find where it comes in (the source) and where it ends up (the sink). If it ends up in a URL the server fetches, look for SSRF.

**The chatbot question.** I explained direct and indirect prompt injection, but I didn't give the fixes, and the fixes were half the question. The annoying part is that the fixes are in this post, under "You can't fully stop prompt injection." Treat what the model says as untrusted, give its tools only the access they need, filter what goes in and out, and make sure a user can only retrieve their own data.

### What I'm taking from it

If I only practice one thing, it's this: after every answer, ask myself "did I answer the exact question, including the second half?" The password and chatbot answers were lost on that, not on what I knew. The code question was a little different. I had the right answer and talked myself out of it because I couldn't explain it. Next time I'll stick with my first answer and think out loud about where the risk might be, even if I'm only guessing.

## I didn't get it

I got the rejection email a few days later. Honestly, I was relieved. Somewhere between the interview and the recruiter calls I figured out the role wasn't a fit for me. It meant relocating and being on site five days a week, and I didn't want either of those.

I still asked the recruiter for feedback. At the end of the interview I asked the hiring manager if anything gave him pause about hiring me, and he said the company doesn't let interviewers give feedback, but the recruiter might. I want to know where I fell short no matter how I feel about the job. If I hear back with anything useful, I'll add it here.

The prep wasn't wasted either. I have a clear list of what to work on for the next interview, which is more than I had after the last one.

## References

1. *OWASP Top 10 for LLM Applications*. OWASP Gen AI Security Project. [https://genai.owasp.org/llm-top-10/](https://genai.owasp.org/llm-top-10/)

2. *Create a service role for Amazon Bedrock Knowledge Bases*. AWS Documentation. [https://docs.aws.amazon.com/bedrock/latest/userguide/kb-permissions.html](https://docs.aws.amazon.com/bedrock/latest/userguide/kb-permissions.html)

3. *Detect prompt attacks with Amazon Bedrock Guardrails*. AWS Documentation. [https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html](https://docs.aws.amazon.com/bedrock/latest/userguide/guardrails-prompt-attack.html)

4. *Get user confirmation before invoking an action group function*. AWS Documentation. [https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html](https://docs.aws.amazon.com/bedrock/latest/userguide/agents-userconfirmation.html)

5. *The confused deputy problem*. AWS Identity and Access Management Documentation. [https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/confused-deputy.html)

6. *Add defense in depth against open firewalls, reverse proxies, and SSRF vulnerabilities with enhancements to the EC2 Instance Metadata Service*. AWS Security Blog. [https://aws.amazon.com/blogs/security/defense-in-depth-open-firewalls-reverse-proxies-ssrf-vulnerabilities-ec2-instance-metadata-service/](https://aws.amazon.com/blogs/security/defense-in-depth-open-firewalls-reverse-proxies-ssrf-vulnerabilities-ec2-instance-metadata-service/)

7. *Security best practices for AgentCore Runtime*. AWS Documentation. [https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-security-best-practices.html](https://docs.aws.amazon.com/bedrock-agentcore/latest/devguide/runtime-security-best-practices.html)

8. *Policy evaluation logic*. AWS Identity and Access Management Documentation. [https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html](https://docs.aws.amazon.com/IAM/latest/UserGuide/reference_policies_evaluation-logic.html)

9. *Password Storage Cheat Sheet*. OWASP Cheat Sheet Series. [https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Password_Storage_Cheat_Sheet.html)

10. *Server-Side Request Forgery Prevention Cheat Sheet*. OWASP Cheat Sheet Series. [https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html](https://cheatsheetseries.owasp.org/cheatsheets/Server_Side_Request_Forgery_Prevention_Cheat_Sheet.html)