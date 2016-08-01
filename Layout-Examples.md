
Examples (undeployed)
---------------------

-   **bundle: org.eclipse.gef.layout.examples**

The examples provided by [Examples](Layout-Examples#examples-undeployed) demonstrate how to use the API provided by [Layout](Layout). They are not deployed on our update-sites and have to checked out in source (`org.eclipse.gef.layout.examples`) from our [GEF Git repository](https://github.com/eclipse/gef/). In order to have the example plug-in compile properly, all other required GEF bundles will either have to be installed (in a matching version) into your running eclipse platform (if this is used as target), added to a target definition (the target definitions contained in `org.eclipse.gef.target` may be augmented for this purpose), or checked out in source as well. You will also have to install e(fx)clipse in your running eclipse instance and target platform (see [GEF Project Contributor Guide](GEF-Contributor-Guide) for details on how to obtain the sources and setup your workspace). Having prepared everything as outlined before, the standalone example might easily be started by launching one of the following example classes from `org.eclipse.gef.layout.examples` via the context menu ('Run As' -\> 'Java Application').

#### CustomLayoutExample

-   **class [org.eclipse.gef.layout.examples.CustomLayoutExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.layout.examples/src/org/eclipse/gef/layout/examples/CustomLayoutExample.java)**

The `CustomLayoutExample` demonstrates how a custom [ILayoutAlgorithm](Layout#ilayoutalgorithm) can be realized.

![](images/layout-examples/GEF-Layout-Examples-CustomLayoutExample.png "GEF4-Layout-Examples-CustomLayoutExample.png")

#### FilterLayoutExample

-   **class [org.eclipse.gef.layout.examples.FilterLayoutExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.layout.examples/src/org/eclipse/gef/layout/examples/FilterLayoutExample.java)**

The `FilterLayoutExample` demonstrates usage of an [ILayoutFilter](Layout#ilayoutfilter).

![](images/layout-examples/GEF-Layout-Examples-FilterLayoutExample.png "GEF4-Layout-Examples-FilterLayoutExample.png")

#### FullyMeshedLayoutExample

-   **class [org.eclipse.gef.layout.examples.FullyMeshedLayoutExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.layout.examples/src/org/eclipse/gef/layout/examples/FullyMeshedLayoutExample.java)**

The `FullyMeshedLayoutExample` demonstrates how the [RadialLayoutAlgorithm](Layout#radiallayoutalgorithm) re-layouts when adding nodes.

![](images/layout-examples/GEF-Layout-Examples-FullyMeshedLayoutExample.png "GEF4-Layout-Examples-FullyMeshedLayoutExample.png")

#### RadialLayoutExample

-   **class [org.eclipse.gef.layout.examples.RadialLayoutExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.layout.examples/src/org/eclipse/gef/layout/examples/RadialLayoutExample.java)**

The `RadialLayoutExample` demonstrates the [RadialLayoutAlgorithm](Layout#radiallayoutalgorithm).

![](images/layout-examples/GEF-Layout-Examples-RadialLayoutExample.png "GEF4-Layout-Examples-RadialLayoutExample.png")

#### SpringLayoutExample

-   **class [org.eclipse.gef.layout.examples.SpringLayoutExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.layout.examples/src/org/eclipse/gef/layout/examples/SpringLayoutExample.java)**

The `SpringLayoutProgressExample` demonstrates the [SpringLayoutAlgorithm](Layout#springlayoutalgorithm).

![](images/layout-examples/GEF-Layout-Examples-SpringLayoutExample.png "GEF4-Layout-Examples-SpringLayoutExample.png")

#### SpringLayoutProgressExample

-   **class [org.eclipse.gef.layout.examples.SpringLayoutProgressExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.layout.examples/src/org/eclipse/gef/layout/examples/SpringLayoutProgressExample.java)**

The `SpringLayoutProgressExample` demonstrates how the [SpringLayoutAlgorithm](Layout#springlayoutalgorithm) internally computes its layout in succeeding steps.

![](images/layout-examples/GEF-Layout-Examples-SpringLayoutProgressExample.png "GEF4-Layout-Examples-SpringLayoutProgressExample.png")

#### SugiyamaLayoutExample

-   **class [org.eclipse.gef.layout.examples.SugiyamaLayoutExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.layout.examples/src/org/eclipse/gef/layout/examples/SugiyamaLayoutExample.java)**

The `SugiyamaLayoutExample` demonstrates the [SugiyamaLayoutAlgorithm](Layout#sugiyamalayoutalgorithm).

![](images/layout-examples/GEF-Layout-Examples-SugiyamaLayoutExample.png "GEF4-Layout-Examples-SugiyamaLayoutExample.png")
