<p align="center">
  <img src="favicon.png" alt="Lots of Mary" width="96" height="96">
</p>

<h1 align="center">Lots of Mary</h1>

<p align="center">
  An online oracle based on the <em>Gospel of the Lots of Mary</em> &mdash; a fifth- or sixth-century Coptic divination book with 37 traditional answers.
</p>

<p align="center">
  <a href="https://radius.center/lots-of-mary/lots-of-mary.html">Live oracle</a> &middot;
  <a href="https://radius.center/lots-of-mary/help.html">Help &amp; background</a>
</p>

---

## About

**Lots of Mary** is a small web app built on a real ancient book. The *Gospel of the Lots of Mary* is a miniature parchment codex, written in Coptic and dating to roughly the 5th&ndash;6th century CE, now held by the Harvard Art Museums. It is not a narrative gospel but a collection of 37 short oracles &mdash; answers meant to be consulted, not read through.

You bring a question; the app draws one of the book's lots at random for you to read and reflect on.

## Features

- **37 traditional answers** translated from the Coptic codex
- **Light and dark mode**, remembered between visits
- **Fully responsive** layout with enlarged, touch-friendly controls on phones
- **No dependencies** &mdash; the app is a single static HTML file; no build step, no framework
- **Complete help page** with usage instructions, the book's history, and the full text of all 37 lots

## How to use

1. **Ask one honest question.** Frame something you actually want guidance on &mdash; a decision, a relationship, a worry &mdash; and keep it to one question.
2. **Type it in.** Enter your question in the field on the oracle page.
3. **Draw your lot.** Select *Answer*; the app draws one of the 37 lots at random.
4. **Read and reflect.** The answers are general counsel, so let the wording land against your own situation.
5. **Ask again, or reset.** *Reset* clears the current consultation.

> In the book's own words: *"The one who will go forward with his whole heart will obtain what he seeks. Only do not be of two minds."*

Treat what you draw as a prompt for reflection &mdash; not a prediction, and never a substitute for medical, legal, or financial advice.

## Background

The manuscript opens: *"The Gospel of the Lots of Mary, the mother of the Lord Jesus the Christ, she to whom Gabriel the archangel brought the good news."* Its 37 answers speak to the everyday troubles of ordinary people &mdash; money, lawsuits, false friends, illness, travel, and family matters &mdash; in the voice of a counselor who is by turns reassuring and stern. God and Jesus speak in the answers; Mary is the book's patron, lending the lots her authority.

Drawing lots is an ancient practice: Proverbs says the lot settles disputes, Jonah's shipmates cast lots to find him (Jonah 1:7), and the apostles chose Matthias by lot (Acts 1:26). Late antiquity saw a boom in "sacred lots" &mdash; *sortes* &mdash; books retooled for Christian use, such as the Greek *Sortes Astrampsychi* and the medieval Latin *Sortes Sanctorum*. The Mary codex belongs to this tradition but has no question list and no arithmetic; perhaps the inquirer supplied a number and the diviner counted through the pages.

The book was little known until AnneMarie Luijendijk published a full edition and study in 2014 under the title *Forbidden Oracles?* &mdash; "forbidden" because the church officially disapproved of divination, even while small books like this one circulated among ordinary Christians. The help page includes the complete text of all 37 lots and a fuller account of the book's background.

## Project structure

| Path | Description |
| --- | --- |
| `lots-of-mary.html` | The oracle app &mdash; a self-contained HTML/CSS/JS page |
| `help.html` | Help page: usage guide, history, and the full text of all 37 lots |
| `index.html` | Redirect to `lots-of-mary.html` |
| `parchment.png` | Parchment artwork for the answer card |
| `favicon.png`, `favicon.ico` | Site icons |
| `tauri/` | Tauri desktop wrapper and build instructions |
| `DEMO.html` | Full-viewport demo that embeds the live app |
| `LICENSE` | MIT license |

## Running locally

There is nothing to install or build. Open `lots-of-mary.html` directly in a browser, or serve the folder with any static file server:

```sh
python -m http.server 8000
```

Then visit <http://localhost:8000/lots-of-mary.html>.

## Credits and license

- The 37 answer texts and the book's title are translated from the Coptic codex; background adapted from scholarly sources on the Gospel of the Lots of Mary, including AnneMarie Luijendijk's edition and study, *Forbidden Oracles? The Gospel of the Lots of Mary* (Mohr Siebeck, 2014).
- The manuscript is held by the Harvard Art Museums.
- Released under the [MIT License](LICENSE). Copyright &copy; 2024 Radius1k.
