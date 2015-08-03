The `web-theme` allows you to create your [own theme](wiki/Create-your-own-theme) to apply on selected WingLongitude projects.

Some Freemarker variables are exposed to the theme template to perform various operations.

Available variables:

| Variable  | Class | Comment|
| --------- | ------| ------ |
| rc |[RequestContex](http://docs.spring.io/spring/docs/current/javadoc-api/org/springframework/web/servlet/support/RequestContext.html)  | used to access message bundle and Locale  |
| Request |[HttpRequestHashModel](http://freemarker.org/docs/api/freemarker/ext/servlet/HttpRequestHashModel.html) | used to access HTTP request object |
| page.otherLanguage |Map\<String,String\> | maps other supported language(s) and the corresponding path to display the current page in the alternate language(s) |