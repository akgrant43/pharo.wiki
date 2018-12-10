Lazy Initialisation is a pattern where a variable is left uninitialised (nil) until it's first access.

In Pharo this is typically programmed as, e.g.:

 myVar
 
     ^myVar ifNil: [myVar := self defaultMyVar]

Where the initialisation method naming follows one of:

<dl>
<dt>initialX</dt>
<dd>expected to change value during the lifetime of the object</dd>
<dt>defaultX</dt>
<dd>have an optional value provided at creation, then be static</dd?
<dt>calculateX</dt>
<dd>always be calculated (ie, an instvar used to cache expensive results used</dd>
</dl>

See [http://forum.world.st/Lazy-initialization-patterns-tt4958897.html Lazy Initialization Patterns] for a discussion.
