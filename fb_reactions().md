### `[txt, OK]: fb_reactions(obj, f, m)`

- `obj` list of objects from input field
- `f` expected number of force reactions
- `m` expected number of moment reactions

### Templates

Question text

    [[feedback:System]]

Feedback variables

    obj: stackjson_parse(objects);
    [txt, OK]: fb_reactions(obj, 3, 1);

Feedback:

|Field|Value|
|---|---|
| sans | OK |
| tans | true |
| feedback true | {@txt@}
| feedback false| {@txt@}

