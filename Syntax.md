## #set

Defines, or redefines, a jscc (compile-time) variable. You can use [expressions](#expressions).

## #unset

Undefines a jscc variable.

## #if `<expression>`
## #elif `<expression>`

Includes the block that follows if `<expression>` is not *falsy*.

## #else

Includes the block that follows, if the previous `#if/#elif` expressions were falsy.

## #endif

Ends an `#if/#elif#else` sequence.

## #ifset `<varname>`

Test the existence of a jscc variable, even if its value is `undefined`.

## #ifnset <varname>

Test the nonexistence of a jscc variable.

## Variable names

Use `'__'` followed by one or more digits or uppercased letters.

## Variable substitution

Prefix the name of the variable to be replaced with `'$'`.
Inexistent variables are not replaced, nor property identifiers.

Example:

```js
//#set __FOO 'foo'
let bar = '$__FOO'.toUpperCase()  // bar = 'FOO'
let baz = { $__FOO: 'bar' }       // baz = { foo: 'bar' }
console.log('$__FOO')             // print 'foo'
console.log(baz['$__FOO'])        // print 'bar'
console.log(baz.$__FOO)           // ERROR: property-like names are not replaced!
```

## Expressions

Expressions in jscc are simple JavaScript and has simple rules:

* Expressions are evaluated in the context of the jscc variables.
* Non-defined variables are replaced with `undefined`.
* Varnames inside quotes or regexes are not evaluated.
* Expressions are not transpiled.

You don't need prefix the varnames with `this` as jscc does it for you and if a variable is not in `this` but exists in the `global` object (at compile-time), that is used.

Example:

```js
//#set __FOO = ('foo' + 'bar').toUpperCase()
//#set __BAR = __FOO === 'FOOBAR' ? 'Yes' : 'No'
//#set __BAZ = '__BAR'

console.log('$__BAR')               // print `yes`
console.log('$__BAZ')               // print `__BAR`
```

Please avoid comments in expressions.
