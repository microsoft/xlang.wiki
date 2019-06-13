Projections can be categorized by how much of the type system they support, and how richly they map concepts into the target language. Here's a basic taxonomy of projections. Every projection will be a bit unique, and may not fit perfectly into this taxonomy, but it provides a good framework for discussing the goals, development sequencing, or completeness of a projection.

Aside from the categories below, there are a few facets that any projection should take into consideration. The taxonomy below only looks at type system completeness. These factors are orthogonal.
* How natural and familiar are the programming constructs in the target language? Ideally, a projection should map all known Windows Runtime or xlang constructs to corresponding language constructs if they exist. However, a projection may be useful even if it doesn't map anything that might have an equivalent.
* How well does it support threading, lifetime models, etc.? E.g. XAML objects support a [mechanism to coordinate](https://docs.microsoft.com/en-us/windows/desktop/api/windows.ui.xaml.hosting.referencetracker/nn-windows-ui-xaml-hosting-referencetracker-ireferencetrackerhost) with GC's on reference tracking and memory cost of objects.


# RAW ABI (the non-projection)
Both Windows Runtime and xlang type systems transition calls from one language to another using a common understanding of the [ABI](https://github.com/Microsoft/xlang/blob/master/design_notes/XDN01%20-%20A%20Strategy%20for%20Language%20Interoperability.md). The most basic projection you could build involves expressing the ABI in terms of the exact call layout between components. The Windows Runtime C interface definitions and C++ ABI:: types provided in the Windows SDK. These definitions are sufficient to do perform any interaction with Windows Runtime types that you might want to perform. You could even create custom XAML controls this way. However, you'd need to write hundreds of lines of finicky, error-prone code to do what might be accomplished in just a few lines in C# or C++ /WinRT.

Nonetheless, for some projections, the RAW ABI can be an important building block, providing a language-specific mechanism to invoke the underlying functionality from a more sophisticated set of wrappers. This is discussed more in projection architecture. 

# Basic Client Projection
The simplest projection that can be called such is a projection that allows you to instantiate and invoke Windows Runtime or xlang objects. A basic projection would provide natural mappings for all Windows Runtime or xlang basic types, including strings and structures. It would also provide the ability to invoke methods on objects and interfaces, and handle polymorphic types that implement non-exclusive interfaces properly.

Basic client projections, like the Chakra JavaScript projection for the Windows Runtime, do not provide the ability to implement interfaces or implement runtime classes. However, they do typically provide support for simple callbacks via delegates. At the ABI, this is equivalent to implementing an interface. However most object-oriented languages have some notion of a functor or lambda that can be leveraged so that the projection can avoid exposing the more complex task of implementing interfaces.

Basic client projections also often lack the ability to interact with runtime class type hierarchies, which are built using COM aggregation and introduce additional complexity.

# Complete Client Projection
A complete client projection should properly expose the ability to call any method on any runtime class, including those that represent type hierarchies. Note that this is not sufficient to fully implement derived types in XAML, since that requires a projection that supports implementing types.

# Basic implementation projection
This type of projection is the equivalent of the basic client projection, but with the added ability to implement types described in metadata.

# Complete implementation projection
This is equivalent to a complete client projection, with the added ability to implement types that participate in a type hierarchy.

