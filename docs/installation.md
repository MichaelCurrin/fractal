# Installation
> How to configure your project to use this theme

Use this theme's layouts, includes files, SVG icons and dependencies by configuring this theme for your project. No forking needed.


## Install gems

The approach here works on GH Pages through the _Remote Theme_ plugin.

### Add to Gemfile

Set up your gems:

- `Gemfile` for Jekyll 4 and GH Actions.
    ```ruby
    source "https://rubygems.org"

    gem "jekyll", "~> 4.2"
    gem "webrick", "~> 1.7"

    gem "fractal", "~> 5", git: "https://github.com/MichaelCurrin/fractal"
    ```

e.g. [Gemfile](https://github.com/MichaelCurrin/dev-cheatsheets/blob/master/Gemfile) in Dev Cheatsheets.

When there is a new release of this theme which you want to use locally, run:

```sh
bundle update fractal
```

### Fix the `google-protobuf` load error

Ruby 3.4 no longer includes `google-protobuf` as a default gem. Fractal declares it as a dependency so Bundler installs it, but Jekyll may try to load the gem using its package name (`google-protobuf`). The gem’s Ruby entry point is `google/protobuf`, so the build can still **fail** even when `bundle list` shows it installed.

How to fix it:

1. In the site repository, add `lib/google-protobuf.rb`:
    ```ruby
    require "google/protobuf"
    ```
1. Ensure `lib/` is on Ruby’s load path when running Jekyll. For example:
    ```sh
    RUBYLIB="./lib${RUBYLIB:+:$RUBYLIB}" bundle exec jekyll build
    ```
    Or in `Makefile`:
    ```makefile
    export RUBYLIB := ./lib$(if $(RUBYLIB),:$(RUBYLIB))
    ```

### Install with Bundler

Then install project dependencies with Bundler:

```sh
$ bundle install
```


## Set up config files

This Dev Cheatsheets project is my Jekyll site that uses this theme and is a great example of how to setup your site.

- [![MichaelCurrin - dev-cheatsheets](https://img.shields.io/static/v1?label=MichaelCurrin&message=dev-cheatsheets&color=blue&logo=github)](https://github.com/MichaelCurrin/dev-cheatsheets)

Copy these files to your project and then adapt them as needed.

- [.gitignore](https://github.com/MichaelCurrin/dev-cheatsheets/blob/master/.gitignore)
- [\_config.yml](https://github.com/MichaelCurrin/dev-cheatsheets/blob/master/_config.yml) - Note the `Theme boilerplate` section
- [.editorconfig](https://github.com/MichaelCurrin/dev-cheatsheets/blob/master/.editorconfig) (optional)
- [Makefile](https://github.com/MichaelCurrin/dev-cheatsheets/blob/master/Makefile) (optional)

Notes on config file:

- Using Jekyll 4 and GH Actions.
    ```yaml
    theme: fractal
    ```
- Using Jekyll 3 and GH Pages - configure Remote Theme plugin and tell the theme you are using Jekyll 3.
    ```yaml
    remote_theme: MichaelCurrin/fractal
    ```
- You do **not** need to add the `plugins` key to use Remote Theme plugin. As it is already in the plugins group in `Gemfile` and GH Pages is able to pick up that gem and the theme's gems.

---

Go to the [Usage](usage.md) doc next.
