# Web Development: From CSS to Sass

When working on Website projects, CSS grows quickly and becomes unmaintanable.
The risk of unintentional changes and overwriting rules is present. Enhancing the CSS and refactoring becomes a hard job.

Imagine Bootstrap CSS: It contains more than 6000 lines and for sure it is not written in CSS only.

[Bootstrap CSS](https://maxcdn.bootstrapcdn.com/bootstrap/3.3.7/css/bootstrap.css)

So, Preprocessors are used for organizing CSS in a better manner. It helps to keep CSS files modular and maintainable. Variables, functions and more features can be used to write CSS in a higher order and then preprocessor gets processed, code is transpiled into proper CSS.

Sass is one of those preprocessors that can be used, others e.g. are Less and Stylus.
Sass is explained more in detail here.

## Sass (Syntactically Awesome Stylesheets)

http://sass-lang.com/

### Sass Syntax

Sass was originally influenced by YAML (a simple markup language). The specific thing about YAML, is that it doesn't use curly braces and nesting is done just by indentions.
The following example shows a simple Sass example, written in `.sass` syntax (the YAML syntax):

Sass `.sass`

    .box
        border: 1px solid #999;
        border-radius: 1em;

    .title
        font-size: 2em;
        color: green;

Compiles to `.css:`

    .box {
      border: 1px solid #999;
      border-radius: 1em;
    }

    .title {
      font-size: 2em;
      color: green;
    }

One objection behind that syntax is, that it is different to CSS.
So, in Sass Version 3.0 a new syntax was introduced which was aligned to the syntax of CSS. It was 'Sassy CSS' (SCSS).
Today both syntaxes can be used to write Sass, but the 'Sassy CSS' is more used. The newer syntax also brings the advantage, that every CSS is a proper Sass file. The file extension of a CSS file only needs to be renamed to `.scss`. For people who are familar with CSS, it is easy to start with Sass using the `.scss`.

### Getting started

Sass can't be processed in browsers directly. It has to be compiled into CSS before it can be used in browsers.
Some tools for compiling `.scss` into `.css` can be used therefore:
- [SassMeister](https://www.sassmeister.com/)

  Online tool - just an easy way to get started

- Desktop 3rd party app

  More information can be found on the [Sass Homepage](http://sass-lang.com/install).

- CLI

  That's what developer would use.
  Also described on the [Sass Homepage](http://sass-lang.com/install).



## References / sources:

- Slides: Preprocessor / Sass Short Overview

  http://slides.com/mvoki/css-preprocessor

- Learn Sass In 15 Minutes

  https://tutorialzine.com/2016/01/learn-sass-in-15-minutes

- 10 Sass (SCSS) mixins you should be using in your projects

  https://engageinteractive.co.uk/blog/top-10-scss-mixins

  _Some examples, where Sass becomes handy_


- Sass vs. SCSS: which syntax is better?

  http://thesassway.com/editorial/sass-vs-scss-which-syntax-is-better
