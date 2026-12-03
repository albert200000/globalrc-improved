# README — GNU GLOBAL `.globalrc`

Configuration for [GNU GLOBAL](https://www.gnu.org/software/global/) with plug-in parsers, ordered for accurate multi-language tagging.

## Default behavior

```
default:\
    :tc=universal-ctags:tc=pygments-parser:tc=gtags:
```

GLOBAL merges these in order, and **the first matched `langmap` wins**:

1. **Universal Ctags** — first choice.
2. **Pygments** — fallback for languages Ctags do not support.
3. **Built-in parser** — last resort. Its C++ parser is deprecated; don't rely on it for C++.

All targets also inherit `common`, which skips VCS dirs, build output, caches, and common non-source files.

## Requirements

- GNU GLOBAL (`gtags`, `global`).
- Universal Ctags (`ctags`).
- Pygments (only if you want the fallback).

## Install

```sh
cp .globalrc "$HOME/.globalrc"
```

## Customization

Store gtags in `~/.gtags` directory instead of current directory where gtags is executed:

```sh
export GTAGSOBJDIRPREFIX=~/.gtags
```

Force a target with `GTAGSLABEL`:

```sh
export GTAGSLABEL=universal-ctags   # Ctags only
export GTAGSLABEL=pygments          # Pygments only
export GTAGSLABEL=native            # built-in only
export GTAGSLABEL=default           # merged order (default)
```

- **Skip more files:** add patterns to `common`'s `:skip=` list.
- **Change priority:** reorder `:tc=` tokens in `default`.

## License

This project is licensed under the MIT License.

See [LICENSE](./LICENSE).
