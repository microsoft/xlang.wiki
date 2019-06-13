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

## Generated libraries / binaries

# Projection Layering

## ABI Invocation

## Type mapping

## Natural Mappings
