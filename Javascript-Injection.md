# Javascript Injection
*Vani* provides a convenience way to inject Javascript code into testing page. The concept is similar to *spring data*'s interfaces. 

You add your Javascript code by putting new js-file into classpath. After that, you create a new Java interface with some annotations. Finally call the interface methods in your code. *Vani* will take care of the rest.

For only one statement, it is also possible to specified the Javascript code as attribute of the annotation.

## Injection Process
At context startup, all Javascript sources will be loaded. The injection into the page will be done before a method of the js-interface is called. If you don't want, that the whole Javascript source code is always injected before each call,  you have to declare a detection script. This script will be executed to check whether the source must be injected.

After the execution in the browser, the return value will be converted. If you need a custom handling of this value, you can define a type handler with `@JsTypeHandler`.

The call of your Javascript function or code bound to a method of js-interface will be done by a call function. You can define your own function with `@JsCallFunction`.

## Declaration of Javascript interface
After creating Javascript source file, you must tell *Vani* the path to that file. This is done by `@JavaScript(source = "source path")` or `@JavaScript(sources = {"source1","source2"})` when you have multiple files. The path could be declared as filesystem lookup or classpath. For example, *Vani*'s declaration of `JQuery`-interface:
```java
@JavaScript(source = "classpath:jquery-2.2.1.js")
public interface JQuery{
 ...
}
```
Or with mutliple source files and filesystem path:
```java
@JavaScript(sources = {"classpath:org/markysoft/vani/javascript/jquery-2.2.1.js","website/scripts/my.js"})
public interface JQuery{
  ...
}
```
In the second example, the content of `website/scripts/my.js` will be appended to `jquery-2.2.1.js`. The start directory for relative paths, is the current working directory.
**Note:** If you use a classpath, you don't have to specify the fully qualified name except there are more files with some name.

### `@JavaScriptFunction`
This annotation marks a js-interface method as js-function. So the method will be bound to the one of js-script. You can declare the js-source as expression in this annotation or reference a function by providing its name.
```java
@JavaScriptFunction(name = "doSomething")
public String doSomething(WebDriver webDriver);

//the same as the first one (you must only specify the name when it is different from method name)
@JavaScriptFunction
public String doSomething(WebDriver webDriver);

//webDriver instance comes from spring context
@JavaScriptFunction
public String doSomething();

@JavaScriptFunction("alert(arguments[0]);")
public void alert(WebDriver webDriver,String message);
```
If you provide a `WebDriver` instance as parameter for js-interface method, this instance will be used for injecting and executing script. 

## Source Dependencies
A Javascript can depends on other scripts. This means, that these scripts must be injected into the page before the current one is sent. For example, the jquery-interface depends on `VaniUtils`, because of handling *jQuery* elements (a uuid is used by caching). Therefore the `VaniUtils.uuid4()` will be needed:
```java
@JavaScriptDependency(VaniUtils.class)
@JavaScript(source = "classpath:jquery-2.2.1.js")
public interface JQuery {
  ...
} 
```
If a js-interface needs more dependencies, you can define an array of values: 
```java
@JavaScriptDependency({ VaniUtils.class, XhrTracking.class })
```

## Plugins
You can extend the underlying Javascript-source by extending from a plugin-interface. For example, the jquery-interface is extending `JQueryRegexSelectorPlugin` to provide a regex-selector:
```java
@JavaScript(source = "classpath:jquery-regex-selector.js")
public interface JQueryRegexSelectorPlugin {
  ...
} 

@JavaScript(source = "classpath:jquery-2.2.1.js")
public interface JQuery extends JQueryRegexSelectorPlugin {
  ....
}
```
In the above example, the source code of `JQueryRegexSelectorPlugin` will be appended to the one of `JQuery`.

## Call Function
This Javascript function is responsible for executing the function call. Selenium executes Javascript by creating an anonymous Javascript function. All your local variables and functions will be removed after the call is finished except you assign it to global variables.

*Vani* uses following default source for calling your js functions:
```java
return <functionName>.apply(null,arguments);
```

To provide your own call function, you must declare following: 
```java
@JsCallFunction("classpath:<sourceFile>.js")
public String call(@JsFunctionName String functionName,@JsFunctionArguments Object... args);

//example with jQuery call function
//@GlobalReference is only a helper mechanism to support a generic way for jQuery element caching
@JsCallFunction("classpath:vani-jquery-call.js")
public String call(@GlobalReference String reference,@JsFunctionName String functionName,@JsFunctionArguments Object... args);
``` 

JQuery call function source:
```javascript
function(ref,functionName,arguments){
  var target = $('html');
  if(ref && window[ref]){
    target = window[ref];
  }
  var result = target[functionName].apply(target,arguments);
	
  if(result instanceof jQuery){
    var resultRef = 'vani.jqueryCache.' + vani.uuid4();
    window[resultRef] = result;
    return resultRef;
  }
  return result;
}
```
## Detection Script
This Javascript code will be used to check, whether the Javascript source of corresponding js-interface must be injected into current page. If you don't provide such a code, the source will be injected for each js-interface call. For example: 
```java
@JavaScript(source = "classpath:jquery-2.2.1.js")
public interface JQuery {
  @DetectionScript("typeof jQuery !== 'undefined'")
  public boolean isAvailable();
}
```
For each method call of associated js-interface, the detection script will be executed.

## `@JsTypeHandler`
If your js-interface defines a return type, which is not supported by `JavascriptExecutor`, *Vani* tries to find a `TypeHandler`, which is able to convert to the declared return type. 

For example, the jquery interface returns JQueryElement, but the Javascript function returns only the reference as `String` for cached jQuery object. Therefore there must be an implementation for converting to the required type:
```java
@JsTypeHandler
public class JQueryTypeHandler implements TypeHandler<JQueryElement, String> {
  @Autowired
  private JQuery jQuery;

  @Override
  public JQueryElement get(String reference, WebDriver webDriver) {
    JQueryElement result = new JQueryElement(jQuery, webDriver, reference);
    return result;
  }

  @Override
  public Class<JQueryElement> getTargetType() {
    return JQueryElement.class;
  }

  public void setjQuery(JQuery jQuery) {
    this.jQuery = jQuery;
  }
}
```

You have only to implement the `TypeHandler`-interface and annotated it with `@JsTypeHandler`. That's all. All type handlers will be instantiated and registered during spring context startup. 

## Manual JS-Interfaces
Besides the js-interface, you can also write a manual implementation and *Vani* will mix it like with *Spring Data*. To do this, following steps are required:
- create a manual interface and marks it with `@ManualJavaScriptInterface`
- write your implementation of that
- extend your js-interface from manual interface. 

So you can add additional methods to a js-interface, which implementation is declared in a normal class. For example: 
```java
@ManualJavaScriptInterface
public interface ManualSomething{
  String getSecret();
}
 
public class SomethingImpl implements ManualSomething{
  @Autowired
  private WebDriver webDriver;
 
  public String getSecret(){
    ...
  }
}
 
@JavaScript(...)
public interface Something extends ManualSomething{
}
```