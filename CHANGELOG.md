# CHANGELOG

## v0.2.3
- Update dependencies.

## v0.2.2
### New features
- New function `sanitize` that is robust and easy to use.
- New variants for all functions that append existing string.

### Changes
- Optimize allocation.

## v0.2.1
### Changes
- Optimize by avoiding allocations.

## v0.2.0
### Breaking changes
- The escaping by `esc_str` is now different. It is still unique to the
  previous implemntation.

### New features
- Function `replace_escape` to escape strings by replacing some characters.

### Changes
- Optimize checking for windows reserved name.

### Fixes
- Windows reserved names are now case insensitive.
- Fix some edge cases.

## v0.1.0
- Add reserved filenames with `WINDOWS_RESERVED` and `UNIX_RESERVED`. Platform
  specific option is `SYSTEM_RESERVED`.
- Add system mode enum `Mode`.
- Add function `allowed` to check if the given char is allowed in system mode.
- Add function `escape_str` to escape unique strings in the given system mode.
