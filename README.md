# Melissa Smith's blog

Personal blog of Melissa Smith, about remote work and travel, live at https://melissasmith.io/blog/. Her main website is [MelissaSmithIO/MelissaSmithIO.github.io](https://github.com/MelissaSmithIO/MelissaSmithIO.github.io), at https://melissasmith.io/.

## How it's built

A Jekyll site, which GitHub Pages builds from `main` a few minutes after each push. It appears at melissasmith.io/blog/ because melissasmith.io is the address of the account's main site, and `baseurl` in `_config.yml` is `/blog` to match.

| What | Where |
| --- | --- |
| The posts | `_posts/`, one file each, named with the date and title |
| The posts' pictures | `assets/img/` |
| Page templates | `_layouts/`, `_includes/` |
| Title, description and settings | `_config.yml` |

The plugins in `_config.yml` (jekyll-sitemap, jekyll-paginate, jemoji) are ones GitHub Pages supports. `gulpfile.js` and `package.json` came with the theme, and `_config.yml` leaves them off the site.

## Adding a post

Copy a post in `_posts/` and rename it with the new date and title, such as `2026-12-14-my-new-post.markdown`. Change the settings at its top:

    ---
    layout: post
    title: My new post
    date: 2026-12-14 09:00:00 +0000
    description: One line about the post (optional)
    img: my-picture.jpg # in assets/img/ (optional)
    tags: [remote working, business]
    ---

then write the post below them, in Markdown.

## Previewing it

You need Ruby. Install Jekyll and the plugins once:

    gem install jekyll jekyll-sitemap jekyll-paginate jemoji

then, in this folder, run `jekyll serve` and open http://127.0.0.1:4000/blog/.
