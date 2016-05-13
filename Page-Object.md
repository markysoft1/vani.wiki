# Page Object and Fragment Object
## General
If you working with *Vani*, you have to extend the *Vani*'s `PageObject` by your classes, because the framework uses its own root element class `RegionObject`. This class has two subclasses:
- **`FragmentObject`** - represents only a part of a page like a `form` or specific `div` container.
- **`PageObject`** - parent class for all your page object classes

These classes provides useful methods and variables. For example, the `RegionObject` provides you the method and variable `$`, which is a helper for jQuery. So you can easy write `$('#header')`, which looks like in javascript. Moreover, they contain some variable and logic, which is necessary for working and locating by *Vani*.



