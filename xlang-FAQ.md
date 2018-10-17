### Why are you building xlang and who is it for?
Many teams within and outside Microsoft are finding the need to make their APIs available to a wider range of both platforms and languages. A great example of this is Project Rome, which targets Windows, Linux and Android, as well as numerous programming languages. xlang will enable developers to make their code, written in a language of their choice, available to a wide range of devices and more developers without hand-rolling a fleet of adapters.
 

### Is xlang the same thing as the Windows Runtime?
The Windows Runtime solves a specific problem: enable code written in one programming language to be accessible from many programming languages. The implementation of that solution includes components that are part of the Windows operating system. xlang is a similar system that is not coupled to the Windows OS.
 
### Will xlang include the Windows Runtime APIs?
The scope of the xlang project is only a type system and build tools. The APIs available through this system will depend on what you create with it.

### Does xlang include or require COM, DCOM, or OLE?
xlang is independent from COM, DCOM, and OLE, though it borrows many concepts from COM. A few specific design decisions under consideration may improve interoperability with COM on Windows.

### How is xlang different from SWIG?
SWIG is a great system for accessing C or C++ code from a wide range of languages. It does this by processing header definitions annotated with metadata to produce a wide range of wrappers for different languages. If your goal is to call C or C++ functions from other languages, SWIG might be a great choice. 

xlang maps from any supported language to any number of other supported languages. No C or C++ code is required to either produce or consume functionality, though C++ is fully supported if you would like to use it.

There are many feature differences that could make one a better match for your project. As a simple example, xlang provides support for delegates, events, and asynchronous operations that can call back into code written in the client language. Conversely, SWIG supports more languages. The meaningful differences will change over time. If both meet your needs, you'll need to evaluate for yourself whether specific features make either better suited to your project.
