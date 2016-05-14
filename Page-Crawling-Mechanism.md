# Page Crawling Mechanism
*Vani* provides support for writing a basic page crawler test, which should open specific pages. You must only provide a page handler. These classes will be noticed if a specific page was opened by the crawler. The handler also declares the url patterns for pages, which should be opened by the crawler.

## Usage
### Page Handler
A page handler is called if a specific page was opened. So you can write your code, which should be executed for specific pages. The declaration is similar to *Spring*'s web controllers. There are two annotation for that:
- **`@PageHandler`** - Marks a class as an implementation of a page handler, which should be called by *Vani*
- **`@@UrlMapping`** - Declares a url pattern, for relevants urls opened by page crawler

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
In the above example, you can see, that it's also possible to declare `@UrlMapping` on class-level. So this will define an url prefix. 