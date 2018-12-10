Sorting a collection of objects by a property is made simple with SortedFunctions, e.g.:

 ```smalltalk
#('zffz' 'zffa' 'affz' 'affa') sorted: #first ascending
-> #('affz' 'affa' 'zffz' 'zffa')
```

Sorting by multiple criteria is supported:

```smalltalk
#('zffz' 'zffa' 'affz' 'affa') sorted: #first ascending, #last descending
-> #('affz' 'affa' 'zffz' 'zffa')
```

<dl>
<dt>Original Article</dt>
<dd>http://objology.blogspot.cz/2010/11/tag-sortfunctions-redux.html</dd>
<dt>Mailing list discussion</dt>
<dd>http://forum.world.st/about-SortFunctions-tt5010670.html</dd>
</dl>
