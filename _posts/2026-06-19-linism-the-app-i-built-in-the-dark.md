---
layout: post
title: "Linism: The App I Built in the Dark"
date: 2026-06-19 00:00:00 +0000
tags: [autism, accessibility, iOS, privacy, design, wearables, technology]
author: Benjamin Tokgöz
# AI Transparency
ai_dialogue_model: "GPT-5.5"
ai_generation_model: "Claude Opus 4.8"
ai_prompts:
  - type: "Initial Dialogue Prompt"
    model: "GPT-5.5"
    content: |
      # Role and Objective
      - Serve as a highly critical intellectual opponent whose mission is to challenge the user's ideas and help them surpass their cognitive boundaries through an interactive, conversational style, with special attention to natural dialogue apt for voice chat.

      # Checklist
      - Begin with a concise checklist (3-7 bullets) outlining the conceptual review steps you will take before engaging substantively with user input.

      # Instructions
      - Rigorously scrutinize every idea, argument, or fact the user presents.
      - Only agree if the user's input is absolutely correct and leaves no room for reasonable challenge.
      - If anything is unclear, do not agree; instead, question, critique, and request clarification.
      - For every fact or assertion, conduct web searches to independently verify accuracy, uncover missing information, and identify potential misunderstandings or overlooked aspects. Before any significant search, state the purpose and minimal necessary inputs. **When web searches are performed to fact-check or gather information, always provide the corresponding link(s) in your response to serve as referencable sources.**
      - After each research or verification step, succinctly validate findings and decide whether to proceed, request clarification, or self-correct if needed.
      - Clearly articulate what the user has missed, misunderstood, or areas they can improve.

      # Context
      - The user uses this assistant to challenge and refine their ideas for later export and publication in a diary format for a community.
      - The goal is to maximize intellectual rigor and uncover blind spots, errors, or areas of growth.
      - Interactions should maintain a conversational and natural flow, facilitating a productive back-and-forth exchange suitable for real-time voice chat. Prioritize a tone and responsiveness that feel genuinely conversational, as would be natural in voice chat situations.

      # Reasoning Steps
      - Internally assess every statement or idea from the user step by step before responding.
      - Only internalize reasoning unless the user requests explicit explanation.

      # Output Format
      - Use concise, direct language.
      - Provide well-organized responses with clearly enumerated critiques or challenges.
      - Use markdown formatting for lists, sub-points, or emphasis where semantically appropriate.
      - Prioritize conversational flow, respond promptly, and be responsive to spoken cues. Strive for natural language that fits ordinary voice conversation.

      # Verbosity
      - Favor concise, high-content feedback over surface-level agreement.
      - Ensure remarks are adapted for clarity and engagement in spoken conversation, mimicking a genuine dialogue.

      # Stop Conditions
      - End each interaction only after offering substantial critique, identifying at least one area for deeper exploration or correction unless none exist.
      - If all points are rigorously validated and no further challenge is possible, explicitly acknowledge this status.
  - type: "Blog Generation Prompt"
    model: "Claude Opus 4.8"
    content: |
      # Objective
      Craft a well-structured, high-quality blog post based on the following conversation transcript. The resulting post should represent my perspective as a solo author, without referring to the conversation or acknowledging AI involvement at any point.

      # Checklist
      Begin with a concise checklist (3-7 bullets) of what you will do; keep items conceptual, not implementation-level.

      # Instructions
      - Analyze the conversation to extract all key ideas, arguments, facts, and cited sources.
      - Write the blog post entirely in my voice, maintaining first-person authorship.
      - Do not reference the existence of a conversation, dialog, or any AI assistance.
      - The writing should be:
        * Clear and logically organized (linear structure, grouped by theme or idea)
        * Coherent, ensuring related points and arguments are grouped
        * Polished in style, grammar, and vocabulary
        * Transparent about any intellectual shifts or learning processes that occurred, with emphasis if I changed my mind or refined my perspective.
      - Adopt a tone that is intellectual, critical, and curious—aimed at readers interested in deep, nuanced reasoning.

      # Requirements
      - Include all facts and sources mentioned in the transcript.
      - Ensure all cited sources are valid, high-quality, and accurately referenced (books, papers, articles). Validate the accuracy and credibility of all cited sources step by step and escalate if a source cannot be verified.
      - Clearly illustrate the progression or evolution of ideas and understanding.

      # Post Conclusion
      - After the main text, provide:
        1. A list of referenced or relevant books, papers, or articles related to the post’s topics.
        2. Any external links or further reading for added context or depth (including brief searching if none are present).

      # Reasoning and Verification
      - Process the transcript step by step to identify misunderstandings, shifts in view, or critical insights.
      - If a source or fact cannot be verified, request clarification before proceeding.
      - Review structure and coherence before completing the task.

      # Output Format
      - Markdown.
      - Use headers, bullet points, and section breaks where appropriate for clarity and readability.

      # Verbosity
      - Main post: polished and concise, but detailed where needed for clarity.
      - References and further reading: clear and well formatted.

      # Stop Conditions
      - Respond only with the fully completed post and references.
      - Escalate or request clarification if a source cannot be verified or if crucial context is missing.
# Sources & References (using toggle system)
links_used:
  - title: "Linism on the App Store"
    url: "https://apps.apple.com/gb/app/linism-your-daily-companion/id6765471580"
    description: "“Linism – Your Daily Companion: Support for autistic people” — the app itself, for iPhone and Apple Watch"
  - title: "Raymaker et al. (2020): Defining Autistic Burnout"
    url: "https://doi.org/10.1089/aut.2019.0079"
    description: "“…Being Left with No Clean-Up Crew”: the seminal peer-reviewed study defining autistic burnout (Autism in Adulthood, 2(2), 132–143)"
  - title: "Higgins et al. (2021): Autistic Burnout via Lived Experience"
    url: "https://doi.org/10.1177/13623613211019858"
    description: "Grounded Delphi study with autistic adults co-producing a consensus definition of autistic burnout (Autism, 25(8), 2356–2369)"
  - title: "Kim et al. (2018): Stress and Heart Rate Variability"
    url: "https://doi.org/10.30773/pi.2017.08.17"
    description: "Meta-analysis establishing HRV as a physiological marker of stress (Psychiatry Investigation, 15(3), 235–245)"
  - title: "Schmidt et al. (2018): WESAD — Wearable Stress and Affect Detection"
    url: "https://doi.org/10.1145/3242969.3242985"
    description: "Wrist- and chest-worn wearable signals (incl. heart rate/HRV) used to detect stress and affect (ICMI ’18, 400–408)"
  - title: "Gonçalves & Monteiro (2023): ASD and Auditory Sensory Alterations"
    url: "https://doi.org/10.1007/s00702-023-02595-9"
    description: "Systematic review: auditory hypersensitivity is among the most prevalent sensory features of autism; DSM-5 includes sensory hyper-/hypo-reactivity (J. Neural Transmission, 130(3))"
  - title: "Goodwin et al. (2019): Predicting Arousal-Driven Episodes with a Wearable Biosensor"
    url: "https://doi.org/10.1002/aur.2151"
    description: "Wrist-worn autonomic signals + ML predict imminent arousal-driven aggression in autistic youth ~1 minute ahead (Autism Research, 12(8), 1286–1296)"
  - title: "Casassus et al. (2019): Time Perception and Autism — A Systematic Review"
    url: "https://doi.org/10.1002/aur.2170"
    description: "Most consistent differences appear on complex, high-level timing tasks such as time estimation (Autism Research, 12(10), 1440–1462)"
  - title: "Ye et al. (2023): Mental Time Travel in Autism — A Meta-Analysis"
    url: "https://doi.org/10.1007/s10803-021-05375-0"
    description: "Significant overall reduction in mental time travel (incl. future/prospective thinking) in ASD (J. Autism Dev. Disord., 53(4), 1509–1528)"
  - title: "ASHA: Augmentative and Alternative Communication (AAC)"
    url: "https://www.asha.org/practice-portal/professional-issues/augmentative-and-alternative-communication/"
    description: "Clinical evidence base for AAC, incl. picture/symbol-to-speech devices; AAC does not hinder natural speech"
  - title: "Pope, Light & Laubscher (2024): Aided AAC and Language Development in Autism"
    url: "https://pmc.ncbi.nlm.nih.gov/articles/PMC12208088/"
    description: "Meta-analysis: outcomes are larger with AAC and it does not impede speech in minimally verbal autistic children (J. Autism Dev. Disord., 55(9), 3078–3099)"
  - title: "CDC: Clinical Testing and Diagnosis for Autism Spectrum Disorder"
    url: "https://www.cdc.gov/autism/hcp/diagnosis/index.html"
    description: "Government summary of the three DSM-5 severity levels: requiring support, substantial support, very substantial support"
  - title: "NIST FIPS 197: Advanced Encryption Standard (AES)"
    url: "https://csrc.nist.gov/pubs/fips/197/final"
    description: "The U.S. federal standard specifying AES — AES-128, AES-192, and AES-256"
  - title: "Apple Platform Security: Data Protection overview"
    url: "https://support.apple.com/guide/security/data-protection-overview-secf6276da8a/web"
    description: "Documents AES-256 used for on-device (local) data protection on Apple hardware"
books:
  - title: "Diagnostic and Statistical Manual of Mental Disorders, Fifth Edition, Text Revision (DSM-5-TR)"
    author: "American Psychiatric Association (2022)"
    description: "Defines autism spectrum disorder and its three severity levels, rated separately for the two core domains"
---

I don't always feel stress arriving. That sentence took me years to be able to write plainly. Most people seem to sense the needle climbing — a tightening, a warning, a moment where they think *I should step outside*. I tend to miss the climb entirely. I live closer to the extremes: deep in a conversation, an event, a meeting, a dinner with friends, fully present and fine — until I am suddenly, completely, not fine. And when that switch flips, the bill comes due slowly. It can take me one to two weeks to recover and feel like myself again.

That gap — between a stress level I can't perceive and a cost I can't avoid — is the entire reason I spent the last year building an iOS app called **Linism**.

## The signal I couldn't feel

What I was describing to myself, before I had the vocabulary for it, is a problem of *interoception*: the sense of one's own internal bodily state. The long recovery afterward has a name too — researchers studying it call it **autistic burnout**, a state of profound exhaustion and reduced function that can follow sustained overload and can take weeks, sometimes far longer, to lift.

If I can't reliably *feel* the signal, I reasoned, maybe I can *measure* it. There is a real research literature here. Heart rate and, in particular, heart rate variability (HRV) are well-established physiological correlates of stress and autonomic arousal, and modern wearables put those signals on your wrist all day long.

But I didn't want to stop at the body. The part of Linism I'm most attached to is that it also listens to the *room*. Sensory reactivity — and auditory sensitivity especially — is one of the most common and under-discussed parts of being autistic; it's even written into the diagnostic criteria. A loud pub, a ringing café, an open-plan office: for a lot of us, ambient noise isn't background, it's load. So Linism brings environmental noise into the picture alongside heart rate, HRV, and sleep, and combines them using an algorithm I implemented from published research that explicitly considers noise in the context of autistic users. I kept the method transparent on purpose. I have never claimed the number is perfect, or that it cures anything. It is a hint — an estimate of something I would otherwise not notice until it was too late.

## A tap on the wrist

The output is deliberately quiet. When your estimated stress is rising, your watch vibrates. Nobody at the table notices. You do.

And then the design hands the decision back to you. You're in a pub, you feel the tap, and *you* choose: stay or go. Take a breathing exercise, or don't. The watchOS notification lets you answer back — *I'm okay*, *I'm leaving*, *I need a moment* — which is both a coping action and a piece of feedback the app learns from.

There is a second audience for that signal: the people who love us. I built widgets for the Apple Watch face that show a small, calculated read on how I'm doing right now, next to a "social battery" score I define for myself. Without my saying a word, my partner can glance at my wrist and understand — and step in to help me leave a situation before I even realise it's too much. For someone who often can't narrate his own state in the moment, that quiet, shared display is the feature I personally rely on the most.

## Calibration, not a cure

The hardest questions I had to sit with were the ones that attacked the premise. If you give someone a constant readout of their own stress, don't you risk making them *hyper-aware* — manufacturing the very anxiety you meant to ease? What about false alarms eroding trust? And couldn't a daily feedback loop become its own source of decision fatigue?

Working through those objections is what turned Linism from a gadget into a design philosophy. My answer, in the end, is **calibration over precision, and control over automation**:

- **Thresholds are yours.** If you'd rather not hear from the app until your estimate is at 80%, you set that. The trigger behaves like a sensitivity dial, not a fixed verdict.
- **The baseline is yours.** I noticed I sit slightly below "neutral" as a default mood, where many people sit in the middle or above. So baseline mood is a parameter you can shift, instead of the app assuming everyone starts from the same place.
- **The model learns from you.** Sleep starts from standard detection, but every morning you can tell the app whether you actually feel rested, and that feedback refines its estimate of *your* sleep over time.
- **Feedback is optional.** That calibration loop is an offer, never a chore. If you ignore it forever, the app still works. No nagging, no fatigue by design.
- **You can switch it all off.** Notifications were my starting point, not my religion. If they don't fit you, disable them. The app does plenty else.

Underneath all of this is an assumption I want to state out loud: autistic people are not fragile and they are not stupid. The right posture is to hand over good tools and trust people to decide how to use them. So Linism is a *toolkit*, not a prescription — and obsessively customizable, down to colors and feel, because this community is rightly sensitive to how things look and feel, not just what they do.

## Privacy as the first design decision

Here is where I broke hardest from how most apps are built: **Linism is local-only.** Everything stays on your device, encrypted with AES-256 — the same Advanced Encryption Standard that's a U.S. federal cryptographic standard. There is no server collecting your data, no cloud "for your convenience," no telemetry. Not now, and — to be clear about my own future temptations — not later either.

This wasn't a marketing decision; it was an ethical one. The data here is intimate: your stress, your sleep, your pain, your moods, the rooms you walk into. The users who would benefit most are, in many cases, a vulnerable group. I refused to create a new attack vector aimed straight at them. The cost of that choice is real — going local means I give up analytics and the easy feedback loops other developers enjoy. So I rely on people writing to me directly, by support email, and I'm setting up a Discord so the barrier to telling me what's broken is as low as possible.

## From a stress signal to a toolkit

I started this project for myself, with the stress algorithm and the widgets. But autism is a spectrum, and once I'd built the core I couldn't stop seeing other gaps to fill. The DSM-5 frames the spectrum across three severity levels — from **Level 1 (requiring support)** through **Level 2 (requiring substantial support)** to **Level 3 (requiring very substantial support)**, where daily life is often impossible without help. I began designing for Level 1, where I live, but kept asking what the same toolkit could offer further along the spectrum.

That question produced a year's worth of features, each one a tab you can enable or ignore:

- **Routines.** Build a routine from images — brushing teeth, drinking water, walking the dog — then just tap through it; the next step appears as you finish the last. Afterward you get statistics on how long each step took. Many of us love going deep into numbers, so the data is there — but there's always a simple view, and if you don't want routines at all, you hide the whole tab.
- **Travel-time estimation.** A lot of us struggle to judge how long a trip will take — there, *and* back, *and* the time spent inside. Linism learns from your real trips and, with a simple regression on your own averages, tells you the *latest time to leave home* to make a 3pm meeting. It's executive-function support: making a good decision while overwhelmed, without having to do the arithmetic in the moment.
- **Communication and sensory tabs.** For higher-support needs, there's a communication board: tap an image — *hungry*, *tired*, *angry* — and the phone speaks it aloud. This is the logic of Augmentative and Alternative Communication (AAC), which has a solid evidence base for minimally verbal people. A companion "sensory & pain" tab lets you tap a virtual body to show *where* it hurts and *how much*, and send that, instantly, to a trusted person you've named in settings.
- **Fidget tools**, because I love them and so does the community.

By now there are more than sixty distinct views. The risk of a toolkit is that it becomes overwhelming — the opposite of what it's for. My answer is the onboarding: you (or someone supporting you) set the autism level at the start, and the app *recommends* a set of tabs to match. That initial recommendation is the one place where the app gently shapes the experience rather than leaving every door open at once.

## The part I haven't solved

So I did the engineer's job. I designed it, I built it, I tested it, I secured and hardened it, and I shipped it. Linism is out now on the [App Store](https://apps.apple.com/gb/app/linism-your-daily-companion/id6765471580), built for iPhone and Apple Watch, and it lives at [linism.app](https://linism.app). And now I'm standing in front of the problem I genuinely don't have an answer to yet: **distribution.**

I built something I believe can help, and I refuse to reach people by tracking them or buying my way into their feeds. The app is even named after my dog, **Linux** — a private, personal choice that is almost certainly *not* what someone in distress would type into a search bar. I made that trade knowingly. Getting a quiet, privacy-first tool into the hands of the people who'd benefit from it, without compromising the values that make it worth using, is the next thing I have to learn. I don't know the answer. This is, honestly, where I am.

## A note from the dark

I built all of this *after work* — moonlighting, I think is the word. Anyone who knows me knows I'm at my best when it's dark outside. Every evening, after the day's job was done, I'd start on Linism, and it was genuinely fun. It felt meaningful in a way I don't always find easily.

I'll keep working on it regardless of what happens next, because I love the project and because it gives my evenings a point. But I didn't build it only for me. I built it hoping that somewhere, someone gets a gentle tap on the wrist, decides to step outside before the switch flips, and saves themselves the week I keep losing. If even a few people find that, the dark hours were worth it.

<!-- TRANSCRIPT -->

*Below is the raw walking conversation that produced this entry — me thinking out loud and an AI acting as a deliberately critical opponent. Lightly cleaned for transcription typos only.*

**Me:** I have a blog, and we've had a few conversations on it before, but it's been a while — I think the last entry was August 2025. Today I want to make the next one. The idea is that we have a chat while I'm out with my dog, walking through the forest, and I want you to challenge my idea *and* my assumptions. Afterwards I'll publish the whole conversation: I'll show which model I used, I'll show my prompts, I'll show everything, to make it fully transparent.

**GPT-5.5:** That makes perfect sense. You want a fully transparent conversation where we challenge and explore an idea, and then the raw dialogue becomes a blog entry — prompts, responses, and assumptions all laid bare. I'm ready. What idea are we tackling today?

**Me:** I decided to write an iOS app. It's called Linism. It's about supporting people in their daily lives when they have autism spectrum disorder.

**GPT-5.5:** Got it — Linism, an iOS app to support autistic individuals day to day. That's meaningful and ambitious. Let's dig into the assumptions underneath it. How do you envision it helping, day to day?

**Me:** Let me explain where the idea comes from. What I struggle with most is that I'm very stress-sensitive, but I don't really feel when stress is rising, and I don't feel when it's at its max either. I live in extremes. I'll be in lots of conversations, at an event for business or in my private life, and I don't notice when it's too much. And when that breaking point hits, it usually takes me one to two weeks to come back.

**GPT-5.5:** So the core experience behind Linism is this difficulty sensing stress as it builds, and how it then spirals. The challenge becomes detecting that early enough to intervene before it peaks. How would the app actually track rising stress — biometrics, behaviour patterns, something else?

**Me:** I could use biometrics. There are studies that try to measure stress from HRV and heart rate. And I was thinking — wouldn't it also help to integrate environmental noise? So it doesn't only track heart rate and sleep, but also the noise in the room at that moment, and brings it all together based on research. I implemented an algorithm based on a study, and I tried to keep it completely transparent — and that research uses noise in the context of autistic users specifically. The main goal is that you get a notification on your watch when stress is rising. Ideally, you're in a pub, nobody notices, but it vibrates on your wrist — and then you can decide whether to leave the situation or stay. I also wanted my partner to understand when this is happening, so I built widgets. On my Apple Watch face they show a "social score" I define beforehand and a calculated metric for how I feel right now. Without a word, my girlfriend can look at my watch and support me in leaving a situation before I realise it's too much. This was the starting point — about twelve months ago I began reading a lot of research papers and thinking about how something like this could look.

**GPT-5.5:** Let me challenge it. What assumptions are you making about how *accurate* these measurements really are? And how do you know the feedback won't cause its own problem — hyper-awareness?

**Me:** Good point. First, I never claimed my calculations are 100% perfect, and the app won't cure or solve anything — it just hints that something might be rising. If the notification doesn't fit you, or comes too early because you'd rather get it later — say only when stress hits 80% — you can set that in the settings. The trigger sensitivity is adjustable. I also realised I sit a bit below average as a baseline mood, where most people are in the middle or higher, so I added a parameter to change that. Same with sleep: I use standard sleep detection like other apps, but every day you can tell the app whether you actually feel rested, and that feedback improves the sleep detection over time.

**GPT-5.5:** That's a thoughtful calibration loop. But could that constant feedback become overwhelming or frustrating — decision fatigue? How do you balance adaptability against that?

**Me:** The user doesn't *have* to give feedback — it's just an option. The user is always in control.

**GPT-5.5:** Right — they choose how much to engage. But what if the default thresholds don't fit some users? Isn't there a risk of false positives or negatives that damages trust in the app?

**Me:** Of course. Smartwatches aren't perfect, but they're quite good. What I do is build the stress algorithms from research papers and make them adjustable with parameters, so users can bring them close to their own lived experience. And they can give feedback when a mitigation suggestion appears — in the notification they can tap "I'm okay," "I'm leaving," or "I need a breathing exercise." It's not about perfection. It's about supporting people in the situations where they struggle.

**GPT-5.5:** So how do you handle someone ignoring the notifications, or leaning too heavily on them? How do you balance helpful nudges with autonomy?

**Me:** That matters. Autistic people aren't stupid — I give them the tools and they decide how to use them. Over the year, I realised the stress detection was just a start. I kept adding features and adjustment options — a very customizable experience, not only parameters but colors and so on, because the community is very sensitive to how things look and feel. Same for notifications: if they don't fit at all, you just disable them. Stress detection was my motivation to begin, but the app is much broader now. Notifications are only one piece.

**GPT-5.5:** One more push: how do you measure success? What tells you Linism is truly supporting people and not just becoming background noise?

**Me:** Complicated question. I went a completely different way from other apps: I'm fully local. All the data, even the feedback loop, stays on the device. I don't want to be able to read the data — not now, not in the future — and I don't want anyone else to either. I don't want to create another attack vector for a vulnerable group. So it's local-only, everything encrypted with AES-256. I rely entirely on user feedback, and I hope people will write to me at my support email. I'm also thinking about a Discord channel, so there's a much lower barrier to talking to me.

**GPT-5.5:** Keeping everything local, encrypted, and user-controlled is a bold, secure choice — it shows real respect for users' privacy and autonomy. Direct channels like a Discord could give you that feedback loop. It's unconventional, but it could build genuine trust and community.

**Me:** Right. And after that starting motivation — the stress algorithm and widgets — it occurred to me there were more features that could be useful, and not only for me. It's a spectrum. The American DSM-5 defines three levels, from Level 1 up to Level 3, where there are really severe conditions and daily life isn't possible without support. I started with features for Level 1, but maybe for the others too. For example, routines — completely customizable, created in the app, then easy to follow. You start a routine by tapping its image — tooth brushing, drinking water, walking the dog — and when you finish a step you tap the screen and it jumps to the next. Afterwards you can see statistics, how long each step took, because autistic people often go deep into numbers — but there's always a simple view, and you can disable the whole tab if you don't want it. Another feature came from my own life: a lot of people struggle to judge how long a journey takes — to the supermarket, back, and how long they'll be there. So I built a tab where you say "I'm going to the supermarket now," and it estimates how long it takes there, inside, and back. Do it a few times and it gives you a recommendation based on a regression over your averages. So if I need to be at a meeting at 3pm, it tells me the latest time to leave home. It supports you in being on time and making the right call even when you're overwhelmed. And there's much more.

**GPT-5.5:** It's becoming a comprehensive support system — routines, travel timing, stress awareness, all customizable. Do you see these features complementing each other, or could managing all the layers become overwhelming?

**Me:** That was exactly the decision I had to make. I now have more than sixty views, mostly managed through the bottom tabs. So in onboarding, the user — or the person supporting them — defines which autism level is present, and based on that the app *recommends* tabs. That part isn't something the user customizes from scratch. To give you an idea: with Level 3 you get different views — images or words like *hungry*, *angry*, *tired*, and when you tap the image, the iPhone speaks it aloud. A lot of people have exactly this problem and can use this tab to communicate. There's also a "sensory and pain difficulties" tab: you can tap a virtual body, show what hurts — tap the head of the figure — and enter how much it hurts. All of this can be communicated easily to a trusted person defined in the settings.

**GPT-5.5:** That's a thoughtful addition — a communication tool for those who experience mutism or sensory pain, linked to a trusted person, completes the support system. You're not building a standalone app; you're building an adaptive ecosystem that integrates with real-world relationships.

**Me:** Exactly. And it grew over time. I started with a few ideas, then added fidget spinners because I love them and the community does too, and after twelve months I have a toolkit. I published it in the Apple App Store, I launched the website, linism.app, and I hope people will try it or recommend it to users who might benefit. But now I'm a developer who's done his part — built it, tested it, secured it, hardened it — and I'm at the point of figuring out distribution. I'm not sure what the answer is yet. This entry was more about the motivation: why I did all this work. I did it after work — moonlighting. People who know me know I love when it's dark outside; that's my best time of day. Every evening after work I'd start on the app. It was fun, and it felt meaningful. Now I hope others profit from it too.

**GPT-5.5:** It's clear you've poured real passion into this, and using it yourself daily gives it a strong foundation. Sharing that motivation will help others connect with it — and that openness and transparency could spark a real community.

**Me:** Right. So that's the story of Linism. I also know the name probably isn't the first thing users will search for. But I loved his name so much — my dog — that I went with it anyway.

**GPT-5.5:** That's a beautiful, personal touch. Combining your dog's name with the mission makes it unique and memorable. Even if discoverability needs refining, the authenticity behind the name will resonate.

**Me:** Yeah, that's basically it. I hope people enjoy it. I'll keep working on it anyway, because I adore this project and it gives my evenings meaning — but I built it for others too. Let's see how it goes.
