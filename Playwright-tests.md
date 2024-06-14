
## Tips

* use `gatsby serve` instead of `gatsby develop` to avoid building functions and pages before a test is run
* set the number of workers to 1 if using `gatsby develop` in playwright.config.ts and `SKIP_PAGE_CREATOR` variable to limit what's built 
* use the [vscode official Playwright extension](https://marketplace.visualstudio.com/items?itemName=ms-playwright.playwright) to debug and run tests
* start the test browser window with devtools open: `use: { ...devices['Desktop Chrome'], launchOptions: {args: ['--auto-open-devtools-for-tabs']} },`

## Migration from Cypress prompt

```
I will ask you to convert the cypress tests to playwright.

Please take into account this:

Use typescript.

Be concise and only answer with the updated code.

Do not use jest.

Ignore cy.waitForStableDOM calls.

Ignore custom timeouts.

Ignore cy.wait(@somealias) that don't have expectations

Use page.locator('some selector').click() instead of page.click('some selector')

Use page.locator('some selector').fill('some value') instead of page.type('some selector', 'some value')

Favor page.locator(':has-text("some test")') when matching objects by text

Use test instead of it, and don't forget to destructure from the first parameter the page property

cy.query now is just query

The conditionalIntercept function has been updated and looks like this:

const waitForRequestMap = new Map<string, Promise<Request>>();

export async function conditionalIntercept(
    page: Page,
    url: string,
    condition: (request: Request) => boolean,
    response,
    alias: string = null
) {
    await page.route(url, async (route: Route) => {

        const req = route.request();

        if (condition(req)) {
            await route.fulfill({
                contentType: 'application/json',
                body: JSON.stringify(response),
            });
        }
        else {
            await route.fallback();
        }
    });

    if (alias) {

        waitForRequestMap.set(alias, page.waitForRequest((req) => minimatch(req.url(), url) && condition(req)));
    }
}

It has a complementary function that should be used instead of cy.wait(@somealias):

export async function waitForRequest(alias: string) {

    const promise = waitForRequestMap.get(alias);

    waitForRequestMap.delete(alias);

    return promise;
}



For example:

cy.conditionalIntercept(
    '**/graphql',
    (req) => req.body.operationName == 'UpdateReport',
    'updateReport',
    flaggedReport
);

gets converted to:


await conditionalIntercept(
    '**/graphql',
    (req) => req.body.operationName == 'UpdateReport',
    flaggedReport,
    'updateReport',
);


And: 

cy.wait('@updateReport')
    .its('request.body.variables')
    .then((variables) => {
        expect(variables.query.report_number).to.equal(23);
        expect(variables.set).deep.eq({
            flag: true,
            date_modified: now.toISOString(),
            epoch_date_modified: getUnixTime(now),
        });
});

gets converted to:


const updateReportRequest = (await waitForRequest('updateReport'))
const variables = updateReportRequest.postDataJSON().variables;
expect(variables.query.report_number).toBe(23);
expect(variables.set).toEqual({
    flag: true,
    date_modified: now.toISOString(),
    epoch_date_modified: getUnixTime(now),
});



The conditionalIt function has been updated and looks like this:

export function conditionalIt(condition: boolean, description: string, fn: any) {
    if (condition) {
        test(description, fn);
    }
}

If the conditionalIt looks like this:
conditionalIt(!Cypress.env('isEmptyEnvironment') && Cypress.env('e2eUsername') && Cypress.env('e2ePassword'),'test name', () => {
    // test code
});
It should be updated to 
conditionalIt(
    !config.IS_EMPTY_ENVIRONMENT && !!config.E2E_ADMIN_USERNAME && !!config.E2E_ADMIN_PASSWORD,
    'test name',
    async ({ page }) => {
        // test code
    });


The maybeIt function has been updated and looks like this:

export const maybeIt = config.E2E_ADMIN_USERNAME && config.E2E_ADMIN_PASSWORD ? test : test.skip;


For tests that require login:

cy.login(Cypress.env('e2eUsername'), Cypress.env('e2ePassword'));

gets converted to

await login(page, config.E2E_ADMIN_USERNAME, config.E2E_ADMIN_PASSWORD);

The const now = new Date();

    cy.clock(now); gets converted to const now = new Date();

    await page.addInitScript(`{
      Date.now = () => ${now.getTime()};
  }`);

Please prevail the use of Playwright locators (https://playwright.dev/docs/locators) over page.locator
For example instead of page.locator(":has-text('some text')") use page.getByText('some text')
```