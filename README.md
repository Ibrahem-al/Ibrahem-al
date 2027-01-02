I maintain [loadcap](https://github.com/Ibrahem-al/loadcap): a free local queue for builds and tests, for people who run several coding agents or terminals at once. It is young (first release in December 2026), and I know of no regular outside user yet.

I also fix bugs in projects that other people use, with coding agents (Claude Code, Codex and Gemini). Each pull request names the AI tools used. [Merged so far](https://github.com/search?q=is%3Apr+is%3Amerged+author%3AIbrahem-al+-user%3AIbrahem-al+-repo%3Aup-for-grabs%2Fup-for-grabs.net&type=pullrequests), all since 24 December 2026:

| Project | What was wrong |
|---|---|
| [AWS CLI Agent Orchestrator](https://github.com/awslabs/cli-agent-orchestrator/pull/2296) | Added a build-queue integration example so parallel worker agents do not overload one machine |
| [calibre](https://github.com/kovidgoyal/calibre/pull/3792) | `calibredb set_metadata` left `title_sort` and `author_sort` stale when changing a book's title or authors |
| [go-micro](https://github.com/micro/go-micro/pull/5177) | Added `env.AsString()` so numeric-looking environment values such as `0123` keep their exact string representation |
| [qsv](https://github.com/dathere/qsv/pull/5309) | `qsv edit --in-place` dropped custom delimiters and Snappy compression when writing the file back |
| [hotkeys-js](https://github.com/jaywcjlove/hotkeys-js/pull/586) | `alt+digit` shortcuts failed on macOS keyboard layouts that type brackets with Option+digit |
| [mcp-memory-service](https://github.com/doobidoo/mcp-memory-service/pull/2613) | Hook installation overwrote an unreadable `settings.json` instead of leaving the user's file intact |
| [OpenComic](https://github.com/ollm/OpenComic/pull/766) | EPUB images with percent-encoded file paths failed to extract |
| [JPEXS Free Flash Decompiler](https://github.com/jindrapetrik/jpexs-decompiler/pull/355) | Decompiling ActionScript could emit `continue` inside a `do..while` loop where it would skip the loop condition |
| [Pake](https://github.com/tw93/Pake/pulls?q=is%3Apr+is%3Amerged+author%3AIbrahem-al) | Two faults: an app made from a private or ported address never got the site's icon, and small SVG icons were rasterized before upscaling so app icons came out blurred |
| [pipenv](https://github.com/pypa/pipenv/pulls?q=is%3Apr+is%3Amerged+author%3AIbrahem-al) | Two faults: a script step with its own `PATH` ran the wrong command or none, and in projects with a `pyproject.toml`, `pipenv install "requests[socks]"` left out the packages of the extra |
| [Slonik](https://github.com/gajus/slonik/pull/859) | Building a cache key could fail when query parameters contained JavaScript bigint values |
| [Markmap](https://github.com/markmap/markmap/pull/404) | When text wrapped, an opening bracket could get stranded at the end of a line |
| [Rhai](https://github.com/rhaiscript/rhai/pull/1336) | Inserting text into an empty string range could duplicate characters when the end came before the start |
| [electerm](https://github.com/electerm/electerm/pull/5280) | Deleting a link to an FTP folder could delete the files in the folder it pointed to |
| [croc](https://github.com/schollz/croc/pull/1604) | Empty files that were sent lost their date: they arrived with the time of the transfer |
| [Filament](https://github.com/filamentphp/filament/pull/21652) | A column set to show a date and time by default, then changed to a plain date, could show the day before in time zones behind UTC |
| [Learn Git Branching](https://github.com/pcottle/learnGitBranching/pull/1575) | A rebase with nothing left to replay ended in an error instead of moving the branch, as Git does |
| [Ginkgo](https://github.com/onsi/ginkgo/pull/1750) | `ginkgo watch` crashed when a folder of tests went away and came back, for example after switching Git branches |
| [CakePHP](https://github.com/cakephp/cakephp/pull/20178) | The HTTP client couldn't log in with digest authentication at servers that offer several options |
| [Vue language tools](https://github.com/vuejs/language-tools/pull/6563) | On native elements, some attributes without a value, such as `alt`, were reported as errors |
| [Kivy](https://github.com/kivy/kivy/pull/9779) | When no window could be created, the app ended and only its log said why. Now the app can catch the error |
| [ZXing](https://github.com/zxing/zxing/pull/2275) | The time zone named in a calendar event was ignored, so the event could be hours off |
| [FreshRSS](https://github.com/FreshRSS/FreshRSS/pull/10074) | An article tagged `C#` showed the tag `C`, and clicking it found nothing |
| [tmuxinator](https://github.com/tmuxinator/tmuxinator/pull/1187) | The startup window wasn't selected when another window had the same name |
| [SharpCompress](https://github.com/adamhathcock/sharpcompress/pull/1690) | Packing a flat image or a file of identical lines with BZip2 could take several seconds per block and make the file larger than necessary |
| [Geocoder](https://github.com/alexreisner/geocoder/pull/1749) | For a point without an address, such as in the ocean, you got a result with nothing in it instead of none |
| [recast](https://github.com/benjamn/recast/pull/1584) | Comments ended up inside the text of a template literal |
| [svg.js](https://github.com/svgdotjs/svg.js/pull/1365) | `next()` and `prev()` gave the wrong element, or none, when there was whitespace between elements |
| [D-Tale](https://github.com/man-group/dtale/pull/1003) | A date filter left out most of the last day |
| [canmatrix](https://github.com/ebroecker/canmatrix/pull/1130) | Comments of several lines in DBC files lost their blank lines, indentation and quoted text |
| [gdu](https://github.com/dundee/gdu/pull/890) | Totals were wrong after emptying a file with hard links |
| [ezdxf](https://github.com/mozman/ezdxf/pull/1618) | Spline control points were drawn and measured as part of the line |
| [fq](https://github.com/wader/fq/pulls?q=is%3Apr+is%3Amerged+author%3AIbrahem-al) | Two faults: Latin-1 text in PNG files was decoded wrongly, and file names in tar archives lost the spaces at their ends |
| [openai-php](https://github.com/openai-php/client/pull/938) | A response with a function tool without parameters, which OpenAI's specification allows, ended in an error |
| [UnPoller](https://github.com/unpoller/unpoller/pull/1208) | The default API key was ignored for local controllers |
| [docstring_parser](https://github.com/rr-/docstring_parser/pull/252) | Google-style parameters written as a list kept the list marker in their names |
| [gomarkdown](https://github.com/gomarkdown/markdown/pulls?q=is%3Apr+is%3Amerged+author%3AIbrahem-al) | Two faults: when a list was written back as Markdown, a reply could become part of the quote above it, and a link in parentheses after bracketed text was lost |
| [HAPI](https://github.com/tiann/hapi/pulls?q=is%3Apr+is%3Amerged+author%3AIbrahem-al) | Three faults: Git could read the wrong repository, the next account in the same tab saw the usage data of the one before, and a finished turn was shown as running |
| [Gortex](https://github.com/zzet/gortex/pulls?q=is%3Apr+is%3Amerged+author%3AIbrahem-al) | Five changes, mainly for two faults: "fix all" deleted unrelated code, and settings files could be lost during setup |

[worktrunk](https://github.com/max-sixty/worktrunk/commit/a462d131) added a recipe from [my report](https://github.com/max-sixty/worktrunk/issues/5335) to its docs: a lock that makes overlapping merges from several worktrees take turns.
