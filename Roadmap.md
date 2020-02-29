# Cyclone Winds Roadmap

This is a Roadmap for Cyclone Winds development and packaging planning. Please feel free to contribute.

## C bindings:
- [libcurl](https://github.com/cyclone-scheme/curl) [IN PROGRESS - Justin Ethier]
- SQLite3 (see [Chibi's implementation](http://snow-fort.org/s/gmail.com/alexshinn/chibi/sqlite3/0.7/chibi-sqlite3-0.7.tgz))
- [SSL](http://snow-fort.org/s/gmail.com/alexshinn/chibi/ssl/0.1/index.html)

## Scheme ports
- [PostgreSQL](https://github.com/ktakashi/r7rs-postgresql)
- Filesystem utilities like the ones from [Chibi](https://github.com/gypified/chibi-scheme/blob/master/lib/chibi/filesystem.sld) or [CHICKEN](https://wiki.call-cc.org/man/5/Module%20(chicken%20file%20posix))
- [SHA2](http://snow-fort.org/s/gmail.com/alexshinn/chibi/crypto/sha2/0.7.3/index.html) - Also [here](https://peterlane.netlify.com/r7rs-libs/) and [here](https://gist.github.com/cky/ce369da77b6ddf4753dc) - [GAVE UP - Arthur Maciel 02/2020 - Chibi's depends on C binding, the second produce an inexplicable error and the third worked but produced incorrect checksums] 
- [SSQL](http://wiki.call-cc.org/eggref/4/ssql) (See [Chibis sqlite3 source code](http://snow-fort.org/s/gmail.com/alexshinn/chibi/sqlite3/0.7/chibi-sqlite3-0.7.tgz) and search for "ssql->sql" or [CHICKEN's](https://wiki.call-cc.org/eggref/4/ssql) implementation) - [GAVE UP - Arthur Maciel 02/2020 - ssql from chibi can't handle JOINs and ssql from CHICKEN uses 'define-for-syntax' which couldn't be substituted AFAIK in Cyclone)
- [PDF](https://github.com/chaw/r7rs-libs/blob/master/rebottled/cl-pdf.sld) library

## Ports specifically from Chibi (in order of priority):
- quoted printable
- base64
- mime

## TBD for Cyclone Winds itself:
- ask whether to reinstall already installed dependencies
- support package version
- create a complementary and more informative index
- automate package statistics generation (like data to create a dependency graph?)
- parallelize package installs?

## Done:
- ~~Easily portable Chibi's packages [DONE - Arthur Maciel 02/2020 - ported 'string', 'iset', 'char-set', 'pathname', 'uri']~~
- ~~JSON reader/writer - [DONE - Arthur Maciel 02/2020]~~
- ~~Regexp support (irregex) - [DONE - Arthur Maciel 02/2020]~~
- ~~[SXML](http://snow-fort.org/s/gmail.com/alexshinn/chibi/sxml/0.7.3/index.html) - [DONE - Arthur Maciel 02/2020]~~
- ~~[csv](https://peterlane.netlify.com/r7rs-libs/doc/chapter-4) library~~
