Here are known error messages and likely causes / solutions.

## Gatsby build killed with SIGKILL

If your build is failing on Netlify with this error,
you may need to set the environment variable `GATSBY_CPU_COUNT` to `1`.

```
  "build.command" failed                                        
────────────────────────────────────────────────────────────────

  Error message
  Command was killed with SIGKILL (Forced termination): gatsby build

  Error location
  In Build command from Netlify app:
  gatsby build
```

## Building static HTML failed for path "/fr/"

```
Building static HTML failed for path "/fr/"

See our docs page for more info on this error: https://gatsby.dev/debug-html


  36 |     const translation = data[`latestReport_${language}`];
  37 |
> 38 |     latestReport.title = translation.title;
     |                                      ^
  39 |     latestReport.text = translation.text;
  40 |   }
```

You likely need to run the reports translation script.

```bash
$ cd site/gatsby-site 
$ node src/scripts/translate-incident-reports.js
```

