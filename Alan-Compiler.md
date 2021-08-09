
Info and technical details about the ALAN compiler.

-----

**Table of Contents**

<!-- MarkdownTOC autolink="true" bracket="round" autoanchor="false" lowercase="only_ascii" uri_encoding="true" levels="1,2,3" -->

- [Introduction](#introduction)
    - [WinAlan: GUI Compiler](#winalan-gui-compiler)
    - [Alan CLI Compiler](#alan-cli-compiler)
- [Compiler Source Code](#compiler-source-code)
    - [Parser Generator](#parser-generator)

<!-- /MarkdownTOC -->

-----

# Introduction

The ALAN compiler is found in the [Alan SDK] (Software Development Kit) along with the ARun interpreter, the _ALAN Manual_ and some examples.

There are two versions of the compiler, one being a command-line tool only, the other providing a GUI (Graphical User Interface).
The former is available for all OSs, whereas the latter is only available for Windows.

| SDK version             | Windows       | Linux   | MacOSX  | setup method |
| :---------------------- | :-----------: | :-----: | :-----: | :----------- |
| Alan SDK (command line) | `alan.exe`    | `alan`  | `alan`  | stand-alone  |
| Alan SDK (GUI)          | `winalan.exe` | &cross; | &cross; | installer    |

## WinAlan: GUI Compiler

When launched, the GUI version of the compiler provides the user with a file selection dialog:

![Screenshot: WinAlan file selector][sshot WinAlan FSelector]

then, after attempting to compile the source adventure, WinAlan displays a compiler report:

![Screenshot: WinAlan compiler report][sshot WinAlan Report]

## Alan CLI Compiler

The command line (CLI) version is more flexible, allows full control over compiler options, can be used in toolchain scripts, and can be integrated with third party editors (e.g. the AlanIDE).

For more info on how to use the command line compiler, see _[The ALAN Manual]_:

- [§A.1. _Compiling_]
- [§A.2. _Compiler Switches_]

# Compiler Source Code

The sources of the ALAN compiler can be found in the [`compiler/`][/compiler/] folder of the [ALAN IF source repository] on GitHub.

## Parser Generator

The ALAN compiler was built with the aid of [ToolMaker], a proprietary toolset to generate compilers created by [Thomas Nilefalk] and his colleagues during the '90s.

Although resorting to [ToolMaker] isn't required unless the ALAN grammar needs to be changed, its sources have been made available in case necessity arises:

- https://github.com/thoni56/ToolMaker

ToolMaker includes ParserMaker, a parser generator for [LALR]-grammars, which is used for generating the ALAN parser.

<!-----------------------------------------------------------------------------
                               REFERENCE LINKS
------------------------------------------------------------------------------>

[Alan SDK]: https://www.alanif.se/download-alan-v3/development-kits "ALAN SDK page at www.alanif.se"

[ToolMaker]: https://github.com/thoni56/ToolMaker "ToolMaker repository on GitHub"
[LALR]: https://en.wikipedia.org/wiki/LALR_parser "Wikipedia » LALR parser"

<!-- sources -->

[ALAN IF source repository]: https://github.com/alan-if/alan "ALAN IF source repository at GitHub"
[/compiler/]: https://github.com/alan-if/alan/tree/master/compiler/ "ALAN IF source repository » 'compiler/' folder"

<!-- docs -->

[§A.1. _Compiling_]: https://alan-if.github.io/alan-docs/manual-beta/manual.html#_compiling
[§A.2. _Compiler Switches_]: https://alan-if.github.io/alan-docs/manual-beta/manual.html#_compiler_switches
[The ALAN Manual]: https://alan-if.github.io/alan-docs/manual-beta/manual.html

<!-- images -->

[sshot WinAlan FSelector]: ./screenshot_WinAlan-file-selector.png "Screenshot: WinAlan file selector"
[sshot WinAlan Report]: ./screenshot_WinAlan-report.png "Screenshot: WinAlan compiler report"

<!-- people and organizations -->

[Thomas Nilefalk]: https://github.com/thoni56 "View Thomas Nilefalk's GitHub profile"

<!-- EOF -->
