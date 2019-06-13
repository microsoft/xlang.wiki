There are now many language projections for the Windows Runtime written by a range of developers inside and outside of Microsoft. They use a variety of strategies and approaches, each suited to the situation. Here's an overview of some of the approaches, as well as their pros and cons.

# Execution Strategies
## Generated Source Artifacts
This is the approach taken by C++ /WinRT. A tool reads source metadata, and produces code in a target programming language. The code defines objects in that language that then call through to the ABI, providing type mapping, wrappers, convenience helper methods, etc.

The biggest disadvantage to this approach is that the metadata needs to come from somewhere. Typically when implementing new types, that's a separate IDL definition. While IDL 3 makes this far simpler than the original MIDL support for defining Windows Runtime types, it's still a separate language to learn & deal with.

The advantage here is that developers get the source artifacts for the mapping. They can step into the code in a debugger, and understand how the projections work.

## Intrinsic Runtime Support
This is the approach .NET Framework took for supporting the Windows Runtime. The CLR understands how to load Windows Runtime metadata, which is a specialization of the [ECMA 335](https://www.ecma-international.org/publications/standards/Ecma-335.htm) metadata format used by .NET. Because the .NET compilers & tools also understand the format, normal C# code can be compiled in such a way that it also presents a Windows Runtime ABI from the same assembly that implements the ABI.

This approach is black magic from an end-user's perspective. Code is being generated behind the scenes, sometimes at runtime as metadata is loaded. This approach also means that the metadata needs to be available at runtime. However, in exchange, there's no need to use new, separate tools or a separate IDL programming language to define types. A Windows Runtime class in C# can be defined & implemented all in one file, which is very convenient and maintainable.

## Intrinsic Compiler Support
This is the C++ /CX approach. Support in the compiler allows the implementation to also be the definition language used to produce metadata. In the case of /CX, since it's compiled code, it also doesn't need the metadata at runtime. Adapters to consume types are generated at compile time. 

While the general approach is viable, C++ /CX suffered from not being natural enough to the C++ developer. Unique Windows Runtime types that had C++ standard equivalents ended up leaking deeply into application code. The lesson here is that if a projection is supported in the compiler, do it in a way that doesn't fundamentally change the prevailing coding practices.

## Generated libraries / binaries
This is the approach used in the development of a new, CLR-independent C# projection, [project cool](https://github.com/microsoft/xlang/tree/devhawk/cool1/src/tool/cool). This approach can be simpler to consume than generated source artifacts, since it doesn't require re-compiling generated artifacts. However, it's only really practical if there's an appropriate binary format that can be used to deliver the artifacts. That makes this approach most suitable to languages that have a portable bytecode representation and well-defined mechanism for calling between compiled assemblies such as .NET or Java.

# Projection Layering

## ABI Invocation

## Type mapping

## Natural Mappings

## The C++ /WinRT Shortcut
Many languages provide a mechanism to expose objects from other programming languages into that language using a C or C++ interop layer. As with the python projection, leveraging the C++ /WinRT projection as a building block can save a lot of effort, because you can skip some of the basic mapping steps from ABI to high-level constructs. E.g. you can generate code to call the runtime class methods rather than focusing on the individual interfaces that make up the runtime class. This also provides many performance optimizations such as factory caching without additional effort.

# Getting Metadata
IDL3 tools exist (or are in development) for Windows Runtime and xlang type systems, and any projection can initially lean on those to get metadata. However, developers often appreciate a single source file solution for defining types. For languages that support a machine-readable definition of types, such as .NET or Java, it's possible to build a tool that can take an .NET or Java compiled bytecode and produce matching metadata and adapter code.

There is no existing standalone example of this approach, though this is approximately how the C# compiler produces Windows Runtime compatible .NET assemblies.