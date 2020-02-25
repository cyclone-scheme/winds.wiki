# SRFI 111 - Notation for Specializing Parameters without Currying

When programming in functional style, it is frequently necessary to specialize some of the parameters of a multi-parameter procedure. For example, from the binary operation cons one might want to obtain the unary operation `(lambda (x) (cons 1 x))`. This specialization of parameters is also known as "partial application", "operator section" or "projection".

The mechanism proposed here allows to write this sort of specialization in a simple and compact way.

See the [SRFI document](https://srfi.schemers.org/srfi-26/srfi-26.html) for more information.

## cut


    <cut-expression>  -->	(cut <slot-or-expr> <slot-or-expr>*)	
                        |	(cut <slot-or-expr> <slot-or-expr>* <...>)	; with "rest-slot"
                        |	(cute <slot-or-expr> <slot-or-expr>*)	; evaluate non-slots at specialization time
                        |	(cute <slot-or-expr> <slot-or-expr>* <...>)	; with "rest-slot"
    <slot-or-expr>    -->	<>	; a "slot"
                        |	<expression>	; a "non-slot expression"

The macro cut transforms a `<cut-expression>` into a `<lambda expression>` with as many formal variables as there are slots in the list `<slot-or-expr>*`. The body of the resulting `<lambda expression>` calls the first `<slot-or-expr>` with arguments from `<slot-or-expr>*` in the order they appear. In case there is a rest-slot symbol, the resulting procedure is also of variable arity, and the body calls the first `<slot-or-expr>` with all arguments provided to the actual call of the specialized procedure.