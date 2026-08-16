SGX is the cross-platform GUI version of my older (now archived) slideshow applications.

Several years ago, I was asked to create the original [Slidegrid](https://github.com/MV10/slidegrid) program by an event DJ who wanted to surround my [Monkey Hi Hat](https://www.monkeyhihat.com) music visualizer's window with a slideshow of event photos. Slidegrid was a Windows-only application. Later on I switched to Linux full-time and wanted to port Slidegrid, but I had some difficulty dealing with the lack of GUI standardization and the frankly poor state of GUI support within .NET itself. I wrote [Slidegridx](https://github.com/MV10/slidegridx) which was an OpenGL-based cross-platform (hence "x") playback-only program (quite complicated for what it does), but I wasn't happy with the lack of an easy-to-use interface. Recently I started to work with Avalonia and it turns out to be more solid than anything Microsoft is doing with GUIs these days, and SGX is the result.

If you have problems, questions, or ideas, create a Github account and post an [Issue](https://github.com/MV10/sgx/issues). If you're a .NET programmer, pull requests are welcome, but please be sure to test everything on both Linux and Windows. If you aren't equipped to do that, please discuss your fix or idea in an Issue first.

The program is pretty self-explanatory, so I'm afraid there isn't much documentation here.
