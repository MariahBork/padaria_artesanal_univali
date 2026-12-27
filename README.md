# Artisan Bakery Website


> **Live demo:** https://mariahbork.github.io/padaria_artesanal_univali/

A six-page institutional website for an artisan bakery, built in **plain HTML** — no CSS
file, no framework. The assignment was to practise structure and navigation using only
HTML, which means working with presentational attributes and learning firsthand why
separating style from content became the norm.

## Pages

| Page | Content |
|---|---|
| `padaria_artesanal_home.html` | Logo, tagline, and the menu into the site |
| `padaria_artesanal_sobre.html` | About the bakery and its history |
| `padaria_artesanal_produtos.html` | Product catalog with photos and prices |
| `padaria_artesanal_funcionarios.html` | The team |
| `padaria_artesanal_contato.html` | Contact information and form |
| `exemplo.html` | Reference page with HTML element examples |

## What the exercise covers

**Semantic structure.** `<header>`, `<nav>`, `<main>` and `<footer>` are used to give each
page a real skeleton, even without CSS to style it.

**Navigation between pages.** Every page links to the other five with a consistent menu —
the part of the exercise that reveals why duplicated markup is a maintenance problem.

**Presentational attributes.** `bgcolor`, `text`, `align` and `<font face>` set the
appearance directly in the markup, the way it was done before CSS. The pages still render
with the intended warm bakery palette, which shows how much could be done that way — and
why separating it later mattered.

## A bug that was fixed here

The home page's menu linked to `padaria_artesanal_funcionários.html`, with an accent, while
the file is named `padaria_artesanal_funcionarios.html`, without one. The other five pages
used the correct name, so only the home page had a dead link to the team page — easy to
miss when the other links work.

## How to view

No dependencies and no build step:

```bash
git clone https://github.com/MariahBork/padaria_artesanal_univali.git
cd padaria_artesanal_univali/"Aula 1 - Atividade"
```

Open `padaria_artesanal_home.html` in the browser.

## Structure

```
Aula 1 - Atividade/
├── padaria_artesanal_home.html
├── padaria_artesanal_sobre.html
├── padaria_artesanal_produtos.html
├── padaria_artesanal_funcionarios.html
├── padaria_artesanal_contato.html
├── exemplo.html
└── *.jpg / *.webp / *.png     product photos and the logo
```

## What I would do differently

- **Move all styling to a CSS file.** The presentational attributes work, but changing
  the palette means editing every page, and there is no way to style consistently.
- **Extract the menu into one place.** Six copies of the same navigation markup is the
  clearest argument for includes or a template engine.
- **Compress the images.** The product photos are full-size files; the folder is several
  megabytes heavier than it needs to be for a page that shows them at a few hundred
  pixels wide.
- **Use `<figure>` and `<figcaption>`** for the product photos, instead of bare `<img>`
  tags.

---

**Author:** Mariah Bork · Computer Science, Univali
