
Examples (undeployed)
---------------------

-   **bundle: org.eclipse.gef.fx.examples**

The examples provided by [Examples](FX-Examples#examples-undeployed) demonstrate how to use the API provided by the [FX](FX#fx) module of [FX](FX). They are not deployed on our update-sites and have to checked out in source (`org.eclipse.gef.fx.examples`) from our [GEF Git repository](https://github.com/eclipse/gef/). In order to have the example plug-in compile properly, all other required GEF bundles will either have to be installed (in a matching version) into your running eclipse platform (if this is used as target), added to a target definition (the target definitions contained in `org.eclipse.gef.target` may be augmented for this purpose), or checked out in source as well. You will also have to install e(fx)clipse in your running eclipse instance and target platform (see [GEF Project Contributor Guide](GEF-Contributor-Guide) for details on how to obtain the sources and setup your workspace). Having prepared everything as outlined before, the standalone example might easily be started by launching one of the following example classes from `org.eclipse.gef.fx.examples` via the context menu ('Run As' -\> 'Java Application').

#### ConnectionSnippet

-   **class [org.eclipse.gef.fx.examples.ConnectionSnippet](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.fx.examples/src/org/eclipse/gef/fx/examples/ConnectionSnippet.java)**

The `ConnectionSnippet` demonstrates the usage of [Connection](FX#connection), including different [IConnectionRouters](FX#iconnectionrouter-straightrouter-orthogonalrouter), as well as of [GeometryNode](FX#geometrynode).

![](images/fx-examples/GEF-FX-Examples-ConnectionSnippet.png "GEF4-FX-Examples-ConnectionSnippet.png")

#### DynamicAnchorShapeSnippet

-   **class [org.eclipse.gef.fx.examples.DynamicAnchorShapeSnippet](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.fx.examples/src/org/eclipse/gef/fx/examples/DynamicAnchorShapeSnippet.java)**

The ` DynamicAnchorShapeSnippet ` visualizes the point computation of [DynamicAnchor](FX#dynamicanchor-icomputationstrategy-projectionstrategy-orthogonalprojectionstrategy-chopboxstrategy) for the different [javafx.scene.shape.Shape](http://docs.oracle.com/javafx/2/api/javafx/scene/shape/Shape.html) implementations.

![](images/fx-examples/GEF-FX-Examples-DynamicAnchorShapeSnippet.png "GEF4-FX-Examples-DynamicAnchorShapeSnippet.png")

#### GeometryNodeSnippet

-   **class [org.eclipse.gef.fx.examples.GeometryNodeSnippet](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.fx.examples/src/org/eclipse/gef/fx/examples/GeometryNodeSnippet.java)**

The `GeometryNodeSnippet` demonstrates usage of [GeometryNode](FX#geometrynode).

![](images/fx-examples/GEF-FX-Examples-FXGeometryNodeSnippet.png "GEF4-FX-Examples-FXGeometryNodeSnippet.png")

#### MouseDragSnippet

-   **class [org.eclipse.gef.fx.examples.MouseDragSnippet](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.fx.examples/src/org/eclipse/gef/fx/examples/MouseDragSnippet.java)**

The `MouseDragSnippet` demonstrates the usage of [IAnchor](FX#ianchor).

![](images/fx-examples/GEF-FX-Examples-FXMouseDragSnippet.png "GEF4-FX-Examples-FXMouseDragSnippet.png")

* * *

Examples.SWT (undeployed)
-------------------------

-   **bundle: org.eclipse.gef.fx.examples.swt**

The examples provided by [Examples.SWT](FX-Examples#examplesswt-undeployed) demonstrate how to use the API provided by the [FX.SWT](FX#fxswt) module of [FX](FX). They are not deployed on our update-sites and have to checked out in source (`org.eclipse.gef.fx.examples.swt`) from our [GEF Git repository](https://github.com/eclipse/gef/). In order to have the example plug-in compile properly, all other required GEF bundles will either have to be installed (in a matching version) into your running eclipse platform (if this is used as target), added to a target definition (the target definitions contained in `org.eclipse.gef.target` may be augmented for this purpose), or checked out in source as well. You will also have to install e(fx)clipse in your running eclipse instance and target platform (see [GEF Project Contributor Guide](GEF-Contributor-Guide) for details on how to obtain the sources and setup your workspace). Having prepared everything as outlined before, the standalone example might easily be started by launching one of the following example classes from `org.eclipse.gef.fx.examples.ui` via the context menu ('Run As' -\> 'Java Application').

#### ButtonFXControlAdapterSnippet

-   **class [org.eclipse.gef.fx.examples.swt.ButtonFXControlAdapterSnippet](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.fx.examples.swt/src/org/eclipse/gef/fx/examples/swt/ButtonFXControlAdapterSnippet.java)**

The `ButtonFXControlAdapterSnippet` demonstrates the usage of [FXControlAdapter](FX#fxcontroladapter).

![](images/fx-examples/GEF-FX-UI-Examples-ButtonFXControlAdapterSnippet.png "GEF4-FX-UI-Examples-ButtonFXControlAdapterSnippet.png")

#### ChangeCursor

-   **class [org.eclipse.gef.fx.examples.swt.ChangeCursor](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.fx.examples.swt/src/org/eclipse/gef/fx/examples/swt/ChangeCursor.java)**

The `ChangeCurser` demonstrates how JavaFX cursors can be manipulated.

![](images/fx-examples/GEF-FX-UI-Examples-ChangeCursor.png "GEF4-FX-UI-Examples-ChangeCursor.png")

#### StyledTextFXControlAdapterSnippet

-   **class [org.eclipse.gef.fx.examples.swt.StyledTextFXControlAdapterSnippet](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.fx.examples.swt/src/org/eclipse/gef/fx/examples/swt/StyledTextFXControlAdapterSnippet.java)**

The `StyledTextFXControlAdapterSnippet` demonstrates the usage of [FXControlAdapter](FX#fxcontroladapter).

![](images/fx-examples/GEF-FX-UI-Examples-StyledTextFXControlAdapterSnippet.png "GEF4-FX-UI-Examples-StyledTextFXControlAdapterSnippet.png")

#### SwtToFXGestureConversionDemo

-   **class [org.eclipse.gef.fx.examples.swt.SwtToFXGestureConversionDemo](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.fx.examples.swt/src/org/eclipse/gef/fx/examples/swt/SwtToFXGestureConversionDemo.java)**

The `SwtToFXGestureConversionDemo` demonstrates the usage of [SwtToFXGestureConverter](FX#swttofxgestureconverter).

![](images/fx-examples/GEF-FX-UI-Examples-SwtToFXGestureConversionDemo.png "GEF4-FX-UI-Examples-SwtToFXGestureConversionDemo.png")
