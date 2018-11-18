Pharo provides a confusing number of graphics subsystems to use.  This page provides a high level introduction to some of them.

### Spec

Spec provides a general purpose framework for developing forms based UIs.

Spec currently uses Morphic (see below) to provide it's widgets.  In future it should also support Bloc.

Documentation:

* http://files.pharo.org/books-pdfs/spec/2017-01-23-SpecBooklet.pdf


### Bloc

A replacement low-level graphics API in development.


### Morphic

Morphic is the original graphics subsystem inherited from Squeak, and underlies Spec.


### Glamorous Toolkit (GT)

The GT Inspector and Debugger are both built on top of the GT toolkit.  Most of my (personal use) applications are basically built as extensions to the GT Inspector using GT and Spec.

The Glamorous Toolkit is currently being rebuilt using Bloc, see https://feenk.com/gt/
