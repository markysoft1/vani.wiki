# Element Locating and Page Objects
## Element Locating
*Selenium* brings some annotations for declaring specific locating strategy of elements. These are following:
- **FindBys** - allows you to declare multiple selectors at once with *AND* conjunction (all selectors must be fulfilled)
```java
 @FindBys({@FindBy(id = "foo"),
           @FindBy(className = "bar")})
```
- **FindAll** - similar to `FindBys` but it uses *OR* as conjunction (at least one selector must be fulfilled)
```java
 @FindAll({@FindBy(how = How.ID, using = "foo"),
           @FindBy(className = "bar")})
```
- **FindBy** - allows various selectors like `id`, `name`, `className`, `cssSelector`, `tagName`, `xpath` or `linkText`
```java
 @FindBy(id = "foobar")
```

*Vani* supports all of them and provide you the power of springs's placeholder mechanism. For example:
```java
 @FindBy(id = "${content.id.login.username}")
```
### JQuery Selector
Additionally, *Vani* gives you the possibility to use jQuery's selectors. So you are more flexible and they are more powerful than Selenium's one. 
For example:
```java
 @FindByJQuery("${content.jq.searchInput}")
 private JQueryElement inputSearch;
```
In the above example, we use the `JQueryElement` class as type for our field. It's also possible to use the normal `WebElement` class, because `JQueryElement` is only a subclass of it, which provides some jQuery function counterparts.

For more information about using jQuery, please see [jQuery Integration](https://github.com/markysoft1/vani/wiki/jQuery-integration).



