# Learn Finnish

**Live website:** https://merswil.github.io/Learn-Finnish/

Learn Finnish is a free study website for people who want to learn Finnish, from complete beginners up to the lower intermediate level. In the European language scale (CEFR, the Common European Framework of Reference), that means roughly A1 to B1. It runs entirely in the browser, needs no account, and costs nothing.

## What the website is for

Finnish is hard to learn from a list of rules alone, because its words change their endings depending on how they are used. This website therefore teaches in a loop: you read a short rule, listen to examples with English translations, and then type your own answers, which are checked immediately. The aim is practical Finnish that you can use in a shop, at a clinic, on a bus, at work or in a conversation with a neighbour.

## What you will find

**Level check.** Twelve quick questions that show roughly where you stand and which lessons to study first. It is a practice check, not an official test.

**Lessons.** Nine topics, each with a short rule, examples, a link to search YouTube for a video, and typed exercises:

1. Verbs and their six types
2. Places and the local cases, which are the endings meaning in, out of, into, on, from and to
3. Tenses: past, perfect and pluperfect
4. Objects: the partitive (the "some or unfinished" form) against the total object (the "complete" form)
5. The passive, which says what is done without naming who does it
6. Wishes and plans, including the conditional ("would")
7. Opinions: agreeing, disagreeing and giving reasons
8. Numbers, ordinal numbers and dates
9. Spoken Finnish against standard written Finnish

**Exercises.** About 77 typed exercises plus the 12 level-check questions. Answers are checked right away. Where Finnish allows more than one correct form, the website accepts them.

**Languages.** The rules and the example translations can be shown in English, French, Russian or Arabic, so learners do not have to go through English. The menus and exercise prompts are in English.

**Listening.** Every example has a speaker button that reads the Finnish aloud. It uses the Finnish voice on your device, so it only works if your device has one installed.

**Real-life conversations.** Short dialogues for the shop, the health centre, a job interview, the bus, giving a presentation, daycare, a cleaning job, first words for beginners, and writing to a teacher.

**Writing and speaking tasks.** Five tasks with model answers that you can compare your own text with.

**20-day plan.** A day-by-day plan of about two hours of study a day, with checkboxes that remember your progress in the browser.

**Listening and reading links.** Pointers to free resources such as Yle Selkouutiset (news in easy Finnish), Yle Opi suomea, Kielibuusti, Uusi kielemme and Easy Finnish.

**Comfort features.** A left menu with its own scrollbar, a larger-text button, and automatic light or dark mode.

## Files

Everything is in one file, `index.html`, which holds the page, the styles, the lesson data and the code. There is no build step and nothing to install.

## Run it on your computer

Open `index.html` in any modern browser.

## Publish it with GitHub Pages

1. Make sure the page file is named `index.html`.
2. Upload `index.html` and this README to a public GitHub repository, for example one called `Learn-Finnish`.
3. In the repository, open Settings, then Pages, choose the `main` branch and the root folder, and save. The site appears at `https://YOUR-USERNAME.github.io/Learn-Finnish/`.

## Change the content

- Lessons are in the array `L`. Each entry has a name, a rule, examples written as `Finnish~English` separated by `|`, and exercises written as `question=answer` separated by `|`. Use `/` between several accepted answers.
- Translations are in the object `TR`, keyed by language code (`fr`, `ru`, `ar`), in the same lesson order as `L`.
- To add a language, add a code to `TR`, then add an `<option>` to the `lang` menu.
- Conversations and writing tasks are two short lists lower in the script.

## Limits

- Progress is stored only in the browser on that device. Typed answers and writing are not saved.
- The translations were not checked by native speakers, so please have them reviewed before sharing widely.
- The video links open YouTube searches, not specific videos, so check what you open.
- This is a study aid, not a replacement for a teacher or an official language test.
