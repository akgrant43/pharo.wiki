Plugins for the OpenSmalltalk VM typically consist of two components:

1. A subclass of InterpreterPlugin, named after the plugin and written in Slang that provides the public interface of the plugin, i.e. the primitives supplied by the plugin, and implements some or all of the functionality.
1. Platform specific C files, typically referred to as 'platform support files'.

