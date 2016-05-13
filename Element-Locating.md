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

Additionally, *Vani* gives you the possibility to use jQuery's selectors. So you are more flexible and jQuery's selectors are better than Selenium's one. 
For example:
```java
 @FindByJQuery("${content.jq.login.password}")
```



