## **The Application Framework**

## **Modules**

The LughSharp core consists of six modules in the form of interfaces that provide a means to interact with the operating system. Supported backends implement these interfaces.

* [Application](https://github.com/biffbaff64/LughSharpFramework/blob/master/LughSharp/Source/IApplication.cs): runs the application and informs an API client about application level events, such as window resizing. Provides logging facilities and querying methods, e.g., memory usage.
* [Files](https://github.com/biffbaff64/LughSharpFramework/blob/master/LughSharp/Source/IFiles.cs): exposes the underlying file system(s) of the platform. Provides an abstraction over different types of file locations on top of a custom file handle system (which does not inter-operate with Java’s File class).
* [Input](https://github.com/biffbaff64/LughSharpFramework/blob/master/LughSharp/Source/IInput.cs): informs the API client of user input such as mouse, keyboard, touch or accelerometer events. Both polling and event driven processing are supported.
* [Net](https://github.com/biffbaff64/LughSharpFramework/blob/master/LughSharp/Source/INet.cs): provides means to access resources via HTTP/HTTPS in a cross-platform way, as well as create TCP server and client sockets.
* [Audio](https://github.com/biffbaff64/LughSharpFramework/blob/master/LughSharp/Source/IAudio.cs): provides means to playback sound effects and streaming music as well as directly accessing audio devices for PCM audio input/output.
* [Graphics](https://github.com/biffbaff64/LughSharpFramework/blob/master/LughSharp/Source/IGraphics.cs): exposes OpenGL and allows querying/setting video modes and similar things.