Currently, the boilerplate is being setup via [Angular's Internationalization (i18n)](https://angular.io/guide/i18n) functionality to support an **English** and **German** version of the application.

# Using i18n with Angular

- add `i18n` attributes to html-tags to manage their HTML content or add i18n-[attrName] to manage the value of said attribute
- the `ng i18n` command (also provided in `package.json` file) builds, based on configuration specified in `angular.json`, output files that contain all strings marked with _i18n_ tags, which then can be managed and translated in these (xlf)-files
- building the application then takes into account different xlf-files (one per language) and builds multiple sources in the `dist`-directory
  - the Node-application exposes all next to one another, s.t. uri-route (first path; --> *localhost/[2-digit-lang]*) identifies the language

# Adding a new Language

TODO