# Page Marker

_Vani_ supports page markers, which tells that the page is ready for testing. This marker is a Javascript Variable. _Vani_ will wait until this marker is available. 

So you can ensure that the page is ready for testing.

## Usage

Before you can use page markers, you have to configure the following spring bean:
```java
<bean id="pageMarkerHandler" class="org.markysoft.vani.core.locating.PageMarkerHandler">
</bean>
```
The bean allows following configuration options:
* **name** - name of the page marker (default: pageIsReady)
* **timeoutInMillis** - max time to wait until marker is available (default: 30 seconds)

### `@PageMarker`
After declaring the handler, you only have to mark a method with `@PageMarker`.

```java
@PageMarker(value = "pageMarker")
String method2() {
   ...
}

In the above example, after the annotated method is executed, _Vani_ will wait until the variable `pageMarker` is available.