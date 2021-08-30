Welcome to the Alan Adventure Language wiki!

# About ALAN

ALAN is a language and set of cross-platform tools for authoring and playing [Interactive Fiction] games (aka _text adventures_). The [Alan SDK]  (Software Development Kit) is free and open source, released under [Artistic License 2.0].

The philosophy behind the Alan language is to provide an IF-authoring tool which is simple to use and flexible. Although it is a programming language, its syntax is closer to prose than to classical programming languages, and anyone can quickly learn to create adventures in Alan, without needing programming experience.

Unlike other IF authoring tools, Alan doesn't ship with a built-in library; instead, it provides all the basic tools to build your own adventure world according to your needs, from the ground up. It's entirely up to the author who decides which verbs/commands to include in his/her game, and which kind of objects and actors should populate it.

Likewise, Alan doesn't impose any spoken language either. Although there are built-in presets to simplify creating adventures in English, German and Swedish, authors are by no means limited to those languages, and can build an adventure in any language that uses the roman alphabet. As a matter of fact, Alan is probably the easiest IF authoring tool to work with for western languages other than English.

# About This Wiki

The ALAN Wiki is dedicated to documenting the ALAN compiler and interpreter, and provide information about ALAN technical specifications, and the AMachine (the "virtual machine" in which Alan storyfiles are executed).

This Wiki _is not_ about learning to create adventures with Alan — there are other projects for that purpose, like the [Alan Docs] and [Alan by Examples] repositories.

In the collaborative spirit of the ALAN-IF community, this Wiki is open to anyone's contributions; so feel free to edit the existing contents and add new pages. All contents submitted to this Wiki are released into the public domain via the [CC0 1.0 Universal] dedication.

For more info, see the [Contributing] and [License] pages.

If you have any questions, please [open an issue] or contact the Alan community via email on the [Alan Yahoo Group].

# Useful External Links

- [www.AlanIF.se][Alan] — the Alan website.
- [Alan Google Group] — for community help, announcements and discussions.
- [Alan source code] — Alan source code repository on GitHub.
- [Alan IF Development team] — GitHub profile and public projects.
- [Alan Features Wish-list] — at ALAN Discussions.

## Documentation and Tutorials

- [Alan Docs] — source repository of the Alan documentation (AsciiDoc) on GitHub.
- [Alan Docs website] — official Alan documentation website, where you can read and download various documents:
    + _[The Alan Manual]_ — on-line version of the latest _ALAN Adventure Language Reference Manual_.
    + _[Alan Cookbook v2]_ — by [Anssi Räisänen].
    + _[The Alan Beginner's Guide]_ — by Michael Arnaud (2006). [Tutorial source files available](https://github.com/alan-if/alan-docs/tree/master/alanguide/alanguide-code).
    + _[Alan IDE Reference Guide]_ — by Robert DeFord (2018).
    + _[Alan Conversion Guide from v2 to v3]_ — by [Thomas Nilefalk].

## Code Examples

- [Alan by Examples] — community driven collection of examples to learn Alan.
- [Samples & examples for Alan v3] — on Alan website.

## Libraries

- [Alan Standard Library 2] (2016–) — by [Anssi Räisänen], GitHub repository.
- [Alan Standard Library 1] (2010–2011) — by [Anssi Räisänen], at [Alan Goodies], for compiling legacy Alan3 adventures.
- [Alan Library v0.6.2]  (2001–2007) — an earlier (but still working) library, for compiling legacy Alan3 adventures.
- [Alan Italian] — Italian port of the Alan StdLib, by [Tristano Ajmone].
- [Alan Spanish] — the pALANte library, by Bruce Humphrey and Marcos Donnantuoni.

## Internationalization

- [Alan i18n] — GitHub repository.

The goal of the __ALAN Internationalization Project__ is to provide multi-language translations of a basic ALAN IF library to begin creating text adventures in different languages, and provide reference implementations to add support for new locales.

## Editors

- [AlanIDE] — a complete Alan Integrated Development Environment, built in Java/Eclipse by Alan developer [Thomas Nilefalk]. For more info, see:
    + [AlanIDE info page].
    + _[Alan IDE Reference Guide]_ — by Robert DeFord (2018), PDF document.
    + [AlanIDE sources] — JAVA source files, on GitHub.
- [Sublime Alan IF] — Alan 3 package for [Sublime Text 4]  (usable Alpha).

## Miscellanea

- [Alan Goodies] — a collection of assorted assets for Alan.
- [Alan Repository Template] — A boilerplate for quickly creating Alan repositories with the right settings.
- [Alan Bugs Testbed] — collaborative project to report and test Alan bugs.

<!-----------------------------------------------------------------------------
                               REFERENCE LINKS
------------------------------------------------------------------------------>

[open an issue]: https://github.com/alan-if/alan/issues/new "Click to open an issue"

[CC0 1.0 Universal]: https://creativecommons.org/publicdomain/zero/1.0/ "Learn more about Creative Commons 0"

<!-- ALAN -->

[Alan]: https://www.alanif.se/ "Visit the Alan website"
[Alan IF]: https://www.alanif.se/ "Visit the Alan website"
[Alan Google Group]: https://groups.google.com/g/alan-if "Visit the Alan-IF group on Google"
[Alan source code]: https://github.com/alan-if/alan/ "Visit the Alan source repository on GitHub"
[Alan SDK]: https://www.alanif.se/download-alan-v3/development-kits "Go to the Alan SDK section of the Alan website"
[Alan Features Wish-list]: https://github.com/alan-if/alan/discussions/categories/ideas-wishes "ALAN Repository: Discussions » Ideas & Wishes"

[Artistic License 2.0]: https://opensource.org/licenses/Artistic-2.0 "View the full text of the Artistic License 2.0"

<!-- AlanIDE -->

[AlanIDE]: https://www.alanif.se/download-alan-v3/alanide "Go to the AlanIDE download page on Alan website"
[AlanIDE info page]: https://www.alanif.se/information/alanide/alanide-intro "View the AlanIDE information page on Alan website"
[AlanIDE sources]: https://github.com/thoni56/alanide "Visit the AlanIDE source repository on GitHub"

<!-- Alan libraries -->

[Alan Standard Library 1]: https://github.com/alan-if/alan-goodies/tree/master/libs/ALAN-Stdandard-Library_1.00 "View the ALAN Standard Library v1.00  at the Alan Goodies repository"
[Alan Standard Library 2]: https://github.com/AnssiR66/AlanStdLib/ "Visit the official repository of the Alan Standard Library on GitHub"
[Alan i18n]: https://github.com/alan-if/alan-i18n "Visit the ALAN Internationalization Project on GitHub"
[Alan Italian]: https://github.com/tajmone/Alan3-Italian "Visit the Alan Italian project on GitHub"
[Alan Library v0.6.2]: https://github.com/alan-if/alan-goodies/tree/master/libs "View Alan Lib v0.6.2 at the 'Alan Goodies' project"
[Alan Spanish]: https://github.com/alan-if/alan-i18n/tree/main/alan_es "View the pALANte library at Alani18n"

<!-- misc Alan projects -->

[Alan Bugs Testbed]: https://github.com/alan-if/alan-bugs-testbed "Visit the Alan Bugs Testbed project on GitHub"
[Alan Goodies]: https://github.com/alan-if/alan-goodies "Visit the Alan Goodies project on GitHub"
[Alan Repository Template]: https://github.com/alan-if/alan-repository-template "Visit the Alan Repository Template on GitHub"
[Sublime Alan IF]: https://github.com/tajmone/sublime-alan-if "Visit the Sublime Alan IF project on GitHub"

<!-- Alan docs & tutorials -->

[Alan Docs]: https://github.com/alan-if/alan-docs "Visit the Alan Docs project on GitHub"
[Alan Docs website]: https://git.io/alan-docs "Visit the Alan Docs website"

[The Alan Manual]: https://alan-if.github.io/alan-docs/manual-beta/manual.html "The Alan Manual, on-line edition"
[The Alan Beginner's Guide]: https://alan-if.github.io/alan-docs/alanguide/alanguide.html "The Alan Beginner's Guide (HTML edition)"
[Alan Conversion Guide from v2 to v3]: https://alan-if.github.io/alan-docs/conversion/conversion.html "The Alan Conversion Guide (HTML edition)"
[Alan Cookbook v2]: https://alan-if.github.io/alan-docs/alancookbook/alancookbookv2.pdf "Get the 'Alan Cookbook' (PDF format)"
[Alan IDE Reference Guide]: https://alan-if.github.io/alan-docs/ideguide/ideguide.pdf "Get the 'Alan IDE Reference Guide' (PDF format)"

[Samples & examples for Alan v3]: https://www.alanif.se/information/samples
[Alan by Examples]: https://github.com/alan-if/alan-by-examples "Visit the Alan by Examples project"

<!-- 3rd party tools & services -->

[Sublime Text 4]: https://www.sublimetext.com "Visit Sublime Text website"
[Travis CI]: https://travis-ci.com/ "Visit Travis CI website"

<!-- Wikipedia -->

[Interactive Fiction]: https://en.wikipedia.org/wiki/Interactive_fiction "See Wikipedia page on Interactive Fiction"

<!-- Wiki Pages -->

[Contributing]: ./Contributing "Go to the 'Contributing' page"
[License]: ./License "Go to the 'License' page"

<!-- people and organizations -->

[Alan IF Development team]: https://github.com/alan-if "Visit the Alan Interactive Fiction Development team organization on GitHub"

[Anssi Räisänen]: https://github.com/AnssiR66 "View Anssi Räisänen's GitHub profile"
[Tristano Ajmone]: https://github.com/tajmone "View Tristano Ajmone's GitHub profile"
[Thomas Nilefalk]: https://github.com/thoni56 "View Thomas Nilefalk's GitHub profile"

<!-- EOF -->
