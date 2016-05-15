# Page Crawling Mechanism
*Vani* provides support for writing a basic page crawler test, which should open specific pages. You must only provide a page handler. These classes will be noticed if a specific page was opened by the crawler. The handler also declares the url patterns for pages, which should be visited by the crawler.

If the start page for crawling doesn't contain any applicable urls, no more pages will be opened and the crawler does nothing. The crawler doesn't open all links on your pages. Only links matching specified patterns are opened.

The crawler remembers visited urls. So the same url is only visited once. If the url contains a jsessionId, it will be ignored for checking whether it was already opened.

The page crawler supports two timing parameter:
- **`vani.pageCrawler.pageLoadWaitSeconds`** - specify the time which should be wait after url is called (Default 1 second)
- **`vani.pageCrawler.pageLoadAjaxSeconds`** - time to wait until no jQuery ajax requests are pending after the above timeout is executed (Default 1 second)

These settings are injected by Spring's `@Value`. To change these parameters, you must declare it in a way, that *spring* can inject it.

## Usage
### Page Handler
A page handler is called if a specific page was opened. So you can write your code, which should be executed for specific pages. The declaration is similar to *Spring*'s web controllers. There are two annotation for that:
- **`@PageHandler`** - Marks a class as an implementation of a page handler, which should be called by *Vani*
- **`@UrlMapping`** - Declares a url pattern, for relevants urls opened by page crawler

```java
@PageHandler
@UrlMapping("${config.blogUrlRegex}")
public class DefaultPageHandler {
  @UrlMapping("/post/")
  public void handleBlogPostPage(BlogPostPage blogPostPage) {
    ....
  }
}
``` 
In the above example, you can see, that it's also possible to declare `@UrlMapping` on class-level. So this will define an url prefix. Furthermore the annotated method gets an instance of `BlogPostPage` when it's called by *Vani*.

**Note:** The value for `@UrlMapping` will always be handled as regular expression!

Your handler method can have various parameters. So you can declare more page objects or fragments. Examples for valid parameter lists:
```java
public void handleWithoutArgs() {
}

//if you want the current url, you can declare a `String` parameter.
//Note: The first `String` parameter will always used for current url
//value would be NULL in the following example
public void handleWithUrl(String url, String value) {
}

public void handleWithUrlAndWebDriver(WebDriver webDriver, String url) {
}

public void handle(TestPage page, WebDriver webDriver, String url) {
}

public void handle(TestFragment frag, WebDriver webDriver, String url) {
}
```
*You will always get a new instance of your `PageObject` or `FragmentObject`.*
### `PageCrawler` class
After you declares your handlers, you must start the crawling. This is done, by injecting the `PageCrawler` class and call one of its `start`-methods. The execution will be done in main thread, so the code after the `start`-statement will invoked as soon as crawling is finished.
For example:
```java
@RunWith(SpringJUnit4ClassRunner.class)
@ContextConfiguration({ "/config/test-context.xml" })
public class BrowsingTest {
  @Page
  @Startpage
  private HomePage homePage;
  @Autowired
  private PageCrawler pageCrawler;

  @Test
  public void browse() {
    ...
    pageCrawler.start();
    ...
  }
}
```
That's all.