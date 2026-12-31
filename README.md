I maintain [loadcap](https://github.com/Ibrahem-al/loadcap): a free local queue for builds and tests, for people who run several coding agents or terminals at once.

I also fix bugs in projects that other people use, with coding agents (Claude Code and Codex). Merged so far:

| Project | What was wrong |
|---|---|
| [Pake](https://github.com/tw93/Pake/pull/1501) | An app made from a private address, or from one with a port, never got the site's own icon |
| [pipenv](https://github.com/pypa/pipenv/pull/7101) | A script step with its own `PATH` ran the wrong command or none |
| [Vue language tools](https://github.com/vuejs/language-tools/pull/6563) | Attributes without a value were reported as errors on native elements |
| [Kivy](https://github.com/kivy/kivy/pull/9779) | When no window could be created, the app ended and only its log said why. Now the app can catch the error |
| [recast](https://github.com/benjamn/recast/pull/1584) | Comments ended up inside the text of a template literal |
| [svg.js](https://github.com/svgdotjs/svg.js/pull/1365) | `next()` and `prev()` stopped at whitespace between elements |
| [D-Tale](https://github.com/man-group/dtale/pull/1003) | A date filter left out most of the last day |
| [gdu](https://github.com/dundee/gdu/pull/890) | Totals were wrong after emptying a file with hard links |
| [ezdxf](https://github.com/mozman/ezdxf/pull/1618) | Spline control points were drawn and measured as part of the line |
| [fq](https://github.com/wader/fq/pull/1573) | Latin-1 text in PNG files was decoded wrongly |
| [docstring_parser](https://github.com/rr-/docstring_parser/pull/252) | Google-style parameters written as a list weren't read |
| [gomarkdown](https://github.com/gomarkdown/markdown/pull/509) | In a tight list, a reply slid into the block quote before it |
| [HAPI](https://github.com/tiann/hapi/pulls?q=is%3Apr+is%3Amerged+author%3AIbrahem-al) | Three fixes: Git reading the wrong repository, one account seeing the data of another, a finished turn shown as running |
| [Gortex](https://github.com/zzet/gortex/pulls?q=is%3Apr+is%3Amerged+author%3AIbrahem-al) | Five changes: "fix all" deleted unrelated code, and settings files could be lost during setup |

[worktrunk](https://github.com/max-sixty/worktrunk/commit/a462d131) added a recipe from [my report](https://github.com/max-sixty/worktrunk/issues/5335) to its docs: a lock that makes overlapping merges from several worktrees take turns.
