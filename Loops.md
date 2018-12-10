See any of the introductory books for a description of basic looping in Smalltalk, i.e.

| Method | Description |
| ------ | ----------- |
| do: | Iterate over each member of the collection executing the supplied block |
| collect: | Collect the values returned by the supplied block for each element |
| select: | Select the elements where the supplied block answers true |
| reject: | Inverse of select: |
| detect: | Find the first element where the supplied block answers true |
| inject:into: | Accumulate a running value |

However, sometimes we want to do something similar to the <code>break</code> and <code>continue</code> statements found in other languages.  The following provide a good discussion of the options:

* http://forum.world.st/smalltalk-breaking-out-of-a-loop-td3030926.html
* https://groups.google.com/forum/#!topic/comp.lang.smalltalk/dwR21ILLR2M
* https://www.lukas-renggli.ch/blog/continue-break
