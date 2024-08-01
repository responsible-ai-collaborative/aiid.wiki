
Start an in memory mongodb seeded database:

`npm run start:memory-mongo`


Build in M* Apple processors:

`GATSBY_FUNCTIONS_PLATFORM=darwin GATSBY_FUNCTIONS_ARCH=arm64 gatsby build`


Serve the app locally while reducing crashes:

`NODE_OPTIONS=--max-old-space-size=18192 npm run serve`



Start an instance of the local API as a node server. This will help you to:

- write queries/mutations with suggestions
- debug API fields

`npm run start:api`


Run API jest tests:

`npm run test:api`


Update graphQL schema types:

npm run codegen



If using vscode it is highly recommended to install:

https://marketplace.visualstudio.com/items?itemName=Orta.vscode-jest
https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright

