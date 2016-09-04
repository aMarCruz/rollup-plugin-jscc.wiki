# rollup-plugin-jscc wiki

(Documentation is in TODO)

## Options

A plain JavaScript object, all the properties are optionals...

Option | Default | Description
-------|---------|-------------
sourceMaps | `true` | pass `false` to ommit sourceMaps if you dont need these.
maxEmptyLines | 0 | Maximum number of succesive empty lines (-1 to keep all).
comments | "some" | Comments matching the filter are preserved.
values | `{}` | The properties are jscc variables, each key is a name.

### The `comments` option

This option can be a boolean, string, regex, or an array of string and/or regexes:

Value | Do...
------|------
`true` | Preserve all comments
`false` | Remove all comments
Regex | Use this for filtering the comments to remove (non matching ones)
string | The name of one of the predefined filters

*Predefined filters*

Name    | Regex | Site/Description
--------|-------|-----------------
license | `/^@license\b/` | Preserve comments with the word "@license" inside.
some    | `/(?:@license|@preserve|@cc_on)\b/` | Like the [uglify](https://github.com/mishoo/UglifyJS2) default
jsdoc   | `/^\/\*\*[^@]*@[A-Za-z]/` | [JSDoc](http://usejsdoc.org/)
jslint  | `/^\/[*\/](?:jslint|global|property)\b/` | [JSLint](http://www.jslint.com/help.html)
jshint  | `/^\/[*\/]\s*(?:jshint|globals|exported)\s/` | [JSHint](http://jshint.com/docs/#inline-configuration)
eslint  | `/^\/[*\/]\s*(?:eslint(?:\s|-[ed])|global\s)/` | [ESLint](http://eslint.org/docs/user-guide/configuring)
jscs    | `/^\/[*\/]\s*jscs:[ed]/` | [jscs](http://jscs.info/overview)
istanbul | `/^\/[*\/]\s*istanbul\s/` | [istanbul](https://gotwarlost.github.io/istanbul/)
srcmaps | `/\/\/#\ssource(Mapping)URL=/` | [Source Maps](http://www.html5rocks.com/en/tutorials/developertools/sourcemaps/) in HTML 5 Rocks!


