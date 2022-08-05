- `ev(expr, a=b, c=d,...)` might fail. Workaround: use `at(expr, [a=b, c=d,...])`. Note that the equations need to be in a separate list. See github issue [830](https://github.com/maths/moodle-qtype_stack/issues/830)
- Umlauts (äöüß) sometimes must be replaced by HTML codes: `&auml; &ouml; &uuml; &szlig;`
- Text with embedded CAS expressions like `{@@}` might requires either equations bracketed by `\\\(  \\\)` or being explicitly set to HTML (using paragraph tags. Sometimes even the whole widget must be set to HTML

