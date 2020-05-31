# packrat

## Index 
- [Intro](#Intro)
- [Dependencies](#Dependencies)
- [Test dependencies](#Test-dependencies)
- [Foreign dependencies](#Foreign-dependencies)
- [API](#API)
- [Examples](#Examples)
- [Author(s)](#Author(s))
- [Maintainer(s)](#Maintainer(s))
- [Version](#Version) 
- [License](#License) 
- [Tags](#Tags) 

## Intro 
This is an R7RS Scheme adaptation of Tony Garnock-Jones's packrat parser made by Peter Lane (2017).

A [manual][manual] is available. More info on packrat can be found on
[The Packrat Parsing and Parsing Expression Grammars Page][packrat].

  [manual]: http://www.lshift.net/~tonyg/packrat.pdf
  [packrat]: http://bford.info/packrat/


## Dependencies 
None

## Test-dependencies 
None

## Foreign-dependencies 
None

## API 

### (cyclone packrat)

#### [procedure]   `(top-parse-position filename)`


#### [procedure]   `(update-parse-position pos ch)`


#### [procedure]   `(parse-position->string pos)`


#### [procedure]   `(make-error-expected pos str)`


#### [procedure]   `(make-error-message pos msg)`


#### [procedure]   `(make-result semantic-value next)`


#### [procedure]   `(make-expected-result pos str)`


#### [procedure]   `(make-message-result pos msg)`


#### [procedure]   `(prepend-base pos base next)`


#### [procedure]   `(prepend-semantic-value pos key result next)`


#### [procedure]   `(base-generator->results generator)`


#### [procedure]   `(parse-results-next results)`


#### [procedure]   `(results->result results key fn)`


#### [procedure]   `(parse-position>? a b)`


#### [procedure]   `(parse-error-empty? e)`


#### [procedure]   `(merge-parse-errors e1 e2)`


#### [procedure]   `(merge-result-errors result errs)`


#### [procedure]   `(parse-results-token-kind results)`


#### [procedure]   `(parse-results-token-value results)`


#### [procedure]   `(packrat-check-base token-kind k)`


#### [procedure]   `(packrat-check parser k)`


#### [procedure]   `(packrat-or p1 p2)`


#### [procedure]   `(packrat-unless explanation p1 p2)`


#### [syntax]   `(packrat-parser PARAMS)`


## Examples
```scheme
(import (scheme base)
        (cyclone packrat))
```

## Author(s)
Peter Lane, LShift Ltd. <query at lshift dot net> ,Tony Garnock-Jones <tonyg at kcbbs dot gen dot nz>

## Maintainer(s) 
Arthur Maciel <arthurmaciel at gmail dot com>

## Version 
0.1

## License 
MIT

## Tags 
language extensions