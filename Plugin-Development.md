Plugins for the OpenSmalltalk VM typically consist of two components:

# A subclass of InterpreterPlugin, named after the plugin and written in Slang that provides the public interface of the plugin, i.e. the primitives supplied by the plugin, and implements some or all of the functionality.
# Platform specific C files, typically referred to as 'platform support files'.

