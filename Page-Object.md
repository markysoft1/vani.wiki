# Page Object and Fragment Object
## General
If you working with *Vani*, you have to extend the *Vani*'s `PageObject` by your classes, because the framework uses its own root element class `RegionObject`. This class has two subclasses:
- **`FragmentObject`** - represents only a part of a page like a `form` or specific `div` container.
- **`PageObject`** - parent class for all your page object classes

These classes provides useful methods and variables. For example, the `RegionObject` provides you the method and variable `$`, which is a helper for jQuery. So you can easy write `$('#header')`, which looks like in javascript. Moreover, they contain some variable and logic, which is necessary for working and locating by *Vani*.

## PageObject
All your page object classes being handled by *Vani* must extends this `PageObject` class. If you want an instance of your class, you only have to annotate the field with `@Page` like in the following example:
```java
@Page
private HomePage homePage;
```

If your page object has a fix url and you want to use the basic implementation of `to`-method, you must provide the url. For that, there are 2 options:
- **@Page** - the annotation has a property named `url` (if you define the url on this way, it will override any declaration in the corresponding `PageObject` class)
```java
@RunWith(SpringJUnit4ClassRunner.class)
public class ContactTest{
 @Page(url = "www.my-app.com/contact.html")
 private ContactPage contactPage;
}
```
- **@PageUrl** - annotates the `PageObject` or a method which returns the corresponding url 
```java
@PageUrl("${config.blogUrl}")
public class HomePage  {

 //or on method level
 @PageUrl
 public String getUrl(){
  return "htttp://www.master-blog.com";
 }
}
```
### `@Startpage`
With the `@Startpage` annotation, *Vani* provides a way to automatically open a specific page before your test method is invoked. So you can save time and code.

Usage:
```java
public class ExampleTest{
 @Page
 @Startpage
 private HomePage home;
}
```

## Fragment Object
The `FragmentObject` class should be used for fragments to reduce code duplication or complexity of `PageObject` classes. The handling of `FragmentObject`s is similar to `WebElement`. You have only to declare the locator for root element of your fragment like in the following example:
```java
public class ContactPage extends PageObject {
 @FindBy(id="${content.id.contactForm}")
 protected ContactForm contactForm;
}
public class ContactForm extends FragmentObject {
 @FindByJQuery("${content.jq.contact.name}")
 private JQueryElement inputName;
}
```
### Conditional Fragments
With *Vani* you can declare multiple implementation for a fragment and declare a condition. For example:
```java
public abstract class UserServiceBox extends FragmentObject {
 public abstract boolean isUserLogged();
 public abstract void login(UserData userData);
 public abstract void logout();
}

@ContentCondition("${content.jq.loginServiceBox}")
public class LoginServiceBox extends UserServiceBox {
 @FindBy(id = "${content.id.login.username}")
 private WebElement inputUsername;

 ...
}

public class LoggedUserServiceBox extends UserServiceBox {
 @FindByJQuery("${content.jq.logoutLink}")
 private JQueryElement logoutLink;
 
 ...
}
```
In the above example, the `LoginServiceBox` will only be used if there is no match for the specified selector. The second implementation `LoggedUserServiceBox ` is the default one.
  
**If you use conditional fragments, it's very important to call `invalidate` when page has changed, because the resolved implementation will be cached.**
