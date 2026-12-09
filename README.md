project-template
================

A Haskell library to specify Haskell project templates and generate files.

## Original motivation

The original motivation for the package was set out in a
[blog post](https://www.yesodweb.com/blog/2012/09/project-templates)
'Haskell Project Templates' by Michael Snoyman on 19 September 2012.

These were the package author's goals for the ideal templating system:

* a single file to represent a template;

* provide a Haskell library for both generating and consuming these templates;

* build on commonly-used formats as much as possible;

* allow people to provide a template is as a Git repository; and

* a simple command-line tool that takes a folder and generates a template file.

The package's original repository was at https://github.com/fpco/haskell-ide.
