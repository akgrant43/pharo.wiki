### Inspecting Undeclared References

The following opens a browser on each Undeclared Reference (which can mean a lot of windows being opened):

```smalltalk
SystemNavigation default browseUndeclaredReferences.
```

### Theory

Thanks to Eliot for this explanation on how to manage Undeclared variables:

Cleaning Undeclared arbitrarily is a very bad idea.  Undeclared is where we can find and eliminate Undeclared variables.  Just eliminating them from Undeclared does not solve the problem.  The variables are still referenced in coded.  But when one removes them from Undeclared they become harder to find.

Instead the right solution is

1. to have tests in the standard test suite that check that Undeclared is empty.  If Undeclared is not empty the test should fail.
1.  in any packaging or release process that produces a clean image there should be a check for Undeclared being empty, and the build should fail if it is not empty.
1. Smalltalk programmers should understand how undeclared variables work in Smalltalk:

Variables are declared either in some global pool such as Smalltalk, TextConstants or a class pool (the dictionary holding class variables), or as instance variables of a class, or as arguments and temporary variables of a method.  These are the only variables in the language.  When the compiler sees a variable name it searches for it, first amongst arguments and temporaries, second amongst instance variables, third amongst class variables, fourth amongst the class's imported pools, fifth in globals (Smalltalk) and finally in Undeclared.  If the variable is not found in any of these places then a binding is created in Undeclared and that is used to implement the variable.  So undeclared variables are compiled as globals in Undeclared.

Whenever a variable is declared in a global pool (Smalltalk, a shared pool or a class pool) the compiler checks for a binding in Undeclared and uses that if it exists.  Adding a class declares the class's binding in Smalltalk.  So uses of variables  before they are declared get fixed up on declaration without having to recompile the entire system.  This is how the system manages circularities amongst classes.  A reference to a class that has yet to be installed will be compiled as a reference to a binding in Undeclared.  When the class is installed it is set as the value of the Undeclared binding, and the binding is moved from Undeclared to Smalltalk.

When an instance variable is defined in a class that changes the shape of the class's instances and so the class's methods are recompiled and that will bind any undeclared references to the instance variable correctly.

So an entry in Undeclared is

1. an indication that somewhere there is a missing declaration
1. a place where one can look for references to the undeclared binding (references in the dictionary inspector, and I hope the Glamour inspector, that opens when one inspects Undeclared)
1. a simple mechanism for allowing circular references amongst classes

So under no circumstances remove bindings from Undeclared unless there are no references from code to those bindings.  There is a method that does this:

<code>Undeclared removeUnusedBindings</code>

Full thread: http://forum.world.st/Esteban-s-list-of-blocking-issues-for-release-Pharo-6-0-updated-to-April-03-tp4941067p4941246.html
