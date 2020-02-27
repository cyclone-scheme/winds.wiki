# Cyclone Winds Roadmap

This is a Roadmap for Cyclone Winds development and packaging planning. Please feel free to contribute.

C bindings:
- [libcurl](https://github.com/cyclone-scheme/curl) [IN PROGRESS - Justin Ethier]
- SQLite3 (see [Chibi's implementation](http://snow-fort.org/s/gmail.com/alexshinn/chibi/sqlite3/0.7/chibi-sqlite3-0.7.tgz))
- [SSL](http://snow-fort.org/s/gmail.com/alexshinn/chibi/ssl/0.1/index.html)

R7RS ports
- [PostgreSQL](https://github.com/ktakashi/r7rs-postgresql)
- Filesystem utilities like the ones from [Chibi](https://github.com/gypified/chibi-scheme/blob/master/lib/chibi/filesystem.sld) or [CHICKEN](https://wiki.call-cc.org/man/5/Module%20(chicken%20file%20posix))
- URI parser like in [CHIKEN](http://wiki.call-cc.org/eggref/5/uri-generic) and [Chibi](http://synthcode.com/scheme/chibi/lib/chibi/uri.html)
- [SHA2](http://snow-fort.org/s/gmail.com/alexshinn/chibi/crypto/sha2/0.7.3/index.html)
- [SSQL](http://wiki.call-cc.org/eggref/4/ssql) (See [Chibis sqlite3 source code](http://snow-fort.org/s/gmail.com/alexshinn/chibi/sqlite3/0.7/chibi-sqlite3-0.7.tgz) and search for "ssql->sql" - [GAVE UP - Arthur Maciel 02/2020 - ssql from chibi can't handle JOINs and ssql from CHICKEN uses 'define-for-syntax' which couldn't be substituted AFAIK in Cyclone)

Done:
- ~~Easily portabl Chibi's packages [DONE - Arthur Maciel 02/2020 - ported 'string', 'iset' and 'char-set']~~
- ~~JSON reader/writer - [DONE - Arthur Maciel 02/2020]~~
- ~~Regexp support (irregex) - [DONE - Arthur Maciel 02/2020]~~
- ~~[SXML](http://snow-fort.org/s/gmail.com/alexshinn/chibi/sxml/0.7.3/index.html) - [DONE - Arthur Maciel 02/2020]~~
