Install:
   - **jekyll** with `gem install jekyll` (requires ruby)
   - **npm** (node@v8.11.1)
   - **nvm** (optional if node-version is v8.11.1)

Run webpack once on project setup with:
   - `nvm use` (optional if node-version already is v8.11.1)
   - `npm install`
   - `./node_modules/.bin/webpack`

Navigate into the project directory and either:

   - **compile** with `bundle exec jekyll build` and open the finished page at `_site/index.html`
   - or **serve** using the ruby server with `bundle exec jekyll serve` and open in the browser on `localhost:4000`