# Learn Finnish

A free, single-page Finnish study website for learners from beginner to lower intermediate level (A1 to B1 on the European CEFR scale).

## What it contains

- **Level check**: 12 practice questions with a score. It is a practice check, not an official test.
- **Lessons**: nine topics (verbs, places, tenses, objects, passive, wishes and plans, opinions, numbers and dates, spoken Finnish). Each has a short rule, examples with translations, and typed exercises that check your answer instantly.
- **Languages**: rules and example translations in English, French, Russian and Arabic. Exercises and menus are English only.
- **Listening**: the 🔊 button reads Finnish aloud, using the Finnish voice installed on the device, if there is one.
- **Conversations**: shop, health centre, job interview, bus, presentation, daycare, cleaning work, first words, and writing to a teacher.
- **Writing and speaking tasks** with model answers.
- **20-day plan** with checkboxes that remember your progress in the browser.
- A scrollable left menu, a larger-text button, and automatic light and dark mode.

## Files

Everything is in one file, `suomi4.html`: the page, the styles, the lesson data and the code. No build step and no packages are needed.

## Run it on your computer

Open `suomi4.html` in any modern browser.

## Put it online with GitHub Pages

1. Rename `suomi4.html` to `index.html`.
2. Create a public repository on GitHub and upload `index.html` and this README. With the GitHub command-line tool (`gh`) that is: `gh repo create learn-finnish --public --source=. --push`. You can also upload through the GitHub website.
3. In the repository, open Settings, then Pages, choose the `main` branch and the root folder, and save. The site appears at `https://YOUR-USERNAME.github.io/learn-finnish/`.

## Change the content

- Lessons are in the array `L`: each entry is a name, a rule, examples written as `Finnish~English` separated by `|`, and exercises written as `question=answer` separated by `|`. Use `/` between several accepted answers.
- Translations are in the object `TR`, keyed by language code (`fr`, `ru`, `ar`), in the same lesson order as `L`.
- To add a language, add a code to `TR`, then add an `<option>` to the `lang` menu.
- Conversations and writing tasks are two short lists lower in the script.

## Limits

- Progress is stored only in the browser on that device. Typed answers and writing are not saved.
- The translations were not checked by native speakers. Please have them reviewed before sharing widely.
- Video links are YouTube searches, not specific videos, so check what you open.
