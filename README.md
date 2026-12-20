# maplemesh.org

The MapleMesh website is built with Jekyll.

## Build locally

On Windows, open Ubuntu in WSL. For a new setup, use Ruby 3.3 to match the GitHub Pages workflow. If Bundler is missing, install it with `gem install bundler`.

If your WSL setup already keeps gems in `~/gems`, load that installation in the current shell.

```bash
export GEM_HOME="$HOME/gems"
export PATH="$GEM_HOME/bin:$PATH"
```

Run these commands from the repository directory.

```bash
bundle install
bundle exec jekyll build
```

If the required gems are already installed, `bundle install --local` resolves dependencies from the local gems. Jekyll writes the generated site to `_site/`.

To preview the site while editing, run `bundle exec jekyll serve` and open [http://localhost:4000](http://localhost:4000).
