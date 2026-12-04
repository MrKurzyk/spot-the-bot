# Spot the Bot

A school-safe AI pair-programming lab and content authenticity trainer for ages 11 to 16 (Year 7, Year 8, Year 9 and GCSE), built around England's draft computing curriculum (consultation published 30 November 2026).

It opens on **Real or fake?**, where pupils judge posts, emails, articles, images and data claims and pick the clues they would use to check them. In **Code with AI**, pupils ask an "AI" for code, then have to prove it works before they keep it: predict what it does, spot the line that's wrong or trace it, test it and fix it.

Each year group has 21 to 23 Real or fake items (at least 5 of each answer type), 20 coding tasks, 20 Explain it, bot items and 3 Train the Bot missions. Coding tasks always appear in a fixed order. Real or fake items are shuffled into each pupil's own order by default, which stays the same on their device; teachers can switch this off.

**Use it at [spotthebot.co.uk](https://spotthebot.co.uk).**

> Prototype. Review with your school's data protection officer before using it with pupils.

## Sections

- **Real or fake?** (home page): judge posts, emails, articles, images and data claims.
- **Code with AI**: prompt the bot, then prove whether its code works. The bot is sometimes right (about 25% of tasks in Y7, 30% in Y8, 35% in Y9, 40% at GCSE; Y7's first 3 tasks always have a mistake), so pupils commit to a verdict before the tests run. A vague prompt always gets a guessed, wrong version.
- **Explain it, bot**: the bot explains a short program; pupils mark each claim true or false and can run the code to check.
- **Train the Bot**: pupils train a simple AI, then discover biased training data, confident-but-wrong answers and (GCSE) overfitting. It steps up by year: picture cards of made-up creatures (Y7) and message cards (Y8), where the bot copies the card that looks most like it; an easy chart with word axes and ready-made photo cards (Y9, wolf or dog); and the full chart with free placement and a k slider (GCSE). Runs entirely in the browser.
- **Exam practice** (GCSE): timed on-screen papers with the AI switched off. Each paper picks 4 questions at random from a bank of 43 debug and write questions, marked by hidden tests.
- **Accessibility** (the person-in-a-circle button, top right): **Bigger text** (the whole page at about 1.3 times the size) and **Dyslexia-friendly** (the OpenDyslexic font, more spacing, softer colours). Each pupil's choice is kept on their device.

## Code with AI stages

| Year group | Focus | Stages |
| --- | --- | --- |
| Year 7 | print, variables, input, one if/else | Ask → Predict (multiple choice) → Spot the line → Test & fix → Quick reflection |
| Year 8 | simple for loops, running totals | Ask → Predict → Trace table (or Spot the line) → Test & fix → Quick reflection |
| Year 9 | first short functions | Ask → Predict → Write your own tests (normal, boundary, invalid) → Test & fix → Quick reflection |
| GCSE | searching, sorting, 2D lists | As Year 9, plus timed on-screen exam practice with the AI switched off |

- The prompt matters: each task has one key detail (such as the rule or the password). If the pupil's prompt leaves it out, the bot guesses that part wrongly, the pupil is told their prompt left a gap, and they can improve it and ask again.
- Say the language: if the prompt doesn't mention Python, the bot answers in another language, with a note explaining why, and the pupil must add Python to their prompt to carry on. The language is picked at random (never the same one twice in a row) from JavaScript, OCR Exam Reference Language, pseudocode, C, C++, C#, Java, Visual Basic, Ruby and PHP. A pupil who names one of these gets that one. The other languages are for reading only: they aren't run. Every task brief says to use Python, and "Says to use the correct language" is on every task's checklist.
- The task brief stays on screen at every step, so pupils can check what was asked while they test and fix.
- Year 7: the bot also takes the prompt literally. It copies the pupil's messages, numbers, rules, number of lines and which letter, so "say hello on 3 lines" gets `print("Hello")` three times, and "if they are over 15" gets `age > 15`. Text in "quotes" is copied exactly. Only details the brief specifies are read this way. If the wording describes exactly what the task needs, the usual "bot is right" chance still applies.
- Pictures in Real or fake? are placeholders for now and are labelled as such.
- The code editor's margin shows which lines the bot wrote (violet) and which the pupil wrote or changed (coral).
- "Copy my work" produces an anonymous summary (prompt, the AI's draft, final code, reflections) for the school's usual homework system.
- Settings link: open the page with `#teacher` on the end of the address to build a link with your settings (how often the bot is right, shuffled Real or fake order, exam length, and which year group and section to open in). Share that link with the class: every computer that opens it picks up those settings. You can also add the ending by hand, e.g. `https://spotthebot.co.uk/#lab?bot=never&shuffle=0&exam=45&year=y9`. The teacher page is at [spotthebot.co.uk/#teacher](https://spotthebot.co.uk/#teacher).

## Running it

The live copy is at [spotthebot.co.uk](https://spotthebot.co.uk), served by GitHub Pages from the `main` branch of this repo. The `CNAME` file holds the domain, so keep it.

It is a single file, `index.html`, with no build step and no server code. To host your own copy, put it on any web space the school controls, or open it directly in a browser.

Python runs in the page using [Skulpt](https://skulpt.org/), loaded from `cdn.jsdelivr.net`. That host must be reachable on the school network.

## Privacy

- No accounts, no names, no cookies, no analytics, no adverts.
- Progress is saved only in the pupil's own browser (localStorage) and can be deleted from the Privacy page.
- The AI's code comes from examples built into the page. No AI service is contacted and prompts are never sent anywhere.
- Prompts are still screened on the device for emails, phone numbers, postcodes and personal phrases, to build safe habits.
- DM Sans and Archivo Black are embedded in the file. The outside requests are the Skulpt download from jsDelivr and, only if a pupil switches on Dyslexia-friendly, the OpenDyslexic font from cdnjs.cloudflare.com. Both hosts see the device's IP address but no pupil content. If the font can't be downloaded, Verdana is used instead.

## Licences

The fonts embedded in `index.html` (DM Sans and Archivo Black) are licensed under the SIL Open Font License 1.1; see `licenses/`.
