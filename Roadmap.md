# Cyclone Winds Roadmap

This is a Roadmap for Cyclone Winds development and packaging planning. Please feel free to **contribute** by editing this file! Wish-lists are welcomed.

## Package or internal? 
- Fully support [SRFI-89](https://srfi.schemers.org/srfi-89/srfi-89.html) for optional parameters. 

## C bindings:
- [libcurl](https://github.com/cyclone-scheme/curl) [IN PROGRESS - Justin Ethier]
- SQLite3 (see [Chibi's implementation](http://snow-fort.org/s/gmail.com/alexshinn/chibi/sqlite3/0.7/chibi-sqlite3-0.7.tgz))
- [SSL from CHICKEN](https://code.call-cc.org/svn/chicken-eggs/release/5/openssl/trunk/openssl.scm) - if too complex port at least from [Chibi](http://snow-fort.org/s/gmail.com/alexshinn/chibi/ssl/0.1/index.html)

## Scheme ports
- [PostgreSQL](https://github.com/ktakashi/r7rs-postgresql)
- Filesystem utilities like the ones from [Chibi](https://github.com/gypified/chibi-scheme/blob/master/lib/chibi/filesystem.sld) or [CHICKEN](https://wiki.call-cc.org/man/5/Module%20(chicken%20file%20posix)) - see [this issue](https://github.com/cyclone-scheme/cyclone-winds/issues/18#issue-646733891).
- [SSQL](http://wiki.call-cc.org/eggref/4/ssql) (See [Chibis sqlite3 source code](http://snow-fort.org/s/gmail.com/alexshinn/chibi/sqlite3/0.7/chibi-sqlite3-0.7.tgz) and search for "ssql->sql" or [CHICKEN's](https://wiki.call-cc.org/eggref/4/ssql) implementation) - [GAVE UP - Arthur Maciel 02/2020 - ssql from chibi can't handle JOINs and ssql from CHICKEN uses 'define-for-syntax' which couldn't be substituted AFAIK in Cyclone)
- [PDF](https://github.com/chaw/r7rs-libs/blob/master/rebottled/cl-pdf.sld) library
- Logging library - seek inspiration on [Python](https://docs.python.org/3/howto/logging.html)?

## Ports specifically from Chibi (in order of priority):
- ~~quoted printable~~
- ~~base64~~
- ~~mime~~
- ~~scribble~~ / docs / chibi-doc

## TBD for Cyclone Winds itself:
- ~~ask whether to reinstall already installed dependencies~~
- support package version
- create a complementary and more informative index
- automate package statistics generation (like data to create a dependency graph?)
- parallelize package installs?


