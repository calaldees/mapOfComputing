Graphical User Interfaces
=========================

* See also
    * [[retro-gui]]

* [KDE: The Documentary](https://tube.kockatoo.org/w/fFinNHfanLT7aBEb2B8y4c) 2026?
    * [[open-source]]

* [Uniform](https://github.com/rkaehn/uniform#motivation)
    * A 250kb GUI framework that can use JS or C bindings. Full WASM compiled.
    * The same on all platforms with a tiny tiny footprint.
    * [HN Comments](https://news.ycombinator.com/item?id=50401844)
        * > The problem here is all the OS features are discarded. Can't insert password from password manager because to do so the page would need to access to passwords. Can't use the user dictionary because to do so would be a privacy issue. Doesn't support CJK and other languages that require an input method editor. etc....
          > It also means a platform's features are not duplicated so your app's behavior sticks out as having a different experience from everything else the user does making it frustrating.
          > That said, if you want see an app in WebGL/WASM where the browser is rendering everything there's https://earth.google.com as a high end example. It has most of the issues just mentioned as well as the fact that nothing is selectable by default. Want to copy a name so you can paste it into your search engine of choice. NO! Want to right click on a foreign name to find out how to pronounce it? NO! etc....
        * > This is also the first thing I noticed. Cannot copy with CTRL-C, cannot swipe left to get back (though that might just be a event listener problem), right click menu doesn't show any of my usual options, etc.


Are hard
* [The complexity that lives in the GUI](https://blog.royalsloth.eu/posts/the-complexity-that-lives-in-the-gui/)
    * Possible solutions to state
        * Connect the Box's
        * Lift the state up
        * Message Bus
    * All of these have their downsides. GUI's are hard
* [GUIs should be fully keyboard-driven](https://ckardaris.com/blog/2026/08/28/keyboard-driven-guis.html)

* [Ideas on modernizing the open-source desktop](https://lwn.net/SubscriberLink/1095425/2d9f411252325784/)
    * We have not reach desktop perfection
    * We have not explored what GUI can do with the huge displays we have today
        * Prototype examples of center of the screen used, and many sub-screens at the sides. Maybe the smaller screens could auto transition to widgets.

* [No More Icons In Every Menu By Default](https://blog.jim-nielsen.com/2026/icons-in-every-menu/)
    * Apple tried it, and went back on the guidelines
    * What _icon_ do you put for Monday? It's makes no sense

* [OS Screenshots - though the ages](http://www.typewritten.org/Media/)
    * [[retro-graphics]]

* [guizero](https://lawsie.github.io/guizero/about/) is a Python 3 library for creating simple GUIs
* [PySimpleGUI](https://github.com/PySimpleGUI/PySimpleGUI) - Python GUIs for Humans

* [7GUIs](https://7guis.bradwoods.io/) - 7GUIs defines 7 tasks that represent typical challenges in GUI programming. This site implements the 7 tasks using vanilla [[html]], [[css]] & [[javascript]]

* [You don't need a modal window](https://youdontneedamodalwindow.dev/) - Just make a separate page
* [In Loving Memory of Square Checkbox](https://tonsky.me/blog/checkbox/)
    * 4 decades - checkbox's are square (multiple selection, toggle) - radio (single choice, no deselect) are round
    * Apple now have circle checkbox's - breaking 4 decades of GUI tradition
* [A brief history of Windows scroll bar shortcuts](https://devblogs.microsoft.com/oldnewthing/20260922-00/?p=112719/)
    * SHIFT + click jumps to position
    * > almost nobody uses Win32 scroll bars any more. Everybody uses frameworks that provide their own custom scroll bars.
    * > by the time I learn about a shortcut for scroll bars (Shift+click), the ecosystem has fragmented so much that I can’t even rely on it working.
|Menu option |Mouse |Keyboard|
|-|-|-|
|Scroll Here |Drag thumb to position | ??|
|Top |Drag thumb to start |Home|
|Bottom |Drag thumb to end |End|
|Page Up |Click in upper gutter |PgUp|
|Page Down |Click in lower gutter |PgDn|
|Scroll Up |Click on up-arrow |↑|
|Scroll Down |Click on down-arrow |↓|

todo
----

* [guietta](https://github.com/alfiopuglisi/guietta)
    * A tool for making simple Python GUIs

#electron

GTK
---

[GTK4 for Graphical User Interfaces in NIM](http://ssalewski.de/gtkprogramming.html)


[html]: html.md "html"
[css]: css.md "CSS"
[javascript]: javascript.md "javascript (ECMAScript)"




[retro-graphics]: retro-graphics.md "Retro-Graphics.md"
[retro-gui]: retro-gui.md "Retro GUI"
[open-source]: open-source.md "Open Source"
