**Quick note:** the preferred style is [1TBS](http://en.wikipedia.org/wiki/Indent_style#Variant:_1TBS). We never omit braces even if there is only one statement.

I would suggest that we all agree on some common "Coding Conventions" to e.g. avoid unnecessary large changesets caused by different indentation (space vs. tabs) etc. but also avoid programmatic flaws like "catch all exception handlers".

I would like to ask you to have a look at the Android [Code Style Guidelines for Contributors](http://source.android.com/source/code-style.html). I includes guidelines for coding style (like "Don't Ignore Exceptions", "Don't Catch Generic Exception", etc.) and editing style (like "Use Spaces for Indentation", "Follow Field Naming Conventions"). Especially for the latter there is support in all better IDEs and editors - just make sure that it is configured not to use TABs but use spaces instead.

*What do you think?*

**koem**:
short answer: let's stick to these conventions. 

long answer: We should definately have coding conventions. I hate too long lines, wrong indendation, tabs etc. I don't like all the rules stated in the Android Code Style Guidelines, but what the heck. And we should not be too hard when reviewing other's code.

**SammysHP:**
I think the Android-coding-conventions are ok. But we should allow several indent-styles (I prefer Allman-style). What I don't like: Their naming-conventions. Normal CamelCase with beginning lowercase for methods and variables, beginning uppercase for classes. Identifier for private/public/... are not necessary. They are defined by keywords and if you use an IDE it will show you this at every occurence.

**blafoo**
What's the prefix for c:geo classes - cg or cgeo ? What about JavaDoc ? I haven't found any JavaDoc for classes yet.

**SammysHP:** The class-prefixes are deprecated and new classes don't have it already. JavaDoc is used in a few new classes, but not yet added for old ones (will be added step for step during refactoring).

**blafoo**
Ok, no prefix at all. What about getters and setters for members ? Most of the members are declared as public and I've found barely getters or setters...

**rsudev:** In the newer stuff you will find getters and setters. I do not know why e.g. the settings are all public and IMHO we should move to private members and getters/setters during refactoring.

**[poll]** http://developer.cgeo.org/viewtopic.php?f=9&t=45