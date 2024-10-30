
## Start an in memory mongodb seeded database:

```bash
npm run start:memory-mongo
```


## Build in M* Apple processors:

```bash
GATSBY_FUNCTIONS_PLATFORM=darwin GATSBY_FUNCTIONS_ARCH=arm64 gatsby build
```


## Serve the app locally

```bash
npm run start
```

Obsolete: ~~`npm run serve`~~

To reduce crashes:

```bash
NODE_OPTIONS=--max-old-space-size=18192 npm run start
```



## Start an instance of the local API as a node server.
This will help you to:

- write queries/mutations with suggestions
- debug API fields

```bash
npm run start:api
```

<details>
<summary>Possible Errors</summary>

If you get an error like:
```
Error: Cannot find module '/<long path>/site/gatsby-site/ts-node/register'
    at Module._resolveFilename (node:internal/modules/cjs/loader:1145:15)
    at Module._load (node:internal/modules/cjs/loader:986:27)
    at Function.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:174:12)
    at node:internal/main/run_main_module:28:49 {
  code: 'MODULE_NOT_FOUND',
  requireStack: []
}
```

You may need to create a symlink to ts-node

```bash
cd site/gatsby-site/
ln -s ./node_modules/ts-node ts-node
```

</details>

## Run API jest tests:

```bash
npm run test:api
```


## Update graphQL schema types:

```bash
npm run codegen
```


## Addenda

If using vscode it is highly recommended to install:

- https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest
- https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright

