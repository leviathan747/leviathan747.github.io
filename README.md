leviathan747.github.io
======================

My home page

Building locally
----------------

This is a [Jekyll](https://jekyllrb.com/) site built with the `github-pages` gem,
which GitHub Pages also uses to build it on every push to `master`.

1. Install Ruby 3.3, the version GitHub Pages uses (pinned in `.ruby-version`),
   for example with `rbenv install`, and Bundler.
1. Install the dependencies:

   ```sh
   bundle install
   ```

1. Build the site and serve it at <http://localhost:4000>:

   ```sh
   bundle exec jekyll serve
   ```

   To build without serving, run `bundle exec jekyll build`. The output goes to
   `_site/`.
