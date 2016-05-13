# Element Locating
## Selenium Selectors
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
## JQuery Selectors
Additionally, *Vani* gives you the possibility to use jQuery's selectors. So you are more flexible and they are more powerful than Selenium's one. 
For example:
```java
 @FindByJQuery("${content.jq.searchInput}")
 private JQueryElement inputSearch;
```
In the above example, we use the `JQueryElement` class as type for our field. It's also possible to use the normal `WebElement` class, because `JQueryElement` is only a subclass of it, which provides some jQuery function counterparts.

The [regex selector](http://james.padolsey.com/javascript/regex-selector-for-jquery/) can also be used in the `@FindByJQuery` annotation. 

For more information about using jQuery, please see [jQuery Integration](https://github.com/markysoft1/vani/wiki/jQuery-integration) or for complete documentation about all [jQuery selectors](https://api.jquery.com/category/selectors/).

## Custom Selectors
If you want to implement an own locating strategy, you have to do following steps:
- Create your Locator-annotation (like `@FindByJQuery`)
- Create your `By` implementation (like `ByJQuery`)
- Create an implementation of `LocatorBuilder` (This class is responsible for creating an instance of your `By` implementation by converting your Locator-annotation. For example see `JQueryLocatorBuilder` implementation).

That's all. You don't have to instantiate the locator builder or registered as spring bean. This will be done by *Vani*


