# rollup-plugin-jscc wiki

(Documentation is in TODO)

## Options

A plain JavaScript object, all the properties are optionals...

Option | Default | Description
-------|---------|-------------
sourceMaps | `true` | pass `false` to ommit sourceMaps if you dont need these.
comments | "some" | Comments matching the filter are preserved.
values | `{}` | The properties are *jscc variables*, where each key is a name.

### The `comments` option

This option can be a boolean, string, regex, or an array of string and/or regexes:

Value | Do...
------|------
`true` or `"all"` | Preserve all comments.
`false` or `"none"` | Remove all comments.
Regex | Use this for filtering the comments to remove (non matching ones).
String | The name of one of the predefined filters.
Array | of regexes or predefined filters names.

### Predefined Filters

Name    | Regex | Site/Description
--------|-------|-----------------
license | `/^@license\b/` | Preserve comments with `"@license"` inside.
some    | `/(?:@license|@preserve|@cc_on)\b/` | Like the [uglify](https://github.com/mishoo/UglifyJS2) default
jsdoc   | `/^\/\*\*[^@]*@[A-Za-z]/` | [JSDoc](http://usejsdoc.org/)
jslint  | `/^\/[*\/](?:jslint|global|property)\b/` | [JSLint](http://www.jslint.com/help.html)
jshint  | `/^\/[*\/]\s*(?:jshint|globals|exported)\s/` | [JSHint](http://jshint.com/docs/#inline-configuration)
eslint  | `/^\/[*\/]\s*(?:eslint(?:\s|-[ed])|global\s)/` | [ESLint](http://eslint.org/docs/user-guide/configuring)
jscs    | `/^\/[*\/]\s*jscs:[ed]/` | [jscs](http://jscs.info/overview)
istanbul | `/^\/[*\/]\s*istanbul\s/` | [istanbul](https://gotwarlost.github.io/istanbul/)
srcmaps | `/\/\/#\ssource(Mapping)URL=/` | [Source Maps](http://www.html5rocks.com/en/tutorials/developertools/sourcemaps/) in HTML 5 Rocks!
html    | `/<!--(?!>)[\S\s]*?-->/g` | HTML comments (multiline)

