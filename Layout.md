*Note to non-wiki readers: This documentation is generated from the Eclipse wiki - if you have corrections or additions it would be awesome if you added them in [the original wiki page](https://github.com/eclipse/gef/wiki/Layout)*.

Introduction
------------

The <span style="color:#7C866A">[Layout](Layout)</span> component provides basic abstractions for layout algorithms and related listeners, as well as a set of layout algorithm implementations. It is internally decomposed into the single **[Layout](Layout#layout)** module. There are also a couple of undeployed [Layout Examples](Layout-Examples).

![](images/layout/components.layout.jpeg)

* * *

Layout
------

-   **feature: org.eclipse.gef.layout**
-   **bundle: org.eclipse.gef.layout**

The [Layout](Layout#layout) module of [Layout](Layout) provides abstractions and related to auto-layout ([{Root}](Layout#layout:root)) as well as concrete layout algorithm implementations([Algorithms](Layout#algorithms)).

* * *

<div id="Layout:Root">
</div>

### {Root}

-   **package: org.eclipse.gef.layout**

The [{Root}](Layout#layout:root) package provides support for automatic layout. Automatic layout is performed by [ILayoutAlgorithm](Layout#ilayoutalgorithm) implementations. Each [ILayoutAlgorithm](Layout#ilayoutalgorithm) is bound to a [LayoutContext](Layout#layoutcontext), which provides all necessary information about *what* is to be layouted and *how*. The *what* is described in terms of a [Graph](Graph) input model. An [ILayoutFilter](Layout#ilayoutfilter) can be used to sort out those graph elements that are (currently) not of relevance for layouting. Details about the *what* can be inferred from *properties* ([LayoutProperties](Layout#layoutproperties)) that can be attributed to all layout abstractions. These can also be used to influence *how* the layout algorithm performs the layout.

![](images/layout/GEF-Layout-layout.png "GEF-Layout-layout.png")

#### ILayoutAlgorithm

`ILayoutAlgorithm` is the base abstraction for all layout algorithm implementations. An `ILayoutAlgorithm` needs a reference to a [LayoutContext](Layout#layoutcontext), which provides information about what is to be layouted in terms of a [Graph](Graph#graph-node-edge), which will have to be attributed in addition with respective properties that are required by the algorithm.

#### LayoutContext

A `LayoutContext` provides the necessary context information needed by an [ILayoutAlgorithm](Layout#ilayoutalgorithm). The `LayoutContext` is the central entry point for clients to trigger layout. It provides the input [Graph](Graph#graph-node-edge) model that indicates *what* is to be layouted, and references the layout algorithm that is to be applied. The `LayoutContext` further supports scheduling *pre-layout-passes* and *post-layout-passes* which are executed before or after applying a layout, respectively. These can, for example, be used to update the information which the `LayoutContext` provides, prior to applying a layout, or transfering information back from the `LayoutContext` to the underlying data model after applying a layout.

When applying a layout, the configured algorithm will evaluate all [Graph](Graph#graph-node-edge) model returned by the `LayoutContext` when computing the layout. If not all model elements of the input model are relevant for layout, an [ILayoutFilter](Layout#ilayoutfilter) can be applied to filter input model elements.

#### ILayoutFilter

An `ILayoutFilter` is used to filter out [Graph](Graph) input elements, so that they are not returned by the context, and therefore, are not layed out. For example, this is how [Zest](Zest) filters out hidden nodes and edges:

~~~java
  // add layout filter for hidden/layout irrelevant elements
  final HidingModel hidingModel = getHost().getRoot().getViewer().getAdapter(HidingModel.class);
  if (hidingModel != null) {
    getLayoutContext().addLayoutFilter(new ILayoutFilter() {
      @Override
      public boolean isLayoutIrrelevant(Edge edge) {
        return Boolean.TRUE.equals(ZestProperties.getLayoutIrrelevant(edge))
               || isLayoutIrrelevant(edge.getSource()) || isLayoutIrrelevant(edge.getTarget());
      }

      @Override
      public boolean isLayoutIrrelevant(org.eclipse.gef.graph.Node node) {
        return Boolean.TRUE.equals(ZestProperties.getLayoutIrrelevant(node)) || hidingModel.isHidden(node);
      }
    });
  }
~~~

#### LayoutProperties

The `LayoutProperties` class defines the layout properties for [Graph](Graph#graph-node-edge), [Node](Graph#graph-node-edge), and [Edge](Graph#graph-node-edge) elements processed by the [ILayoutAlgorithm](Layout#ilayoutalgorithm). The algorithms access these properties to read/write node locations and sizes, among other things.

The following properties are supported for graphs (g), nodes (n), and edges (e):

-   `BOUNDS_PROPERTY`, [org.eclipse.gef.geometry.planar.Rectangle](Geometry#rectangle) (g): Specifies the rectangular area in which nodes can be placed by layout algorithms.
-   `LOCATION_PROPERTY`, [org.eclipse.gef.geometry.planar.Point](Geometry#point) (n): Specifies the node's location.
-   `SIZE_PROPERTY`, [org.eclipse.gef.geometry.planar.Dimension](Geometry#dimension) (n): Specifies the node's size (i.e. width and height).
-   `MOVABLE_PROPERTY`, [java.lang.Boolean](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Boolean.html) (n): Specifies if the location of the node can be changed by layout algorithms.
-   `RESIZABLE_PROPERTY`, [java.lang.Boolean](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Boolean.html) (n): Specifies if the size of the node can be changed by layout algorithms.
-   `ASPECT_RATIO_PROPERTY`, [java.lang.Double](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Double.html) (n): Specifies the node's preferred aspect ratio, i.e. the quotient of its width and height.
-   `WEIGHT_PROPERTY`, [java.lang.Double](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Double.html) (e): Specifies the edge's weight, which can be accessed and interpreted by layout algorithms.

The following code snippet demonstrates how to use `LayoutProperties`:

~~~java
public static void main(String[] args) {
  
  // create graph
  Graph graph = new Graph();
  Node n1 = new Node();
  n1.setGraph(graph);
  Node n2 = new Node();
  n2.setGraph(graph);
  graph.getNodes().addAll(Arrays.asList(new Node[] { n1, n2 }));
  Edge e = new Edge(n1, n2);
  e.setGraph(graph);
  
  // create layout context
  LayoutContext context = new LayoutContext();
  
  // provide the input model
  context.setGraph(graph);
  
  // set layout bounds
  LayoutProperties.setBounds(graph, new Rectangle(0, 0, 100, 100));
  
  // set node layout sizes
  LayoutProperties.setSize(n1, 25, 25);
  LayoutProperties.setSize(n2, 25, 25);

  // set layout algorithm
  context.setLayoutAlgorithm(new SpringLayoutAlgorithm());

  // apply layout
  context.applyLayout(true);

  // read locations after layout
  System.out.println("n1 at " + LayoutProperties.getLocation(n1));
  System.out.println("n2 at " + LayoutProperties.getLocation(n2));

}
~~~

* * *

### Algorithms

-   **package: org.eclipse.gef.layout.algorithms**

The [Algorithms](Layout#algorithms) package provides different implementations of concrete layout algorithms. There are a couple of simple algorithms that arrange nodes in a grid ([GridLayoutAlgorithm](Layout#gridlayoutalgorithm)), a single column or row ([BoxLayoutAlgorithm](Layout#boxlayoutalgorithm)), or which simply prevent overlapping of nodes ([HorizontalShiftLayoutAlgorithm](Layout#horizontalshiftlayoutalgorithm)).

![](images/layout/GEF-Layout-algorithms-simple.png "GEF-Layout-algorithms-simple.png")

There are also tree-based algorithms that arrange nodes in a classical ([TreeLayoutAlgorithm](Layout#treelayoutalgorithm)) or radial tree ([RadialLayoutAlgorithm](Layout#radiallayoutalgorithm)), as well as a dedicated algorithm that optimizes folding and unfolding of sub-trees based on the available size ([SpaceTreeLayoutAlgorithm](Layout#spacetreelayoutalgorithm)).

![](images/layout/GEF-Layout-algorithms-treebased.png "GEF-Layout-algorithms-treebased.png")

Last, there is the implementation ([SugiyamaLayoutAlgorithm](Layout#sugiyamalayoutalgorithm)) of a rank-based algorithm as published by Kozo Sugiyama, Shojiro Tagawa, and Mitsuhiko Toda in their paper about [Methods for Visual Understanding of Hierarchical System Structures](http://ieeexplore.ieee.org/xpl/abstractAuthors.jsp?arnumber=4308636).

![](images/layout/GEF-Layout-algorithms-sugiyama.png "GEF-Layout-algorithms-sugiyama.png")

#### GridLayoutAlgorithm

A `GridLayoutAlgorithm` is a simple layout algorithm that places all elements into a grid, where the number of columns and rows is computed by the algorithm.

#### BoxLayoutAlgorithm

A `BoxLayoutAlgorithm` is a simple layout algorithm that places all elements in a single column or row, depending on a specifiable orientation.

#### SpringLayoutAlgorithm

![](images/layout/GEF-Layout-spring.png "GEF-Layout-spring.png")

#### HorizontalShiftLayoutAlgorithm

A `HorizontalShiftLayoutAlgorithm` is a simple layout algorithm that shifts overlapping nodes to the right.

#### TreeLayoutAlgorithm

The `TreeLayoutAlgorithm` is a simple algorithm to arrange nodes in a layered, tree-like layout.

![](images/layout/Zest-tree-layout-dag.png "Zest-tree-layout-dag.png")

#### RadialLayoutAlgorithm

The `RadialLayoutAlgorithm` lays out a tree in a circular fashion, where the roots are located in the center.

![](images/layout/GEF-Layout-radial.png "GEF-Layout-radial.png")

#### SpaceTreeLayoutAlgorithm

The `SpaceTreeLayoutAlgorithm` keeps track of node positions all the time, always trying to form a nice tree structure. This means movement of nodes with the mouse is somehow restricted (you can move a node within its current layer, but only if it doesn't cause nodes to be pushed out of the graph area.

![](images/layout/Zest-tree-layout-spacetree.png "Zest-tree-layout-spacetree.png")

#### SugiyamaLayoutAlgorithm

The `SugiyamaLayoutAlgorithm` lays out nodes in ranks. Its an implementation of the algorithm published by Kozo Sugiyama, Shojiro Tagawa, and Mitsuhiko Today in their paper about [Methods for Visual Understanding of Hierarchical System Structures](http://ieeexplore.ieee.org/xpl/abstractAuthors.jsp?arnumber=4308636).

![](images/layout/GEF-Layout-sugiyama.png "GEF-Layout-sugiyama.png")

* * *

Migration from Zest 1.x to GEF Layout
--------------------------------------

The layout API that was part of Zest 1.x has been migrated into the [Layout](Layout) component, where it has been reworked (see [\#372365](https://bugs.eclipse.org/bugs/show_bug.cgi?id=372365), [\#469472](https://bugs.eclipse.org/bugs/show_bug.cgi?id=469472), [\#484421](https://bugs.eclipse.org/bugs/show_bug.cgi?id=484421), and [\#491097](https://bugs.eclipse.org/bugs/show_bug.cgi?id=491097) for details).

### Custom Layouts

To define custom layouts, instead of extending *AbstractLayoutAlgorithm* implement *ILayoutAlgorithm* (see example below and full code in [CustomLayoutExample.java](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.layout.examples/src/org/eclipse/gef/layout/examples/CustomLayoutExample.java) in the examples bundle).

~~~java
  ILayoutAlgorithm layoutAlgorithm = new ILayoutAlgorithm() {
    private LayoutContext context;

    @Override
    public void applyLayout(boolean clean) {
      Node[] entitiesToLayout = context.getNodes();
      int totalSteps = entitiesToLayout.length;
      double distance = LayoutProperties.getBounds(context.getGraph()).getWidth() / totalSteps;
      int xLocation = 0;

      for (int currentStep = 0; currentStep < entitiesToLayout.length; currentStep++) {
        Node layoutEntity = entitiesToLayout[currentStep];
        LayoutProperties.setLocation(layoutEntity, new Point(xLocation,0));
        xLocation += distance;
      }
    }

    @Override
    public LayoutContext getLayoutContext() {
      return context;
    }

    @Override
    public void setLayoutContext(LayoutContext context) {
      this.context = context;
    }
  };
~~~
