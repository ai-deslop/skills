# Deslopifier

Finds the claims on your CV that wouldn't survive an interview, asks what you really did, and rewrites it with only that.

## Use it once

Copy a prompt into ChatGPT, Gemini or Claude. Remove your address, phone number and email first.

**You have a finished CV.** Paste this, then your CV:

```text
Audit my CV the way a tough interviewer would.

1. Weak lines. Quote up to 8 lines I'd struggle to prove or that anyone could write, worst first. After each, give one short interview question. Flag dates or facts that clash. Don't call anything false: you can't know.
2. Questions. Ask me 5 short questions about real work I did, one thing each. Then stop.

My next message will be my answers. Reply to it with the finished CV and no more questions:
- Use only facts from my CV and my answers.
- Keep any fact I don't mention, with its numbers.
- Delete any line I can't back up or can't discuss, and don't mention it.
- Leave out bad news and personal qualities.
- Below the CV, list what I should prepare for.
```

**An AI just wrote your CV.** Paste this in the same chat:

```text
Audit the CV you wrote against what I told you before you wrote it. Only my words count as fact.

1. Additions. Quote up to 8 things in the CV that I never said, worst first. After each, give the question an interviewer would ask me about it.
2. Rewrite. Rebuild the CV from my words only. Keep every fact and number I gave, under the right job. Leave out health and family reasons, things I haven't done, skills lists and personal qualities.
3. Questions. Ask me 3 short questions about real work I did. When I answer, add those facts to the CV and nothing else.
```

## Keep it as a skill

See [how to install](../../README.md#install).

## Tested

January 1, 2027, with made-up people, one run each: both prompts in ChatGPT (Free) and Gemini (Auto), and the installed skill in Gemini up to its questions.

## Limits

- It can't check whether a claim is true. Only you can.
- AI still makes mistakes. Read the final CV line by line before you send it.
