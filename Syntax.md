## #set `<varname>` [=] `<expression>`

Defines, or redefines, a jscc (compile-time) variable. You can use raw values or [expressions](#expressions).

If you don't specify a value, the variable is set to the `undefined` value.

## #unset `<varname>`

Undefines a jscc variable.

## #if `<expression>`

Includes the block that follows if `<expression>` is not *falsy*.

You can nest multiple `#if..` blocks.

## #elif `<expression>`

It will be evaluated if the previous `#if` was falsy.

You can have multiple `#elif` blocks.

## #else

Includes the block that follows, if the previous `#if/#elif` expressions were falsy.

## #endif

Closes the `#if...` block.

## #ifset `<varname>`

Test the existence of a jscc variable, even if its value is `undefined`.

The returned value is a `boolean`, its behavior is the same as `#if/#elif`.

## #ifnset <varname>

Test the nonexistence of a jscc variable.

## Variable names

Use `'__'` followed by one or more digits or *uppercase* letters.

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
console.log(baz.$__FOO)           // ERROR: property-like name not replaced
```

## Expressions

Expressions in jscc are simple JavaScript and has simple rules:

* Expressions are evaluated in the context of the jscc variables.
* Non-defined variables are replaced with `undefined`.
* Varnames inside quotes or regexes are not evaluated.
* Expressions are not transpiled.

You don't need prefix the varnames with `this` as jscc does it for you and if a variable is not in `this` but exists in the `global` object (at compile-time), the later is used.

Examples:

```js
//#set __FOO = ('foo' + 'bar').toUpperCase()
//#set __BAR = __FOO === 'FOOBAR' ? 'Yes' : 'No'
//#set __BAZ = '__BAR'

console.log('$__BAR')             // print `yes`
console.log('$__BAZ')             // print `__BAR`
```

Unlike the C preprocessor, jscc has no macro-substitution...

```js
//#set __FOO = 1
//#set __BAR = 2
//#set __BAZ = __FOO + __BAR
//---> now, __BAZ value is 3
//#set __FOO = /abc/
//---> __FOO was redefined, __BAZ remains 3

let foo = $__BAZ                  // foo = 3
let baz = $__FOO.test('abc')      // baz = /abc/.test('abc')
```

Please avoid comments in expressions.

## Hidden blocks

This code is ok to jscc, but will generate issues with linters:

```js
//#ifdef __MODULES
export default
//#else
module.exports =
//#endif
function () {
  return 'whatever'
}
```

jscc has a feature that allows you hide one block:

```js
/*#ifdef __MODULES
export default
//#else */
module.exports =
//#endif
function () {
  return 'whatever'
}
```

Solved.
