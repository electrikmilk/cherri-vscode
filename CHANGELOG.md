# Change Log

All notable changes to the "cherri" extension will be documented in this file.

Check [Keep a Changelog](http://keepachangelog.com/) for recommendations on how to structure this file.

## 0.0.7

Updated syntaxes for Cherri v3.0.0:

- Added the `CurrentApp` constant.
- Fixed `@` variables swallowing quotes and punctuation.
- Fixed apostrophes in `#define name` opening a string.
- Fixed escaped quotes (`\'`) ending raw text strings.
- Fixed `//` inside a block comment hiding the end of the comment.

## 0.0.6

Updated syntaxes for Cherri v2.4.0:

- Added `#ref` and `#trigger` pragmas.
- Added `function`, `copy`, `paste`, `enum`, `app`, `outputs`, `version`, `quickactions`, `stopwith` and `!mac` keywords.
- Added action definition modifiers (`default`, `internal`, `toggleSet`, `mac`, `!mac`, version restrictions).
- Added app intent references (`#App.Intent`) and variadic parameters (`...`).
- Added raw text (single-quoted) strings and `${...}` variable values.
- Added `rawtext`, `date` and `qty` types, `true`/`false` and `Clipboard` constants, and float literals.
- Fixed the constants and types rules never matching.

## 0.0.5

Added new Cherri icon and updated syntaxes.

## [Unreleased]

- Initial release