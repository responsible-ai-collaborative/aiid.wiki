This [PR #2562 "Support JA locale"](https://github.com/responsible-ai-collaborative/aiid/pull/2562/files) works as an example.

**Follow these steps in order to add a new language to the site:**

- Add the new language code to the available languages `.env` variable `GATSBY_AVAILABLE_LANGUAGES`. E.g.: 
```
GATSBY_AVAILABLE_LANGUAGES=en,es,fr,ja
```

- Add language configuration to the i18n config file `site/gatsby-site/i18n/config.json` E.g.: 
```
  {
    "code": "ja",
    "hrefLang": "ja",
    "name": "Japanese",
    "localName": "日本語",
    "langDir": "ltr",
    "dateFormat": "YYYY/MM/DD"
  }
```

- Add all JSON files with the site UI translations under the folder `site/gatsby-site/i18n/locales/[language code]`. E.g: `site/gatsby-site/i18n/locales/ja/account.json`

- Add Blog posts translations under folder: `site/gatsby-site/blog`. E.g.:
`site/gatsby-site/blog/incident-report-2023-january/index.ja.mdx`.
This won't be mandatory after this [issue](https://github.com/responsible-ai-collaborative/aiid/issues/2545) is resolved.