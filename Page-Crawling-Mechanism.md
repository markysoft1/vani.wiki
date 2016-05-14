# Page Crawling Mechanism
*Vani* provides support for writing a basic page crawler test, which should open specific pages. You must only provide a page handler. These classes will be noticed if a specific page was opened by the crawler. The handler also declares the url patterns for pages, which should be opened by the crawler.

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