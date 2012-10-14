Frequently Asked Questions:

**How do I _____ using Flambe?**

Check out the [[Cookbook]], which lists some common tasks and best practices. The code samples in
the [demo repository] might also be helpful.

**How does the entity-component system work?**

An entity is an object in a game. Entities don't do anything on their own,
components are attached to them to add data and logic. Entities are also
hierarchical -- they can have other entities as children. This hierarchy when
combined with the Sprite component, delivers the familiar Flash-like scene
graph, but with the flexibility of being able to add other types of components.

Some components override each other if they have a common parent class.  Adding
a FillSprite to an entity for example will replace its ImageSprite. That's
because they both extend Sprite. Since Sprite extends Component, anything that
subclasses Sprite will share the "Sprite" namespace. Under the hood, this is
implemented by giving a unique ID to each class that _directly_ extends
Component.

**Does Flambe use NME or target C++?**

No. I think Stage3D performance under AIR is acceptable for most mobile games,
and comes with features that aren't in NME yet (Web views, video, camera). It's
possible an NME/C++ backend could be added as an option in the future, but
adding a C++ backend will mean a lot of time testing and fixing native quirks.
I'd rather spend that time on the HTML5 and Flash targets, and actually shipping
the game I'm working on :)

**How do I do conditional compilation?**

Sometimes you need two builds to be slightly different. The quick and dirty way
is to use the compiler preprocessor: `#if flambe_air foo() #else bar() #end`
will compile to foo() in AIR, and bar() in Flash and HTML5. The clean and
scalable way is to add another build line to your wscript that compiles a
different main class.

[demo repository]: https://github.com/aduros/flambe-demos
