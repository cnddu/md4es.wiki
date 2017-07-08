Markdown docs need a way of being indexed by Elastic Search, and there seems no in-stock plugin for this, so the way to get it there is to use bellow route:

```
.md file => HTML format => extract header and body => index both
```

With Python, each stage has a solution:

- .md file => HTML we have [python-markdown2](https://github.com/trentm/python-markdown2)
