# Setting up your project

* Add a reference to `QuickGraph` to your project. QuickGraph provides a version compatible with .NET 4.6.1 or a .NET Standard 1.3/2.0.
* Most data structures are defined under the `QuickGraph` namespace, algorithms are under the `QuickGraph.Algorithms` namespace.

# Identify the vertex and edge types.

The vertex type can be any type as all QuickGraph datastructure are generic. The edge type must implement the `IEdge<TVertex>` interface:

```cs
class FooVertex {} // custom vertex type
class FooEdge : Edge<FooVertex> [] // custom edge type
class FooGraph : AdjacencyGraph<FooVertex, FooEdge> {} // custom graph type
```

# That's it!

* You can learn more about [[creating graphs|Creating Graphs]], [[walking graphs|Walking Graphs]] or [[mutating graphs|Mutating Graphs]].