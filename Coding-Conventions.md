I would suggest that we all agree on some common "Coding Conventions" to e.g. avoid unnecessary large changesets caused by different indentation (space vs. tabs) etc. but also avoid programmatic flaws like "catch all exception handlers".

I would like to ask you to have a look at the Android [Code Style Guidelines for Contributors](http://source.android.com/source/code-style.html). I includes guidelines for coding style (like "Don't Ignore Exceptions", "Don't Catch Generic Exception", etc.) and editing style (like "Use Spaces for Indentation", "Follow Field Naming Conventions"). Especially for the latter there is support in all better IDEs and editors - just make sure that it is configured not to use TABs but use spaces instead.

*What do you think?*

**koem** 

short answer: let's stick to these conventions. 

long answer: We should definately have coding conventions. I hate too long lines, wrong indendation, tabs etc. I don't like all the rules stated in the Android Code Style Guidelines, but what the heck. And we should not be too hard when reviewing other's code.
