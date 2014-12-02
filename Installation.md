To install/implement dasocks all you have to do is download the associated D files and implement them in your D project.

Place all the modules (*.d) within a folder called "dasocks" which should be placed in your project's root folder.

There are two ways to import dasocks modules into your project.
* Use the package import which imports all modules and their members.
    import dasocks;
* Import each module you want to use individual.
    import dasocks.asynctcpsocket; // Example

To get started you could use example.d which can be found here:
[example.d](https://github.com/BaussProjects/dasocks/wiki/Example.d)

It can be compiled using the following command-line on Windows:
example.d dasocks\asynctcpsocket.d dasocks\asyncthread.d dasocks\error.d dasocks\events.d dasocks\package.d dasocks\packet.d dasocks\states.d dasocks\thread.d dasocks\uid.d -m32 dasocks.exe