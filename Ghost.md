The Ghost framework provides a way to intercept messages sent to a target object.  For an introduction and halting on the next message sent to an object, see http://dionisiydk.blogspot.cz/2016/04/halt-next-object-call.html

To load Ghost:

```
Metacello new
    smalltalkhubUser: 'Pharo' project: 'Ghost';
    configuration: 'Ghost';
    version: #development;
    load: 'ObjectCallHalt'
```
