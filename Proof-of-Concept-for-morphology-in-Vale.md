# Morphology in Vale

This guide explains morphology-aware matching in Vale `substitution` and `existence` rules.

Short introduction to morphology: https://youtu.be/ettP9Ayrho8?si=36tC1ZwOt05F5S6c

## What morphology does

With `morphology: true`, Vale expands base words to inflected forms using Hunspell dictionaries.

Example:

- Rule token: `setting`
- Matches include: `setting`, `settings` (depending on dictionary rules)

For `substitution`, Vale also tries to inflect the replacement:

- `setting` -> `preference`
- `settings` -> `preferences` (if forms exist in the loaded dictionary)

## 1) Set up dictionaries

Morphology uses Hunspell pairs:

- `*.dic` (word list)
- `*.aff` (affix + inflection rules)

Each dictionary must have both files with the same base name, for example:

```text
en_US.aff
en_US.dic
```

Put dictionaries in one of these locations:

- Default: `<StylesPath>/config/dictionaries`
- Custom: any directory, then set `dicpath`

### Where to get dictionaries

- LibreOffice dictionaries: `https://github.com/LibreOffice/dictionaries`

### UTF-8 requirement

Morphology dictionary files must be UTF-8. If needed, convert both files and set:

```text
SET UTF-8
```

## 2) Enable morphology

### Existence

```yaml
extends: existence
message: Avoid '%s'.
level: warning
ignorecase: false
morphology: true
dicpath: config/dictionaries
dictionaries:
  - en_US
tokens:
  - utilize
```

For this example (with typical `en_US` forms), matches are:

- `utilize`
- `utilizes`
- `utilized`
- `utilizing`

### Substitution

```yaml
extends: substitution
message: Consider using '%s' instead of '%s'
level: warning
ignorecase: false
morphology: true
dicpath: config/dictionaries
dictionaries:
  - en_US
swap:
  utilize: use
```

For this example (with typical `en_US` forms), matches and suggestions are:

- `utilize` -> `use`
- `utilizes` -> `uses`
- `utilized` -> `used`
- `utilizing` -> `using`

## 3) What gets expanded

Current implementation expands morphology for:

- Plain terms: `setting`
- Literal alternations: `setting|option`
- Marked regex groups: `(?<morph_term>setting|option)`  
  Marker rule: group name must start with `morph_`.

Complex regex without `morph_` markers is treated as regex-only and is not morphology-expanded.

## 4) Minimal examples

### Plain text

```yaml
swap:
  setting: preference
```

Matches (with suitable dictionary forms): `setting`, `settings`  
Does not match: `option`

### Pipe alternation

```yaml
swap:
  "setting|option": "preference"
```

Matches (with suitable dictionary forms): `setting`, `settings`, `option`, `options`

### `morph_` named group

```yaml
swap:
  "(?<!MyProduct\\s)(?<morph_term>window)": "MyProduct window"
```

Use `morph_` for the specific regex part you want morphology-expanded.

Matches: `window`, `windows`  
Does not match: `MyProduct window`, `MyProduct windows`

## Dictionary selection behavior

- `dictionaries` selects dictionaries by basename (`en_US` => `en_US.aff` + `en_US.dic`).
- `dicpath` resolution:
  - absolute path
  - relative to `StylesPath`
  - relative to current working directory
- `dictionaries` is explicit; it does not autoload every file in `dicpath`.

## Internals (short)

`substitution` and `existence` use shared morphology expansion logic:

- same pipe (`|`) handling
- same `morph_` marker handling
- shared dictionary-backed expansion flow

Morphology checkers are cached and reused for performance.
