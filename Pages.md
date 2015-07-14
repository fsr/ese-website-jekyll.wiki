How to do generic pages.

## Basics

When compiling the page jekyll will move everything without special formatting ([front matter][frontmatter], filename/dirname beginning with an underscore) over as-is without changing it. As such static pages can simply be placed in the root directory or any other subdirectory and be expected to show up in the same relative location after compilation.

However jekyll will track html or markdown files with [front matter][frontmatter] automatically and make references available via `site.pages` in the template engine (see also \_includes/header.html).

Markdown files that are not placed in special directories and contain a front matter will also be compiled into html and be available on the compiled page.

## Making pages

As result of the above making pages the canonical way is to write a markdown or html file with a [front matter][frontmatter] that contains at least a 'title' value, and place it in the server root or an appropriate subdirectory (see faq page or about page).
