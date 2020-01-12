The adopted style is [1TBS](http://en.wikipedia.org/wiki/Indent_style#Variant:_1TBS). We never omit braces even if there is only one statement.

All fields, parameters, and local variables which can be marked `final` should use this qualifier. This helps prevent accidental modifications, and any non-final variable might be seen as suspect or dangerous to manipulate as it may be modified asynchronously.

No class prefix (cg, cgeo) should be used.

Javadoc should be used on public methods. Undescribed parameters and return values should be omitted.

No raw threads should be created. cgeo heavily uses [RxJava](https://github.com/ReactiveX/RxJava) which provides nice ways of building asynchronous cancellable actions. The [RxUtils](https://github.com/cgeo/cgeo/blob/master/main/src/cgeo/geocaching/utils/RxUtils.java) class offers some additional utilities.

## Imports order

Imports should either be untouched or put in this order for every Java file in the project:

```
cgeo.*

android.*

androidx.*

java.*

javax.*

everything else
```

Static imports will go under the non static imports within the blocks.

However, a file should not be modified solely for the purpose of fixing imports order.