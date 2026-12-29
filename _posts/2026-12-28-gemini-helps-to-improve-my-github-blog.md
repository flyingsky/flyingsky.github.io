---
layout: post
title: "Gemini helps to improve my github blog"
date: 2026-12-28 02:22:49 +0000
categories: home
---

AI is good at creating demo level products without any concerns. But for real products, it requires much engine effort, for example the end to end workflow setup, including spec, design, tasks breakdown, agent coding, auto review, auto verification, auto merge. In this loop you have to keep improving the whole process, for example maintain your lint rules, skills to guide AI generate the right code. Otherwise AI will generate tons of code and much detailed description in the PR, which seems so professional but it may have many problems. Now every engineer may not read its own code, too long too complex too AI smell, so the owner even doesn't know what the AI is doing here. Just believe the AI generated code is correct, because it's very complex. That reminds me someone said before, make the code too complicated to cover every details or too simple to hide any bugs. Before I reviewed every PR(pull request) or CL(change list) very carefully and provided different kinds of suggestions. Year 2025 I even reviewed more than 1k CL in Google, which surprised some managers, but I still get normal pref review rating :) Now in the new team, I gradually change my review standards, no code readability review, no detailed implementation review, only the public interface, data model and architecture. If someone provide a long PR, I even rubber stamp it, which is hated by me before. To avoid it, I may not review it and depend on other colleague's review.

The AI helps me to improve this simple blog:

1. Create blog with default template. It needs some simple metadata in every post, like layout, title, date, categories. Gemini suggests that I use the github issue with label and use the workflow to trigger the post auto creation. Once the label is en-post, create a post file in the _posts folder; if it's zh-post label put it to the chinese/_posts folder. Then close the issue automatically.
2. Fix the contact form issue. https://formspree.io/ provides a free forms. I have to register an account, then create a new project and a new form, so I can get a form endpoint with formId, not email.
4. Fix the post comment issue. Gemini suggests the github discussion. Unfortunately it requires the github login. I prefer to anonymous, but I don't want to spend more time to figure it out. Let's use it.
