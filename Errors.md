# Errors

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
