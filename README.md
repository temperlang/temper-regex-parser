# Temper Regex Parser

A regular expression parser for the Temper programming language that converts regex pattern strings into `std/regex` AST nodes.

## Overview

This library parses regex pattern syntax and builds structured `RegexNode` objects that can be compiled into executable `Regex` instances. It extends the standard regex syntax with additional features like named captures and pattern slots, and it can write nodes back out as pattern text. It also parses [I-Regexp](https://www.rfc-editor.org/rfc/rfc9485) (RFC 9485), the interoperable regex dialect that JSONPath's `match()` and `search()` use, and [RE2](https://github.com/google/re2/wiki/Syntax)'s syntax, which CEL's `matches()` uses.

## Features

### Standard Regex Syntax
- **Character classes**: `[abc]`, `[^xyz]`, `[a-z]`, and shorthands inside them, including negated ones, as in `[a\d]` or `[^\S\n]`
- **Shorthands**: `\d` (digit), `\s` (space), `\w` (word character), and their negations `\D`, `\S`, `\W`. All three are ASCII only.
- **Escape sequences**:
  - `\n`, `\r`, `\t`, `\f`, `\v`, `\a` (bell), `\e` (escape), `\0` (null)
  - `\cX` (control character, as in `\cJ` for newline)
  - `\xNN`, `\uXXXX`, and `\u{X...}` (1 to 6 hex digits). A code point above U+FFFF can also be written as a `\uXXXX\uXXXX` surrogate pair.
  - `\` before any ASCII punctuation or a space matches that character
  - `\b` inside a character class is backspace
- **Repetition**: `*`, `+`, `?`, `{n}`, `{n,}`, `{n,m}`, each optionally followed by `?` to match as few as possible
- **Alternation**: `|`
- **Anchors**: `^` or `\A` (start), `$` or `\z` (end), `\b` (word boundary)
- **Special**: `.` (any character except newline), `()` (grouping)

### Extended Syntax
- **Named captures**: `(?name=pattern)` - capture groups with names, which must be an ASCII letter followed by ASCII letters or digits, and unique within the pattern. Spaces are allowed around the name, as in `(? name = pattern)`.
- **Non-capturing groups**: `(?:pattern)` - group without capturing
- **Pattern slots**: `(?$name)` - reference pre-defined patterns
- **Case-insensitive groups**: `(?i:pattern)` - match ASCII letters in either case
- **Extended groups**: `(?x:pattern)` - ignore whitespace and `#` comments, outside of character classes. Flags combine, as in `(?ix:...)`.
- **Comments**: `(?#text)` - ignored

### Edge Case Handling
- Empty character classes `[]` and `[^]`
- Leading/trailing dashes in character classes
- Escaped special characters
- Unicode support
- Error messages with the position of the problem

### I-Regexp (RFC 9485)

`parseIRegexp` takes I-Regexp's own syntax, not the dialect above:
- Branches (`|`), groups (`(...)`, which don't capture), and the greedy quantifiers `*`, `+`, `?`, `{n}`, `{n,}`, and `{n,m}`.
- `.` matches any code point but `\n` and `\r`, including other line terminators like U+2028.
- Classes like `[a-z]` and `[^a-z]`, where `-` is literal only first or last, and `[` must be escaped.
- The escapes `\n`, `\r`, `\t`, and `\` before one of `()*+-.?[\]^{|}`. Others, like `\d` or `\$`, are errors.
- `^` and `$` are ordinary characters, and braces must be escaped unless they're a quantifier.
- `\p{...}` and `\P{...}` categories are checked, then rejected as not supported yet.
- Counts are at most 1000, a pattern's repeats may expand to at most 10,000 code points and classes, and groups may nest 100 deep, as RFC 9485's security considerations suggest. Text outside repeats doesn't count, and a class with members past ASCII, like `.`, counts as ten, since C++ backends spell those out byte by byte.

### RE2

`parseRe2` takes RE2's syntax, for a node that matches anywhere in a text, as CEL's `matches()` does. Each construct means what it does in RE2, on every backend:
- `.` matches any code point but `\n`, and `\n` too under `(?s)`.
- `^` and `\A` match at the start of the text, and `$` and `\z` only at its very end, not before a final `\n`. `\b` is an ASCII word boundary.
- Flags: `(?i)`, `(?s)`, `(?U)` (which swaps `x*` and `x*?`), and `(?m)` where no `^` or `$` follows, combined and cleared as in `(?i-s)`, alone to the end of the group or in `(?i:...)`. `(?i)` folds ASCII letters as RE2 does, so `k` also matches the Kelvin sign (U+212A) and `s` the long s (U+017F).
- Groups `(...)`, `(?:...)`, `(?P<name>...)`, and `(?<name>...)`. Names must be ASCII letters, digits, or `_`, as in Go's RE2 (C++'s also takes letters past ASCII), and may repeat. No group captures, as `matches()` needs none, except with `parseRe2Captures`, where each captures as RE2 numbers it, by its `(`, named or not, as `std/regex` captures `g1`, `g2`, and so on.
- Classes like `[a-z]` and `[^a-z]`, where `]` first and `-` first, last, or after a range are literal, with Perl classes `\d`, `\s` (`[\t\n\f\r ]`), and `\w` and their negations, all ASCII, and POSIX classes like `[[:alpha:]]` and `[[:^alpha:]]`.
- Repeats `*`, `+`, `?`, `{n}`, `{n,}`, and `{n,m}`, each optionally lazy with `?`. A brace that doesn't start one, as in `a{,3}`, or `a{01}` with its leading zero, is literal. A repeat can't directly follow another, as in `a**`, but after flags it repeats what came before them, as `a(?i)*` does.
- Escapes `\a`, `\f`, `\t`, `\n`, `\r`, `\v`, octal like `\012`, `\x41`, `\x{1F600}` (surrogates like `\x{D800}` match nothing), `\` before ASCII punctuation, and `\Q...\E` for literal text.
- Counts are at most 1000, and repeats inside repeats may make at most 1000 copies in all, as in `(a{10}){100}`, as in RE2. A pattern's repeats may expand to at most 10,000 code points and classes, counted as for I-Regexp, so every backend can compile it; RE2's own limit, on its compiled program, is far larger. Groups may nest 100 deep.

These are rejected, with a message that says so, since `std/regex` can't express them the same way on every backend:
- `^` and `$` under `(?m)`, which would match at lines; `\A` and `\z` still work there.
- `\B`, not a word boundary.
- Unicode classes like `\pL`, `\p{Greek}`, and `\P{Lu}`, until `std/regex` has them.
- `(?i)` with code points past ASCII, such as `(?i)é`, which needs Unicode case folding.
- `\C`, any byte.

RE2 itself rejects backreferences (`\1`, `(?P=name)`), lookaround (`(?=...)`, `(?<!...)`, and the like), and other Perl syntax like `(?#...)`, `(?>...)`, `(?x)`, `\Z`, `\e`, and `\cX`, and so does this.

## Installation

Add this library to your Temper project's dependencies.

## Usage

The library has four modules, so a program that uses one dialect doesn't load the others:
- `temper-regex-parser`: this library's own dialect, `format`, and `escape`.
- `temper-regex-parser/iregexp`: the I-Regexp dialect.
- `temper-regex-parser/re2`: the RE2 dialect.
- `temper-regex-parser/shared`: the errors all the dialects throw, `RegexError` and `RegexSyntaxError`, and small helpers the dialects share.

`std/regex` exports a `RegexError` of its own, so a module that uses both imports at least one of them by name, as `let { RegexSyntaxError } = import("temper-regex-parser/shared")`, rather than with `let { ... }`.

### Basic Parsing

```temper
let { parse, compile } = import("temper-regex-parser");

// Parse a pattern into a RegexNode AST
let node = parse(raw"[a-z]+\d{2,4}") orelse panic();

// Compile directly to an executable Regex
let regex = compile(raw"\d{3}-\d{4}") orelse panic();
let match = regex.find("Call 555-1234") ?? panic();
```

### Named Captures

```temper
let regex = compile(raw"(?year=\d{4})-(?month=\d{2})-(?day=\d{2})") orelse panic();
let match = regex.find("Date: 2024-12-25") ?? panic();

let year = match.groups["year"] orelse panic();
console.log(year.value);  // "2024"
```

### Pattern Slots

Define reusable pattern components:

```temper
let { parseWith, compileWith } = import("temper-regex-parser");

let digitPair = parse(raw"\d{2}") orelse panic();
let slots = new Map([new Pair("dd", digitPair)]);

// Use (?$dd) to reference the slot
let regex = compileWith(raw"(?$dd)-(?$dd)-(?$dd)", slots) orelse panic();
```

Capture names in slots count toward uniqueness, so a slot that holds a capture can only be used once in a pattern.

### I-Regexp

```temper
let { parseIRegexp, compileIRegexp } = import("temper-regex-parser/iregexp");

// JSONPath's search(): the pattern anywhere in the text.
let found = (compileIRegexp("[BR]ob") orelse panic()).found("Bob Dylan");  // true
// JSONPath's match(): the whole text, using entire from std/regex.
let node = parseIRegexp("1974-05-..") orelse panic();
let matched = new Regex(entire(node)).found("1974-05-27");  // true
let offset = parseIRegexp("a{2,1}") catch (e) { e.offset };  // 1
```

### RE2

```temper
let { compileRe2 } = import("temper-regex-parser/re2");

// CEL's matches(): the pattern anywhere in the text.
let found = (compileRe2(raw"(?i)^id:\d+$") orelse panic()).found("ID:42");  // true
let message = do { compileRe2(raw"(?m)^a"); "ok" } catch (e) { e.message };
// "at position 4: '^' in multi-line mode (?m) is not supported; use \A for the start of the text"
```

### Formatting and Escaping

```temper
let { escape, format } = import("temper-regex-parser");

let text = format(parse(raw"\A\d+\z") orelse panic()) ?? panic();  // "^\d+$"
let literal = escape("1+1=2?");  // "1\+1=2\?"
```

## API Reference

### Functions

#### `parse(src: String): RegexNode throws RegexSyntaxError`
Parse a regex pattern string into a RegexNode AST. Throws a `RegexSyntaxError` if it doesn't parse.

#### `compile(src: String): Regex throws RegexSyntaxError`
Parse and compile a regex pattern string into an executable Regex. Throws a `RegexSyntaxError` if it doesn't parse, or at position 0 if `std/regex` can't run it the same way on every backend, as for some captures in repeats; its `cause` is `std/regex`'s error, which says why.

#### `parseWith(src: String, slots: Mapped<String, RegexNode>): RegexNode throws RegexSyntaxError`
Parse a pattern with pre-defined pattern slots. Throws a `RegexSyntaxError` if it doesn't parse.

#### `compileWith(src: String, slots: Mapped<String, RegexNode>): Regex throws RegexSyntaxError`
Parse and compile a pattern with pre-defined pattern slots. Throws a `RegexSyntaxError` as `compile` does.

#### `parseIRegexp(src: String): RegexNode throws RegexSyntaxError`
In `temper-regex-parser/iregexp`. Parse an I-Regexp into a node that matches it anywhere in a text. Throws a `RegexSyntaxError` if it isn't one. Wrap it in `std/regex`'s `entire` to match a whole text. Its groups don't capture, so `new Regex(node)` compiles it, and can't fail.

#### `compileIRegexp(src: String): Regex throws RegexSyntaxError`
In `temper-regex-parser/iregexp`. Parse and compile an I-Regexp, which matches anywhere in a text. Throws a `RegexSyntaxError` if it isn't one.

#### `parseRe2(src: String): RegexNode throws RegexSyntaxError`
In `temper-regex-parser/re2`. Parse an RE2 pattern into a node that matches it anywhere in a text. Throws a `RegexSyntaxError` if it isn't RE2 or uses what this dialect rejects. Its groups don't capture, so `new Regex(node)` compiles it, and can't fail.

#### `parseRe2Captures(src: String): RegexNode throws RegexSyntaxError`
In `temper-regex-parser/re2`. As `parseRe2`, but each group captures, as `g1`, `g2`, and so on, numbered by its `(` as RE2 numbers groups, named or not, for functions that need captures, as CEL's `regex.extract`. Compile it with `compiled()`, which throws for captures in repeats that `std/regex` can't run the same way on every backend.

#### `compileRe2Captures(src: String): Regex throws RegexSyntaxError`
In `temper-regex-parser/re2`. Parse with `parseRe2Captures` and compile. Throws a `RegexSyntaxError` as `parseRe2` does, or at position 0, with `std/regex`'s reason, for captures it can't run the same way on every backend.

#### `compileRe2(src: String): Regex throws RegexSyntaxError`
In `temper-regex-parser/re2`. Parse and compile an RE2 pattern, which matches anywhere in a text. Throws a `RegexSyntaxError` as `parseRe2` does.

#### `RegexSyntaxError`
Where and why a pattern doesn't parse, in any dialect: the `offset` of the problem, counting code points, and a `message` that gives both, as `at position 2: unexpected ')'; unmatched closing parenthesis`. It's under `RegexError`, the root of this library's errors. Both are in `temper-regex-parser/shared`.

#### `format(node: RegexNode): String?`
Writes a node as pattern text that parses back to an equivalent node, such as `^\d+$`. Case-insensitive groups come out expanded, as in `[aA]`. Null for nodes that don't come from `std/regex`, such as a `Special` defined elsewhere, and for invalid code points.

#### `escape(text: String): String`
Escapes text so it matches literally when put in a pattern, outside of a `(?x:...)` group.

### Parsed Trees

The parser simplifies as it goes, so a tree may not mirror the pattern's syntax:
- A class with a single character or shorthand is that node itself, so `a[b]c` parses to the same `CodePoints("abc")` as `abc`.
- A group or slot that isn't repeated merges into a surrounding node of the same kind, so `a(?:b.)c` is one `Sequence` of `ab`, `.`, and `c`, and `(?:a|b)|c` is one `Or` of three items.
- `(?i:...)` is expanded into classes, so `(?i:ab)` is the same tree as `[aA][bB]`.
- Negated shorthands in a class become an `Or` (`[a\D]`) or an explicit set of code points (`[^\S\n]`), since `std/regex` code sets can't hold them.

## Error Handling

The parsing functions throw a `RegexSyntaxError` at the first error, which says where and why:

```temper
let { parse } = import("temper-regex-parser");

let node = parse(raw"[unclosed") catch (e) {
  console.log(e.message);  // "at position 9: missing closing ']'"
  null
};
```

Earlier versions bubbled (`throws Bubble`) and had `parseError` and `parseIRegexpError` to say why; a caught `RegexSyntaxError` says so now, from the one parse.

## Testing

The tests are in `tests/`, a module of their own that imports the library. Run them on Temper's interpreter, or on any backend:

```bash
temper test
temper test -b cpp -b csharp -b java -b js -b lua -b py -b rust
```

Tests cover:
- Character class edge cases
- Escape sequence handling
- Group and capture syntax
- Flag groups and comments
- Repetition operators
- Parser error cases and messages
- Unicode handling
- Formatting and escaping
- I-Regexp syntax, errors, and matching
- RE2 syntax, flags, classes, errors, and matching, with cel-spec's conformance cases for `matches()`

## Known Limitations

- Lookahead, lookbehind, backreferences, `\B`, and Unicode property escapes like `\p{L}` are not supported.
- Only the `i` and `x` inline flags are supported, and only in the group form `(?i:...)`. `(?i)` on its own is not.
- `(?<name>...)` and Python-style `(?P...)` groups are rejected in favor of `(?name=...)`.
- Case-insensitive matching and the shorthands only cover ASCII.
- I-Regexp's `\p{...}` and `\P{...}` are rejected until `std/regex` has Unicode categories, as are RE2's.
- RE2's `$` and `\z` before a final `\n`, and its `\b` next to code points past ASCII, need `std/regex`'s consistency fixes: before them, `$` also matches before a final `\n` on Python, Java, and C#, and `\b` is Unicode on C# and Rust.
- Matching follows each backend's `std/regex`, which still differs in places: a whole-text match through `entire` also matches before a final `\n` on Python, Java, and C#; on C#, `.` can match half of a code point past U+FFFF, and a range from `-` like `[\--/]` fails; and on Lua, patterns that can match empty often fail, and patterns of about 200 states don't compile.

## Development

Built with Temper's current compiler (the Rust one, from temperlang/temper), for now its error-custom-kinds branch, whose declared errors this library throws, and compiled to multiple target languages. The parser uses recursive descent and stops at the first error.
