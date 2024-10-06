### Parsers

- [jju](https://github.com/rlidwka/jju) -- A set of utilities to work with JSON / JSON5 documents
- [golden-fleece](https://github.com/Rich-Harris/golden-fleece) -- Parse and manipulate JSON5 strings
- [ObjFW](https://webkeks.org/objfw/) -- A general purpose Objective-C framework which includes a [parser with complete JSON5 support](https://github.com/Midar/objfw/blob/master/src/OFString%2BJSONValue.m) (JSON5 0.2 as of 28.01.2013)
- [JSON5::Tiny](https://github.com/Mouq/json5) -- A JSON5 [parser](https://github.com/Mouq/json5/blob/master/lib/JSON5/Tiny/Grammar.pm6) and emitter for Perl 6
- [json5_parser](https://github.com/Caltech-IPAC/json5_parser) -- An enhancement of the [JSON Spirit](http://www.codeproject.com/Articles/20027/JSON-Spirit-A-C-JSON-Parser-Generator-Implemented) C++ parser to understand json5
- [json5cpp](https://github.com/mqnc/json5cpp) -- A port of the reference implementation to C++
- [`⎕JSON`](https://help.dyalog.com/latest/#Language/System%20Functions/json.htm) -- A to/from JSON5 converter is a core part of Dyalog APL
- https://pypi.org/project/json5/ -- An implementation for Python
- https://pypi.org/project/pyjson5/ -- A speed-optimized implementation for Python 
- https://pypi.org/project/json-five/ -- An alternative implementation for Python
- https://github.com/yosuke-furukawa/json5 -- An implementation for Go
- https://github.com/bartoszkopinski/json5 -- An implementation for Ruby
- https://github.com/taichi-ishitani/rb_json5 -- An implementation for Ruby
- https://github.com/colinodell/json5 -- An implementation for PHP
- https://github.com/callum-oakley/json5-rs -- An implementation for Rust
- https://github.com/brimworks/json5.java -- An implementation for Java
- https://github.com/anjohnson/yajl/tree/json5 -- A version of the [YAJL](https://github.com/lloyd/yajl) JSON parser and generator (written in C) that has been modified to support JSON5.
- https://github.com/Synt4xErr0r4/json5 -- An implementation for Java (similar to [JSON-Java](https://github.com/stleary/JSON-java))
- https://github.com/JamesNK/Newtonsoft.Json -- DotNet (C#) Support.  While not explicitly JSON5, it automatically supports most features when deserializing.  

### Libraries

- [Babel](https://babeljs.io/) uses JSON5 for its `.babelrc` config file, as of [v5.8.20](https://github.com/babel/babel/blob/master/.github/CHANGELOG-v5.md#5813-5820).
- [Dyalog APL](https://dyalog.com) uses JSON5 for its `.dcfg` config files, as of [v18.0](https://help.dyalog.com/18.0/#RelNotes18.0/Introducing%20Configuration%20Files.htm)
- [Next.js](https://nextjs.org/) uses JSON5 for some configuration files? [Code](https://github.com/zeit/next.js/blob/b88f20c90bf4659b8ad5cb2a27956005eac2c7e8/packages/next/lib/find-config.ts#L43-L46)
- [JupyterLab](https://jupyterlab.readthedocs.io/en/stable/) uses JSON5 for its settings as of [v1.0.0](https://github.com/jupyterlab/jupyterlab/blob/26e6527c80ce11273ada994644b7b070a4a5ddc3/docs/source/getting_started/changelog.rst#settings)
- [anymarkup](https://github.com/bkabrda/anymarkup) can read JSON5.
- [i18next](https://www.i18next.com/)'s [sync-fs-backend](https://www.npmjs.com/package/i18next-sync-fs-backend) and [node-fs-backend](https://github.com/i18next/i18next-node-fs-backend) can both read JSON5.
- [json5format](https://github.com/google/json5format) is a [Rust-based API](https://docs.rs/json5format) plus sample command line tool ([`formatjson5`](https://github.com/google/json5format#formatjson5-command-line-tool)) for reformatting JSON5 documents into a customizable, consistent style (notably, preserving data representation/precision and contextual comments).
- Apple has added JSON5 related reading options to their [Swift](https://developer.apple.com/documentation/foundation/jsonserialization/readingoptions) and [Objective-C](https://developer.apple.com/documentation/foundation/nsjsonreadingoptions?language=objc) JSON APIs for iOS 15+ Beta and macOS 12+ Beta.
- pnpm supports [`package.json5`](https://github.com/pnpm/pnpm/pull/1799).

### Apps

- Chromium uses JSON5 for internal configs, e.g. [`runtime_enabled_features.json5`](https://cs.chromium.org/chromium/src/third_party/blink/renderer/platform/runtime_enabled_features.json5).
- Craft elaborately sequenced animation timelines using [ProStyle](https://prostyle.io). Write your stories in a declarative JSON5 syntax and _ProStyle_ will generate the web content and scripts that animate it. ([examples](http://codepen.io/garyc/))
- A web-based [JSON-to-CSV converter](https://konklone.io/json/). The application is [open source](https://github.com/konklone/json/), and conversion is performed in the browser and data is never uploaded to a server.
- WebStorm natively supports [JSON5](https://www.jetbrains.com/help/webstorm/json.html).

### Other

- Vim Syntax Support: [json5.vim](https://github.com/GutenYe/json5.vim)