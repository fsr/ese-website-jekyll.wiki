Requirements:
   - [Bundler](http://bundler.io) (requires ruby)
   - [npm/node](https://nodejs.org) (currently required node-version is v8.11.1)
   - optional: [nvm](https://github.com/creationix/nvm) (if you use more than one node-version on your machine)

Installation:
   - `git clone git@github.com:fsr/ese-website.git`: clone the repository
   - `cd ese-website`: navigate into project-directory
   - `bundle install`: installs Jekyll and other Jekyll-dependencies (see `Gemfile`)
   - `nvm use`: changes node-version to _v8.11.1_ (you can skip this step if your installed node-version already is v8.11.1) (see `.nvmrc`)
   - `npm install`: installs jquery, sass, carousel, web pack, and others (see `package.json`)
   - `./node_modules/.bin/webpack`

Development:
   - `bundle exec jekyll serve`: runs a ruby development-server watching for content- and style-changes. Point your browser to `localhost:4000`.

Building:
   - `bundle exec jekyll build`: compiles the website. You can find the finished page at `_site/index.html`