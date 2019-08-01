# Contributors' Guidelines

A few guidelines for submitting contents to the __[ALAN Wiki]__.

> __WIP NOTE__ — These guidelines are still work in progress.
> [Suggestions are welcome].

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduction](#introduction)
    - [Important License Notice](#important-license-notice)
    - [Why CC0?](#why-cc0)
    - [Getting Help and Support](#getting-help-and-support)
    - [About the Guidelines](#about-the-guidelines)
- [Conventions](#conventions)
    - [Contents Format](#contents-format)
        - [Markdown](#markdown)
        - [AsciiDoc](#asciidoc)
        - [Other Markup Formats](#other-markup-formats)

<!-- /MarkdownTOC -->

-----

# Introduction

Anyone can contribute to the Wiki by adding new pages or editing existing ones, directly from the browser via the Wiki web-interface on GitHub.

## Important License Notice

By contributing contents to this Wiki, you are donating your work to the Alan community via the [CC0 1.0 Universal] public domain dedication. This means that anyone will be free to reuse your submitted text, code and assets as they please, without restrictions.

For more details on the [CC0 1.0 Universal] terms, see the __[License]__ page. For the full text of the CC0 license, see the file:

- [`COPYING`](./COPYING)

## Why CC0?

Because this is a collaboratively-edited community-documentation, and we'd like its users to be free to reuse its contents in their own projects without having to deal with licenses conflicts or complications.

## Getting Help and Support

This being a community project, feel free to ask for help if you need support with any technical problems you might be facing.

For questions and discussions, you can either:

- [open an issue] — for all matters directly concerning this Wiki and the ALAN repository.
- post on the [ALAN Yahoo Group] — for all discussion involving the ALAN community.


## About the Guidelines

The goal of these guidelines is to preserve consistency across the Wiki, in order to simplify its maintenance.

Some guidelines concerning technical issues might be stricter than others, while others are just arbitrary conventions which are open to discussion and revision.

# Conventions

## Contents Format

__Free-form plaintext documentation should be avoided in the Wiki!__ Obvious exceptions are the help output of command line tools, or excerpts from third party documentation, which can be included wrapped in a verbatim block.

Project maintainers need to be able to convert all documentation to and from the various markup formats at any stage, without having to manually format documents that don't adhere to well established standards.

### Markdown

For consistency sake, the preferred format for Wiki pages is GFM ([GitHub Flavored Markdown]), using the `.md` extension.
GFM is one of the most popular markdown flavours, and the _de facto_ standard on GitHub.

### AsciiDoc

Some Wiki pages might require advanced formatting features only available through [AsciiDoc].
If this is the case, then fine ... just create an AsciiDoc page with `.asciidoc` extension.

### Other Markup Formats

If you are more familiar with other markup syntaxes, you may use anyone of the syntaxes listed in the table below, using the indicated file extension:

|       markup       |     flavour      |  extension  |
|--------------------|------------------|-------------|
| [AsciiDoc]         | Asciidoctor Ruby | `.asciidoc` |
| [Markdown]         | GFM              | `.md`       |
| [ReStructuredText] |                  | `.rst `     |
| [Textile]          |                  | `.textile`  |

Although the above table doesn't contain all of the [lightweight markup syntaxes supported by GitHub], we've restricted the choice to the most commonly used syntaxes in order to avoid having to deal with a confusion of languages of Babylonian proportions.

The proposed file extensions are important for both consistency as well as for tasks automation by project maintainers.

<!-----------------------------------------------------------------------------
                               REFERENCE LINKS
------------------------------------------------------------------------------>

<!-- ALAN -->

[ALAN Yahoo Group]: https://groups.yahoo.com/neo/groups/alan-if/info "Visit the Alan-IF group on Yahoo"
[Alan IF Development team]: https://github.com/alan-if "Visit the Alan Interactive Fiction Development team organization on GitHub"
[ALAN Wiki]: https://github.com/alan-if/alan/wiki "Visit the ALAN Wiki on GitHub"

<!-- CC0 -->

[CC0 Badge]: https://licensebuttons.net/p/zero/1.0/88x31.png "CC0 1.0 Universal"
[CC0 Link]: https://creativecommons.org/publicdomain/zero/1.0/ "Learn more about Creative Commons 0"
[CC0 1.0 Universal]: https://creativecommons.org/publicdomain/zero/1.0/ "Learn more about Creative Commons 0"

<!-- repo xrefs -->

[open an issue]: https://github.com/alan-if/alan/issues/new  "Click to open an issue"
[Suggestions are welcome]: https://github.com/alan-if/alan/issues/new "Click to open an issue"

<!-- external references -->

[GitHub Flavored Markdown]: https://guides.github.com/features/mastering-markdown/ "Learn more about GFM"
[lightweight markup syntaxes supported by GitHub]: https://github.com/github/markup#markups "See the full list of markups supported by GitHub"

<!-- markup syntaxes -->

[AsciiDoc]: http://asciidoctor.org/ "Learn more about Asciidoctor"
[Markdown]: https://guides.github.com/features/mastering-markdown/ "Learn more about GitHub Flavored Markdown"
[ReStructuredText]: http://docutils.sourceforge.net/rst.html "Learn more about ReStructuredText"
[Textile]: https://www.promptworks.com/textile "Learn more about Textile"

<!-- Wiki Pages -->

[License]: ./License "Go to the 'License' page"

<!-- EOF -->