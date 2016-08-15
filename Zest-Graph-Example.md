
Graph Example (Standalone, Eclipse UI)
--------------------------------------

The [Graph Example](#Graph_Example_(Standalone,_Eclipse_UI) "wikilink") is provided as a [standalone](#Graph_Example_(Standalone) "wikilink") JavaFX application as well as an [Eclipse UI integration](#Graph_Example_(UI-integration) "wikilink"). It demonstrates all end-user visible features provided by [Zest](Zest).

### Graph Example (Standalone)

-   **bundle: org.eclipse.gef.zest.examples.graph**

The standalone JavaFX application is only indirectly-bundled on our update-site and can better be checked out in source (`org.eclipse.gef.zest.examples.graph`) from our [GEF Git repository](https://github.com/eclipse/gef/). In order to have the example plug-in compile properly, all other required GEF bundles will either have to be installed (in a matching version) into your running eclipse platform (if this is used as target), added to a target definition (the target definitions contained in `org.eclipse.gef.target` may be augmented for this purpose), or checked out in source as well. You will also have to install e(fx)clipse in your running eclipse instance and target platform (see [GEF Project Contributor Guide](GEF-Contributor-Guide) for details on how to obtain the sources and setup your workspace). Having prepared everything as outlined before, the standalone example might easily be started by launching `org.eclipse.gef.zest.examples.graph.ZestGraphExample` via the context menu ('Run As' -\> 'Java Application').

![GEF Zest stand-alone Graph example](images/zest-graph-example/GEFZest.FX-GraphExample.png "GEF Zest stand-alone Graph example")

### Graph Example (UI-integration)

-   **feature: org.eclipse.gef.zest.examples**
-   **bundle: org.eclipse.gef.zest.examples**
-   **bundle: org.eclipse.gef.zest.examples.graph**
-   **bundle: org.eclipse.gef.zest.examples.graph.ui**

The Eclipse UI-integrated version of the [Graph Example](#Graph_Example_(Standalone) "wikilink") can simply be installed from our update-sites. It is accessible via the 'GEF4 Zest Graph Example' view, which can be opened via the *Window -\> Show View -\> Other...* menu, being located in the *Other* category.

<small>Note that, if you are running on Linux with GTK3, you have to force SWT to use the GTK2 API by setting the environment variable SWT\_GTK3 to 0, because of a JavaFX/SWT integration bug ([Bugzilla \#469126](https://bugs.eclipse.org/bugs/show_bug.cgi?id=469126)).</small>

![GEF Zest in Eclipse](images/zest-graph-example/GEFZest.FX.UI-GraphExample.png "GEF Zest in Eclipse")

* * *

Examples (undeployed)
---------------------

-   **bundle: org.eclipse.gef.zest.examples**

The examples provided by [Examples](Zest-Graph-Example#examples-undeployed) demonstrate how to use the API provided by [Zest.FX](Zest#zestfx). They are only indirectly bundled on our update-sites and should better be checked out in source (`org.eclipse.gef.zest.examples`) from our [GEF Git repository](https://github.com/eclipse/gef/). In order to have the example plug-in compile properly, all other required GEF bundles will either have to be installed (in a matching version) into your running eclipse platform (if this is used as target), added to a target definition (the target definitions contained in `org.eclipse.gef.target` may be augmented for this purpose), or checked out in source as well. You will also have to install e(fx)clipse in your running eclipse instance and target platform (see [GEF Project Contributor Guide](GEF-Contributor-Guide) for details on how to obtain the sources and setup your workspace). Having prepared everything as outlined before, the standalone example might easily be started by launching one of the following example classes from `org.eclipse.gef.zest.examples` via the context menu ('Run As' -\> 'Java Application').

#### CustomNodeExample

-   **class [org.eclipse.gef.zest.examples.CustomNodeExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.zest.examples/src/org/eclipse/gef/zest/examples/CustomNodeExample.java)**

![](images/zest-graph-example/GEF-Zest-Examples-CustomNodeExample.png "GEF-Zest-Examples-CustomNodeExample.png")

#### SimpleExample

-   **class [org.eclipse.gef.zest.examples.SimpleExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.zest.examples/src/org/eclipse/gef/zest/examples/SimpleExample.java)**

![](images/zest-graph-example/GEF-Zest-Examples-SimpleExample.png "GEF-Zest-Examples-SimpleExample.png")

* * *

Examples.JFace (undeployed)
---------------------------

-   **bundle: org.eclipse.gef.zest.examples.JFace**

The examples provided by [Examples.JFace](Zest-Graph-Example#examplesjface-undeployed) demonstrate how to use the JFace-API provided by [Zest.FX.JFace](Zest#zestfxjface). They are not deployed on our update-sites and have to checked out in source (`org.eclipse.gef.zest.examples.jface`) from our [GEF Git repository](https://github.com/eclipse/gef/). In order to have the example plug-in compile properly, all other required GEF bundles will either have to be installed (in a matching version) into your running eclipse platform (if this is used as target), added to a target definition (the target definitions contained in `org.eclipse.gef.target` may be augmented for this purpose), or checked out in source as well. You will also have to install e(fx)clipse in your running eclipse instance and target platform (see [GEF Project Contributor Guide](GEF-Contributor-Guide) for details on how to obtain the sources and setup your workspace). Having prepared everything as outlined before, the standalone example might easily be started by launching one of the following example classes from `org.eclipse.gef.zest.examples.jface` via the context menu ('Run As' -\> 'Java Application').

#### JFaceColorsExample

-   **class [org.eclipse.gef.zest.examples.jface.JFaceColorsExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.zest.examples.jface/src/org/eclipse/gef/zest/examples/jface/JFaceColorsExample.java)**

The `JFaceColorsExample` demonstrate how an [org.eclipse.jface.viewers.ILabelProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ILabelProvider.html) implementing [org.eclipse.jface.viewers.IColorProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IColorProvider.html) can be used to set foreground and background colors.

![](images/zest-graph-example/GEF-Zest-Examples-UI-JFaceColorsExample.png "GEF-Zest-Examples-UI-JFaceColorsExample.png")

#### JFaceCustomNodeExample

-   **class [org.eclipse.gef.zest.examples.jface.JFaceCustomNodeExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.zest.examples.jface/src/org/eclipse/gef/zest/examples/jface/JFaceCustomNodeExample.java)**

The `JFaceCustomNodeExample` demonstrates how a custom visual can be provided by exchanging the [NodePart](Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory) and [ZestFxContentPartFactory](Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory).

![](images/zest-graph-example/GEF-Zest-Examples-UI-JFaceCustomNodeExample.png "GEF-Zest-Examples-UI-JFaceCustomNodeExample.png")

#### JFaceEdgeDecorationExample

-   **class [org.eclipse.gef.zest.examples.jface.JFaceEdgeDecorationExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.zest.examples.jface/src/org/eclipse/gef/zest/examples/jface/JFaceEdgeDecorationExample.java)**

The `JFaceEdgeDecorationExample` demonstrates how an [org.eclipse.jface.viewers.ILabelProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ILabelProvider.html) implementing [IGraphAttributesProvider](Zest#igraphattributesprovider) can be used to provide decorations for edges.

![](images/zest-graph-example/GEF-Zest-Examples-UI-JFaceEdgeDecorationExample.png "GEF-Zest-Examples-UI-JFaceEdgeDecorationExample.png")

#### JFaceEdgeRouterExample

-   **class [org.eclipse.gef.zest.examples.jface.JFaceEdgeRouterExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.zest.examples.jface/src/org/eclipse/gef/zest/examples/jface/JFaceEdgeRouterExample.java)**

The `JFaceEdgeRouterExample` demonstrates how an [org.eclipse.jface.viewers.ILabelProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ILabelProvider.html) implementing [IGraphAttributesProvider](Zest#igraphattributesprovider) can be used to change the connection router of edges.

![](images/zest-graph-example/GEF-Zest-Examples-UI-JFaceEdgeRouterExample.png "GEF-Zest-Examples-UI-JFaceEdgeRouterExample.png")

#### JFaceFontsExample

-   **class [org.eclipse.gef.zest.examples.jface.JFaceFontsExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.zest.examples.jface/src/org/eclipse/gef/zest/examples/jface/JFaceFontsExample.java)**

The `JFaceFontsExample` demonstrates how an [org.eclipse.jface.viewers.ILabelProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ILabelProvider.html) implementing [org.eclipse.jface.viewers.IFontProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IFontProvider.html) can be used to change the label font of nodes.

![](images/zest-graph-example/GEF-Zest-Examples-UI-JFaceFontsExample.png "GEF-Zest-Examples-UI-JFaceFontsExample.png")

#### JFaceNestingExample

-   **class [org.eclipse.gef.zest.examples.jface.JFaceNestingExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.zest.examples.jface/src/org/eclipse/gef/zest/examples/jface/JFaceNestingExample.java)**

The `JFaceNestingExample` demonstrates how an [org.eclipse.jface.viewers.IContentProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IContentProvider.html) implementing [IGraphContentProvider](Zest#igraphcontentprovider) can provide nested graphs.

![](images/zest-graph-example/GEF-Zest-Examples-UI-JFaceNestingExample.png "GEF-Zest-Examples-UI-JFaceNestingExample.png")

#### JFaceSimpleExample

-   **class [org.eclipse.gef.zest.examples.jface.JFaceSimpleExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.zest.examples.jface/src/org/eclipse/gef/zest/examples/jface/JFaceSimpleExample.java)**

The `JFaceSimpleExample` demonstrates the basic usage of a [ZestContentViewer](Zest#zestcontentviewer).

![](images/zest-graph-example/GEF-Zest-Examples-UI-JFaceSimpleExample.png "GEF-Zest-Examples-UI-JFaceSimpleExample.png")

#### JFaceTooltipExample

-   **class [org.eclipse.gef.zest.examples.jface.JFaceTooltipExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.zest.examples.jface/src/org/eclipse/gef/zest/examples/jface/JFaceTooltipExample.java)**

The `JFaceTooltipExample` demonstrates how an [org.eclipse.jface.viewers.ILabelProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ILabelProvider.html) implementing [org.eclipse.jface.viewers.IToolTipProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IToolTipProvider.html) can be used to provide tooltips for nodes.

![](images/zest-graph-example/GEF-Zest-Examples-UI-JFaceTooltipExample.png "GEF-Zest-Examples-UI-JFaceTooltipExample.png")
