# Auto-select rules
Auto-select rules are used to automatically select the appropriate license URL and scheme.
It defined in selectRules.conf according to the following notation:
```
//comment-out
URLPattern$$SchemeName
URLPattern //If the scheme name is omitted, CommonWV will selected
```

# License Block rules
License Block rules prevent web browsers from making requests to license servers that use one-time tokens, thus preventing tokens from being consumed.

To apply this rule, you have to enable license blocking from the "Right-click menu --> Enable License blocking".

It defined in blockRules.conf according to the following notation:
```
//comment-out
URLPattern
URLPattern //comment-out
```