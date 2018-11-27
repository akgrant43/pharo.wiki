How to build the Pharo 6 pre-release Virtual Machine:

1. Read Eliot's blog: http://www.mirandabanda.org/cogblog/compiling-the-vm/
* It works on Ubuntu 16.04 using gcc 5.4.0
1. The HowToBuild file is at:<br/>32 bit: oscogvm/build.linux32x86/HowToBuild<br/>64 bit: oscogvm/build.linux64x64/HowToBuild
1. Run: oscogvm/scripts/updateSCCSVersions
1. For Pharo, the build directory is:<br/>32 bit: oscogvm/build.linux32x86/pharo.cog.spur/build<br/>64 bit: oscogvm/build.linux64x64/pharo.cog.spur/build<br/>cd /to/the/build/directory && ./mvm

If you want to build custom plugins, download the latest stable Squeak
VM and image and run VMMaker from there following the instructions at
http://wiki.squeak.org/squeak/2444

Then copy the plugin(s) source in to: oscogvm/platforms/unix/plugins/
and add the plugin(s) to either:
oscogvm/build.linux32x86/pharo.cog.spur/plugins.int
oscogvm/build.linux32x86/pharo.cog.spur/plugins.ext

Then follow the build steps above.
