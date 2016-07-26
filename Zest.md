*Note to non-wiki readers: This documentation is generated from the Eclipse wiki - if you have corrections or additions it would be awesome if you added them in [the original wiki page](https://github.com/eclipse/gef/wiki/Zest)*.

Introduction
------------

The <span style="color:#206FAD">[[Zest|Zest]]</span> component provides support for visualizing [[Graph|Graph]]-based graph models, applying automatic layout as provided by [[Layout|Layout]]. It is internally decomposed into the [[Zest.FX|Zest#zestfx]], [[Zest.FX.JFace|Zest#zestfxjface]], and [[Zest.FX.UI|Zest#zestfxui]] modules. In addition, there is a deployed [Zest Graph Example](GEF/GEF/Zest/Examples#Graph_Example_(Standalone,_Eclipse_UI) "wikilink") as well as some undeployed [<span style="color:#206FAD">Zest Examples</span>](GEF/GEF/Zest/Examples#Examples_(undeployed) "wikilink") and [Zest JFace Examples](GEF/GEF/Zest/Examples#Examples.JFace_(undeployed) "wikilink").

[[images/zest/components.zest.jpeg]]

Zest.FX
-------

-   **feature: org.eclipse.gef.zest.fx**
-   **bundle: org.eclipse.gef.zest.fx**

The [[Zest.FX|Zest#zestfx]] module of [[Zest|Zest]] provides a graph viewer and implements all functionality therefore. It uses JavaFX and [[FX|FX]] for visualization purposes and is internally based on [[MVC|MVC]], and can thus also be used standalone. Integrating with the Eclipse UI is realized by the [[Zest.FX.UI|Zest#zestfxui]] module.

Being based on [[MVC|MVC]], the [[Zest.FX|Zest#zestfx]] module specifies a content model and provides a related controller hierarchy and corresponding JavaFX-based visualizations. Zest.FX is capable of rendering a graph with nodes, (binary) edges, and related labels. A node can contain a (nested) graph. A node visualization is composed of a shape, an icon, a label, and a compartment for nodes and edges of a nested graph (if any). It may also have an external label that can be freely placed. An edge visualization is composed of a curve and source/target decorations. It may have freely placable source label, target label, (center) label, and external (center) label.

The content model is a [[Graph|Graph]] model of which specific attributes are recognized and utilized by [[Zest.FX|Zest#zestfx]] for visualization and layout purposes. A utility class ([[ZestProperties|Zest#zestproperties]]) is provided that can be used to access the visualization-related attributes. Similarly, [[Layout|Layout]] provides a utility class ([[org.eclipse.gef.layout.LayoutProperties|Layout#layoutproperties]]) that can be used to access the layout-related attributes.

Visualization-related attributes specify the to be visualized contents. The appearance is controlled via JavaFX CSS. For this purpose, CSS classes are assigned to the visuals so that an external stylesheet can be used. Additionally, a CSS class, ID, and style can be specified for a graph content element using dedicated [[ZestProperties|Zest#zestproperties]].

[[Zest.FX|Zest#zestfx]] provides content part implementations for the individual graph abstractions, i.e. [[GraphPart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]], [[NodePart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]], and [[EdgePart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]]. Additionally, [[NodeLabelPart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]] and [[EdgeLabelPart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]] are provided as controllers for external node/edge labels. The label parts are anchored to their respective controllers.

In order to implement automatic layout, every content part is accompanied by an [[AbstractLayoutBehavior|Zest#abstractlayoutbehavior-graphlayoutbehavior-nodelayoutbehavior-edgelayoutbehavior]] implementation that is responsible for transferring visualization-related attributes to layout-related attributes (and vice versa) within the content [[Graph|Graph]] model: [[GraphLayoutBehavior|Zest#abstractlayoutbehavior-graphlayoutbehavior-nodelayoutbehavior-edgelayoutbehavior]], [[NodeLayoutBehavior|Zest#abstractlayoutbehavior-graphlayoutbehavior-nodelayoutbehavior-edgelayoutbehavior]], and [[EdgeLayoutBehavior|Zest#abstractlayoutbehavior-graphlayoutbehavior-nodelayoutbehavior-edgelayoutbehavior]].

Furthermore, [[Zest.FX|Zest#zestfx]] provides a [[HidingModel|Zest#hidingmodel]] that maintains a set of currently hidden nodes. The hidden nodes are neither shown, nor taken into account when performing automatic layout. [[AbstractHidingBehavior|Zest#abstracthidingbehavior-nodehidingbehavior-edgehidingbehavior-edgelabelhidingbehavior]] implementations are used to hide/show nodes in response to [[HidingModel|Zest#hidingmodel]] changes. The behaviors also generate [[HiddenNeighborsFeedbackParts|Zest#hiddenneighborsfeedbackpart]] that indicate the number of hidden neighbor nodes. Per default, the user can hide/show nodes using dedicated [[hover handles|Zest#hidehoverhandlepart-showhiddenneighborshoverhandlepart-zestfxhoverhandlepartfactory]], or [[interaction policies|Zest#hidepolicy-showhiddenneighborspolicy-hideontypepolicy-showhiddenneighborsontypepolicy-hidefirstanchorageonclickpolicy-showhiddenneighborsoffirstanchorageonclickpolicy]].

In order to navigate nested/nesting graphs, interaction policies are registered that open a nested/parent graph on double-click ([[OpenNestedGraphOnDoubleClickPolicy|Zest#semanticzoompolicy-opennestedgraphondoubleclickpolicy-openparentgraphondoubleclickpolicy]], [[OpenParentGraphOnDoubleClickPolicy|Zest#semanticzoompolicy-opennestedgraphondoubleclickpolicy-openparentgraphondoubleclickpolicy]]), and a [[SemanticZoomPolicy|Zest#semanticzoompolicy-opennestedgraphondoubleclickpolicy-openparentgraphondoubleclickpolicy]] is registered that carries out zooming and scrolling interactions, so that the user can zoom into and out of (nested) graphs. The viewport of a previously opened graph is stored in the [[NavigationModel|Zest#navigationmodel]] and restored when that graph is opened again.

Besides, a [[TranslateSelectedAndRelocateLabelsOnDragPolicy|Zest#transformlabelpolicy-translateselectedandrelocatelabelsondragpolicy]] is registered so that nodes and labels can be relocated via mouse drag interaction.

<div id="Zest.FX:Root">
</div>
### {Root}

-   **package: org.eclipse.gef.zest.fx**

The [[{Root}|Zest#zestfx:root]] package provides a [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html) ([[ZestFxModule|Zest#zestfxmodule]]) with bindings, as well as a utility class ([[ZestProperties|Zest#zestproperties]]) to work with the visualization and layout attributes/properties recognized by [[Zest|Zest]].

![](GEF-Zest-FX-root.jpg "GEF-Zest-FX-root.jpg")

#### ZestFxModule

The `ZestFxModule` defines various (default) bindings, concerning parts, policies, etc. needed to realize the graph visualization.

#### ZestProperties

`ZestProperties` defines attributes that are associated to graphs, nodes, and edges (of [[Graph|Graph]]), to control the visualization as well as the layout.

The **visualization** is based on the following attribute, which are associated with graphs (g), nodes (n), or edges (e):

-   `SHAPE__N`, [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) (n): Stores the node that is used to display the border and background of the node.
-   `LABEL__NE`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (n, e): Stores the label for the element.
-   `EXTERNAL_LABEL__NE`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (n, e): Stores the external label for the element, which can be freely placed.
-   `ICON__N`, [javafx.scene.image.Image](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/image/Image.html) (n): The image that is displayed next to the node's label.
-   `TOOLTIP__N`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (n): Text, which is shown as a tooltip, i.e. when the mouse hover the node and does not move for a short time.
-   `CURVE__E`, [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) (n): Stores the node that is used to render the stroke of the edge.
-   `SOURCE_LABEL__E`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (e): Stores the source label for the edge.
-   `TARGET_LABEL__E`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (e): Stores the target label for the edge.
-   `SOURCE_DECORATION__E`, [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) (n): Stores the node that is used to render the source decoration of the edge.
-   `TARGET_DECORATION__E`, [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) (n): Stores the node that is used to render the target decoration of the edge.
-   `CSS_CLASS__NE`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (n, e): Stores the CSS class that is assigned to the element.
-   `CSS_ID__NE`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (n, e): Stores the CSS id that is assigned to the element.
-   `SHAPE_CSS_STYLE__N`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (n): Stores the CSS style that is assigned to the shape of this node.
-   `LABEL_CSS_STYLE__NE`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (n, e): Stores the CSS style that is assigned to the [javafx.scene.text.Text](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/text/Text.html) which displays the label of the element.
-   `CURVE_CSS_STYLE__E`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (e): Stores the CSS style that is assigned to the curve of the edge.
-   `SOURCE_LABEL_CSS_STYLE__E`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (e): Stores the CSS style that is assigned to the source label of this edge.
-   `TARGET_LABEL_CSS_STYLE__E`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (e): Stores the CSS style that is assigned to the target label of this edge.
-   `SOURCE_DECORATION_CSS_STYLE__E`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (e): Stores the CSS style that is assigned to the source decoration of this edge.
-   `TARGET_DECORATION_CSS_STYLE__E`, [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) (e): Stores the CSS style that is assigned to the target decoration of this edge.
-   `ROUTER__E`, [[org.eclipse.gef.fx.nodes.IConnectionRouter|FX#iconnectionrouter-straightrouter-orthogonalrouter]] (e): Stores the router that is used to manipulate the waypoints of the edge
-   `INTERPOLATOR__E`, [[org.eclipse.gef.fx.nodes.IConnectionInterpolator|FX#iconnectioninterpolator-polylineinterpolator-polybezierinterpolator]] (e): Stores the interpolator that is used to manipulate the appearance of the edge.
-   `INVISIBLE__NE`, [java.lang.Boolean](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Boolean.html) (n,e): Stores whether this element is to be visual or not.

The **layout** is based on the following attributes, which are associated with graphs (g), nodes (n), or edges (e):

-   `LAYOUT_ALGORITHM__G`, [[org.eclipse.gef.layout.ILayoutAlgorithm|Layout#ilayoutalgorithm]] (g): Stores the algorithm that will be used to layout the nodes and edges of this graph.
-   `LAYOUT_IRRELEVANT__NE`, [java.lang.Boolean](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Boolean.html) (n, e): If set to `true`, this element will not get layed out.
-   `POSITION__N`, [[ org.eclipse.gef.geometry.planar.Point|Geometry#point]] (n) : Stores the position of the node.
-   `SIZE__N`, [[ org.eclipse.gef.geometry.planar.Dimension|Geometry#dimension]] (n): Stores the size of the node.
-   `START_POINT__E`, [[ org.eclipse.gef.geometry.planar.Point|Geometry#point]] (e): Stores the start point of the edge.
-   `END_POINT__E`, [[ org.eclipse.gef.geometry.planar.Point|Geometry#point]] (e): Stores the end point of the edge.
-   `CONTROL_POINTS__E`, List of [[ org.eclipse.gef.geometry.planar.Points|Geometry#point]] (e): Stores the control/way-points of the edge.
-   `LABEL_POSITION__E`, [[ org.eclipse.gef.geometry.planar.Point|Geometry#point]] (e): Stores the position of the label of the edge.
-   `SOURCE_LABEL_POSITION__E`, [[ org.eclipse.gef.geometry.planar.Point|Geometry#point]] (e): Stores the position of the source label of the edge.
-   `TARGET_LABEL_POSITION__E`, [[ org.eclipse.gef.geometry.planar.Point|Geometry#point]] (e): Stores the position of the target label of the edge.

* * * * *

### Behaviors

-   **package: org.eclipse.gef.zest.fx.behaviors**

The [[Behaviors|Zest#behaviors]] package contains specific [[IBehavior|MVC#ibehavior-abstractbehavior]] implementations for exchanging layout information ([[AbstractLayoutBehavior|Zest#abstractlayoutbehavior-graphlayoutbehavior-nodelayoutbehavior-edgelayoutbehavior]], [[NodeLayoutBehavior|Zest#abstractlayoutbehavior-graphlayoutbehavior-nodelayoutbehavior-edgelayoutbehavior]], [[EdgeLayoutBehavior|Zest#abstractlayoutbehavior-graphlayoutbehavior-nodelayoutbehavior-edgelayoutbehavior]]) and the hiding/showing of nodes and related edges ([[AbstractHidingBehavior|Zest#abstracthidingbehavior-nodehidingbehavior-edgehidingbehavior-edgelabelhidingbehavior]], [[NodeHidingBehavior|Zest#abstracthidingbehavior-nodehidingbehavior-edgehidingbehavior-edgelabelhidingbehavior]], [[EdgeHidingBehavior|Zest#abstracthidingbehavior-nodehidingbehavior-edgehidingbehavior-edgelabelhidingbehavior]], [[EdgeLabelHidingBehavior|Zest#abstracthidingbehavior-nodehidingbehavior-edgehidingbehavior-edgelabelhidingbehavior]]).

![](GEF-Zest-FX-behaviors.png "GEF-Zest-FX-behaviors.png")

#### AbstractLayoutBehavior, GraphLayoutBehavior, NodeLayoutBehavior, EdgeLayoutBehavior

The `GraphLayoutBehavior` maintains a [[org.eclipse.gef.layout.LayoutContext|Layout#layoutcontext]], i.e. it is responsible for the creation of such a layout context, updating the layout bounds (based on the corresponding [[GraphPart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]]), and initiating layout passes (based on content or bounds changes). It also registers pre- and post-layout-passes at the [[org.eclipse.gef.layout.LayoutContext|Layout#layoutcontext]], including those of related `NodeLayoutBehavior`s and `EdgeLayoutBehavior`s. The `NodeLayoutBehavior` provides location and size of its corresponding [[NodePart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]] before a layout pass is applied, and, accordingly, copies the location and size from the [[org.eclipse.gef.layout.LayoutContext|Layout#layoutcontext]] to its corresponding [[NodePart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]] afterwards. Afterwards it initiates a refresh of the visualization and updates the external label position, which is ignored by the [[Layout|Layout]] algorithms. The `EdgeLayoutBehavior` does not need to provide layout information, but only refreshes the visualization of its corresponding [[EdgePart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]] after a layout pass, as well updating the positions of external labels. The ` AbstractLayoutBehavior ` provides common functionality for all layout related behaviors.

#### AbstractHidingBehavior, NodeHidingBehavior, EdgeHidingBehavior, EdgeLabelHidingBehavior

The `NodeHidingBehavior`, `EdgeHidingBehavior`, and `EdgeLabelHidingBehavior` react to changes in the [[HidingModel|Zest#hidingmodel]] by hiding/showing the corresponding visuals. In addition, for nodes, a [[HiddenNeighborsFeedbackPart|Zest#hiddenneighborsfeedbackpart]] is created when any neighboring nodes are currently hidden. The `AbstractHidingBehavior` provides common functionality for all hiding related behaviors.

* * * * *

### Models

-   **package: org.eclipse.gef.zest.fx.models**

The [[Models|Zest#models]] package provides viewer models to support hiding of nodes ([[HidingModel|Zest#hidingmodel]]) as well as semantic zooming ([[ NavigationModel|Zest#navigationmodel]]).

![](GEF-Zest-FX-models.png "GEF-Zest-FX-models.png")

#### HidingModel

The `HidingModel` is a viewer model that stores which nodes are currently hidden. Every visible node shows a small marker indicating how many of its neighbors are hidden. You can hide/show nodes using the hover handles, respectively. The visualization is automatically synchronized with the `HidingModel`.

#### NavigationModel

The `NavigationModel` is a viewer model needed to persist viewport configurations. It is used to keep track of all viewports that are passed during nested graph navigation when zooming in and can be used to restore viewports when zooming out again.

* * * * *

### Operations

-   **package: org.eclipse.gef.zest.fx.operations**

The [[Operations|Zest#operations]] package currently provides operations for the hiding (visible) and showing (invisible) nodes, as well as for navigating and manipulating of attributes.

![](GEF-Zest-FX-operations.png "GEF-Zest-FX-operations.png")

#### HideOperation, ShowHiddenNeighboursOperation

The `HideOperation` and `ShowHiddenNeighboursOperation` are used by [[HidePolicy|Zest#hidepolicy-showhiddenneighborspolicy-hideontypepolicy-showhiddenneighborsontypepolicy-hidefirstanchorageonclickpolicy-showhiddenneighborsoffirstanchorageonclickpolicy]] to hide or show nodes. It adds/removes a respective content part to/from the [[HidingModel|Zest#hidingmodel]].

#### NavigateOperation

The `NavigateOperation` is used by the [[SemanticZoomPolicy|Zest#semanticzoompolicy-opennestedgraphondoubleclickpolicy-openparentgraphondoubleclickpolicy]] to realize navigation into and out of nested graphs.

#### ChangeAttributesOperation

The `ChangeAttributesOperation` is a general operation used to change values of attributes of an [[org.eclipse.gef.common.attributes.IAttributeStore|Common#iattributestore]], i.e for a [[Graph|Graph#graph]] model element.

* * * * *

### Parts

-   **package: org.eclipse.gef.zest.fx.parts**

The [[Parts|Zest#parts]] package provides a specific [[org.eclipse.gef.mvc.fx.parts.FXRootPart|MVC#fxrootpart]] which adds support for CSS styling.

![](GEF-Zest-FX-parts-root.png "GEF-Zest-FX-parts-root.png")

It furthermore provides specific [[org.eclipse.gef.mvc.fx.parts.AbstractFXContentPart|MVC#abstractfxcontentpart]] implementations ([[GraphPart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]], [[NodePart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]], [[NodeLabelPart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]], [[EdgePart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]], and [[EdgeLabelPart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]]) to control the visualizations of graphs, nodes, and edges.

![](GEF-Zest-FX-parts-contents.png "GEF-Zest-FX-parts-contents.png")

In addition, it provides specific [[org.eclipse.gef.mvc.fx.parts.AbstractFXHandlePart|MVC#abstractfxhandlepart-abstractfxsegmenthandlepart-fxcirclesegmenthandlepart-fxrectanglesegmenthandlepart-fxsquaresegmenthandlepart]] implementations ([[HideHoverHandlePart|Zest#hidehoverhandlepart-showhiddenneighborshoverhandlepart-zestfxhoverhandlepartfactory]] and [[ShowHiddenNeighborsHoverHandlePart|Zest#hidehoverhandlepart-showhiddenneighborshoverhandlepart-zestfxhoverhandlepartfactory]]) to realize hiding and showing of nodes via hover handles.

![](GEF-Zest-FX-parts-handles.png "GEF-Zest-FX-parts-handles.png")

There is also specific [[AbstractFXFeedbackPart|MVC#abstractfxfeedbackpart-fxhoverfeedbackpart-fxselectionfeedbackpart-fxselectionlinkfeedbackpart]] implementation ([[HiddenNeighborsFeedbackPart|Zest#hiddenneighborsfeedbackpart]]) to indicate feedback for hidden nodes.

![](GEF-Zest-FX-parts-feedback.png "GEF-Zest-FX-parts-feedback.png")

#### ZestFxRootPart

The `ZestFxRootPart` is a specific [[org.eclipse.gef.mvc.fx.parts.FXRootPart|MVC#fxrootpart]] that adds support for CSS styling. In detail, it loads a file with default CSS styles (`STYLES_CSS_FILE`) and applies it as stylesheet to the [javafx.scene.Scene](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Scene.html).

#### GraphPart, NodePart, NodeLabelPart, EdgePart, EdgeLabelPart, ZestFxContentPartFactory

The `GraphPart`, `NodePart`, and `EdgePart` implementations control the visualization of the underlying [[Graph|Graph]] model elements, i.e. graphs, nodes, and edges. The default visualization for nodes (contributed by `NodePart`) consists of a shape Node for background and border, a [javafx.scene.text.Text](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/text/Text.html) for the label, and an [javafx.scene.image.ImageView](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/image/ImageView.html) for the icon. The default visualization for edges (contributed by `EdgePart` consists of a [[ org.eclipse.gef.fx.nodes.Connection|FX#connection]], whose curve node can be exchanged. The external labels of nodes and edges are visualized by [javafx.scene.text.Text](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/text/Text.html)s, which are controlled by `NodeLabelPart` and `EdgeLabelPart` respectively.

The `NodePart` and `EdgePart` assign the following JavaFX CSS classes to its visuals:

-   `"node"` is assigned to the visual of the `NodePart`.
-   `"shape"` is assigned to the shape sub-visual of the `NodePart`.
-   `"label"` is assigned to the label sub-visual of the `NodePart`.
-   `"icon"` is assigned to the icon sub-visual of the `NodePart`.
-   `"edge"` is assigned to the visual of the `EdgePart`.
-   `"curve"` is assigned to the curve sub-visual of the `EdgePart`.
-   `"decoration"` is assigned to the decoration sub-visuals of the `EdgePart`.

#### HideHoverHandlePart, ShowHiddenNeighborsHoverHandlePart, ZestFxHoverHandlePartFactory

The ` HideHoverHandlePart ` and ` ShowHiddenNeighborsHoverHandlePart ` are complementary [[org.eclipse.gef.mvc.fx.parts.AbstractFXSegmentHandlePart|MVC#abstractfxhandlepart-abstractfxsegmenthandlepart-fxcirclesegmenthandlepart-fxrectanglesegmenthandlepart-fxsquaresegmenthandlepart]] implementations that are used as hover handles. Being anchored on a respective [[NodeParts|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]], they react to mouse clicks to perform hiding or showing of nodes.

![Hover handles for hide/show](GEFZest-HidingHoverHandles.png "Hover handles for hide/show")

#### HiddenNeighborsFeedbackPart

The ` HiddenNeighborsFeedbackPart ` is a specific [[org.eclipse.gef.mvc.fx.parts.AbstractFXFeedbackPart|MVC#abstractfxfeedbackpart-fxhoverfeedbackpart-fxselectionfeedbackpart-fxselectionlinkfeedbackpart]] that indicates the number of hidden neighbor nodes via a circle decoration (with a number label).

![Feedback for hidden neighbor nodes](GEFZest-HiddenNeighborsFeedback.png "Feedback for hidden neighbor nodes")

#### ZestFxSelectionHandlePartFactory

The ` ZestFxSelectionHandlePartFactory` is a specific handle part factory that does prevent creation of multi selection handles.

* * * * *

### Policies

-   **package: org.eclipse.gef.zest.fx.policies**

The [[Policies|Zest#policies]] package contains specific [[IPolicy|MVC#ipolicy-abstractpolicy]] implementations for hiding/showing of nodes ([[HideNodePolicy|Zest#hidepolicy-showhiddenneighborspolicy-hideontypepolicy-showhiddenneighborsontypepolicy-hidefirstanchorageonclickpolicy-showhiddenneighborsoffirstanchorageonclickpolicy]], [[HideOnTypePolicy|Zest#hidepolicy-showhiddenneighborspolicy-hideontypepolicy-showhiddenneighborsontypepolicy-hidefirstanchorageonclickpolicy-showhiddenneighborsoffirstanchorageonclickpolicy]], [[ShowHiddenNeighborsOnTypePolicy|Zest#hidepolicy-showhiddenneighborspolicy-hideontypepolicy-showhiddenneighborsontypepolicy-hidefirstanchorageonclickpolicy-showhiddenneighborsoffirstanchorageonclickpolicy]], [[HideFirstAnchorageOnClickPolicy|Zest#hidepolicy-showhiddenneighborspolicy-hideontypepolicy-showhiddenneighborsontypepolicy-hidefirstanchorageonclickpolicy-showhiddenneighborsoffirstanchorageonclickpolicy]], and [[ ShowHiddenNeighborsOfFirstAnchorageOnClickPolicy|Zest#hidepolicy-showhiddenneighborspolicy-hideontypepolicy-showhiddenneighborsontypepolicy-hidefirstanchorageonclickpolicy-showhiddenneighborsoffirstanchorageonclickpolicy]]), dragging external labels ([[TransformLabelPolicy|Zest#transformlabelpolicy-translateselectedandrelocatelabelsondragpolicy]], [[ TranslateSelectedAndRelocateLabelsOnDragPolicy|Zest#transformlabelpolicy-translateselectedandrelocatelabelsondragpolicy]]), and navigating nested graphs via double click ([[ SemanticZoomPolicy|Zest#semanticzoompolicy-opennestedgraphondoubleclickpolicy-openparentgraphondoubleclickpolicy]], [[OpenNestedGraphOnDoubleClickPolicy|Zest#semanticzoompolicy-opennestedgraphondoubleclickpolicy-openparentgraphondoubleclickpolicy]], [[OpenParentGraphOnDoubleClickPolicy|Zest#semanticzoompolicy-opennestedgraphondoubleclickpolicy-openparentgraphondoubleclickpolicy]]).

![](GEF-Zest-FX-policies.png "GEF-Zest-FX-policies.png")

#### HidePolicy, ShowHiddenNeighborsPolicy, HideOnTypePolicy, ShowHiddenNeighborsOnTypePolicy, HideFirstAnchorageOnClickPolicy, ShowHiddenNeighborsOfFirstAnchorageOnClickPolicy

The ` HidePolicy ` and ` ShowHiddenNeighborsPolicy` are transaction policies that are registered as an adapter on [[NodeParts|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]]. They are used by the ` HideOnTypePolicy`, ` ShowHiddenNeighborsOnTypePolicy`, ` HideFirstAnchorageOnClickPolicy`, and ` ShowHiddenNeighborsOfFirstAnchorageOnClickPolicy` interaction policies to realize the hiding and showing of nodes.

#### TransformLabelPolicy, TranslateSelectedAndRelocateLabelsOnDragPolicy

The ` TranslateSelectedAndRelocateLabelsOnDragPolicy ` is a specific [[IFXOnDragPolicy|MVC#ifxondragpolicy]] that enables the positioning of node and edge labels (i.e. [[NodeLabelPart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]] and [[EdgeLabelPart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]]) during mouse drag. It uses the underlying `TransformLabelPolicy` to realize the translate operation.

#### SemanticZoomPolicy, OpenNestedGraphOnDoubleClickPolicy, OpenParentGraphOnDoubleClickPolicy

The `OpenNestedGraphOnDoubleClickPolicy` and `OpenParentGraphOnDoubleClickPolicy` policies implement nested graph navigation via double clicking with the mouse. They both rely on the underlying `SemanticZoomPolicy`, which manipulates the [[NavigationModel|Zest#navigationmodel]] via a [[ NavigateOperation|Zest#navigateoperation]]. The graph of the node where the current graph is nested is opened when the user double clicks in the background (i.e. in a [[ZestFxRootPart|Zest#zestfxrootpart]]), and the nested graph is opened when the user double clicks in a [[NodePart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]] that contains a nested graph.

* * * * *

<div id="Zest.FX:Providers">
</div>
### Providers

-   **package: org.eclipse.gef.zest.fx.providers**

The [[ Providers|Zest#providers]] package contains a specific anchor provider for [[NodeParts|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]].

![](GEF-Zest-FX-providers.png "GEF-Zest-FX-providers.png")

#### NodePartAnchorProvider

The `NodePartAnchorProvider` is a specific [[org.eclipse.gef.mvc.fx.providers.DefaultAnchorProvider|MVC#defaultanchorprovider]] that uses the [[NodePart|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]]'s shape outline.

* * * * *

Zest.FX.JFace
-------------

-   **feature: org.eclipse.gef.zest.fx.jface**
-   **bundle: org.eclipse.gef.zest.fx.jface**

The [[Zest.FX.JFace|Zest#zestfxjface]] module of [[Zest|Zest]] provides a JFace-based API to populate a Zest viewer (i.e. an [[FXViewer|MVC#fxviewer]]).

* * * * *

<div id="Zest.FX.JFace:Root">
</div>
### {Root}

-   **package: org.eclipse.gef.zest.fx.jface**

The [[Root|Zest#zestfxjface:root]] package provides a specific [org.eclipse.jface.viewers.ContentViewer](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ContentViewer.html) ([[ZestContentViewer|Zest#zestcontentviewer]]), related content ([[IGraphContentProvider|Zest#igraphcontentprovider]], and attribute ([[IGraphAttributesProvider|Zest#igraphattributesprovider]]) providers.

![](GEF-Zest-FX-JFace-root.png "GEF-Zest-FX-JFace-root.png")

#### ZestContentViewer

A `ZestContentViewer` is a specific [org.eclipse.jface.viewers.ContentViewer](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ContentViewer.html) that renders an input model as a directed graph, using [[Zest.FX|Zest#zestfx]].

The to be rendered graph is inferred from the input model by means of a [org.eclipse.jface.viewers.IContentProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IContentProvider.html). In the context of a `ZestContentViewer`, the content provider has to implement [[IGraphContentProvider|Zest#igraphcontentprovider]]. The content provider is node-based, i.e. edges are not represented as first level entities, but are only inferred from input objects via `getAdjacentNodes(Object)`.

The visualization of the graph (i.e. of its nodes and edges) can be controlled via a [org.eclipse.jface.viewers.ILabelProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ILabelProvider.html). The `getText(Object)` and `getImage(Object)` of the label provider will be used to infer labels and icons for nodes. In case the label provider implements [org.eclipse.jface.viewers.IColorProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IColorProvider.html), its `getForeground(Object)` will be used to infer the color of the node outline and its label, and `getBackground(Object)` will be used as the node's fill color. In case the label provider implements [org.eclipse.jface.viewers.IFontProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IFontProvider.html), `getFont(Object)` will be used to infer the name, size, and style (bold or italic) of the font, used by the node label. The label provider may furthermore implement [org.eclipse.jface.viewers.IToolTipProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IToolTipProvider.html) in case a tooltip should be shown on hovering the node.

Further, the label provider may implement [[ IGraphAttributesProvider|Zest#igraphattributesprovider]], which allows to provide values for all specified [[ZestProperties|Zest#zestproperties]] for graphs, nodes and edges, via which the visualization can be controlled even more fine-grained. It will overwrite the values returned via the standard label and dedicated provider methods. For edges, this can for instance be used to provide label texts (using the *label*, *external-label*, *source-label*, or *target-label* attribute).

#### IGraphContentProvider

The `IGraphContentProvider` is responsible of returning those input elements (`getNodes()`) that are to be visualized as nodes, and to provide information about which nodes are connected via edges to other nodes. The `IGraphContentProvider` is node-based, i.e. the to be visualized edges are only represented implicitly, by providing the connection target nodes of a node via `getAdjacentNodes(Object)`, and are not explicitly mapped to underlying input elements. It further provides information about nested graphs via `getNestedGraphNodes(Object)`.

#### IGraphAttributesProvider

The ` IGraphAttributesProvider `can be implemented by a label provider to return attributes, i.e. [[ZestProperties|Zest#zestproperties]] for a root graph, as well as for nodes and edges.

* * * * *

Zest.FX.UI
----------

-   **feature: org.eclipse.gef.zest.fx.ui**
-   **bundle: org.eclipse.gef.zest.fx.ui**

The [[Zest.FX.UI|Zest#zestfxui]] module of [[Zest|Zest]] contains Eclipse Workbench UI related graph visualization support. This includes a [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html)] ([[ZestFxUiModule|Zest#zestfxuimodule]]), which augments the bindings of [[ZestFxModule|Zest#zestfxmodule]] to realize the Eclipse Workbench UI integration and an Eclipse view ([[ZestFxUiView|Zest#zestfxuiview]]) to render graphs based on [[Zest.FX|Zest#zestfx]].

* * * * *

<div id="Zest.FX.UI:Root">
</div>
### {Root}

-   **package: org.eclipse.gef.zest.fx.ui**

The [[{Root}|Zest#zestfxui:root]] package provides a [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html) ([[ZestFxUiModule|Zest#zestfxuimodule]]) with bindings related to the Eclipse UI Workbench integration of [[Zest.FX|Zest#zestfx]].

![](GEF-Zest-FX-UI-root.png "GEF-Zest-FX-UI-root.png")

#### ZestFxUiModule

The `ZestFxUiModule` extends [[org.eclipse.gef.mvc.ui.MvcUiModule|MVC#mvcuimodule]] and thus delivers specific bindings related to the integration of [[Zest.FX|Zest#zestfx]] with the Eclipse Workbench UI.

<div id="Zest.FX.UI:Parts">
</div>
### Parts

-   **package: org.eclipse.gef.zest.fx.ui.parts**

The [[Parts|Zest#zestfxui:parts]] package provides an Eclipse [org.eclipse.ui.part.ViewPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/part/ViewPart.html) ([[ZestFxUiView|Zest#zestfxuiview]]) for visualizing graph models.

![](GEF-Zest-FX-UI-parts.png "GEF-Zest-FX-UI-parts.png")

#### ZestFxUiView

`ZestFxUiView` is a specific [[FXView|MVC#fxview]] that can render graphs. It uses the bindings provided by [[ZestFxModule|Zest#zestfxmodule]] and [[ZestFxUiModule|Zest#zestfxuimodule]].

* * * * *

Migration from Zest 1.x to GEF Zest
------------------------------------

[[Zest|Zest]] was mostly written from scratch, replacing the [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) API as well as the provisional Zest 2.x API ([[Zest 2.0 Layout API|Tree-Views-for-Zest]]) that was developed as an intermediate step.

The [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) API consists of two parts:

1.  a Core API for the visualization of graphs, and
2.  a JFace API with specific content and label providers and a viewer dedicated to displaying Zest graphs.

The former has been replaced by [[Zest.FX|Zest#zestfx]] and the latter by [[Zest.FX.UI|Zest#zestfxui]].

* * * * *

### Migration from Zest 1.x Core to GEF Zest.FX

In comparison to the [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) Core API, which is based on SWT/Draw2d visualization and interweaves graph data, layout data, and visuals, [[Zest.FX|Zest#zestfx]] is based on [[MVC|MVC]] and maintains distinct object hierarchies for the graph data (content model), the layout data (layout model), and the visuals. As a result, in order to perform structural changes to the visualized graph, you cannot directly affect the visualization as in [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) Core, but instead modify the underlying graph model which will effect a content synchronization, i.e. update the visualization based on the content changes. Therefore, to transition from [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) Core to [[Zest.FX|Zest#zestfx]], you have to create/modify a [[org.eclipse.gef.graph.Graph|Graph#graph-node-edge]] where previously [org.eclipse.zest.core.widgets.Graph](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/widgets/Graph.html), [org.eclipse.zest.core.widgets.GraphNode](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/widgets/GraphNode.html), and [org.eclipse.zest.core.widgets.GraphConnection](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/widgets/GraphConnection.html) were created/modified.

Since [[Zest.FX|Zest#zestfx]] is based on [[MVC|MVC]], you should be familiar with the mechanisms and concepts of [[MVC|MVC]], which are employed as follows:

-   A [[org.eclipse.gef.mvc.models.ContentModel|MVC#contentmodel]] stores the Graph that is currently rendered.
-   A [[org.eclipse.gef.mvc.parts.IContentPartFactory|MVC#icontentpartfactory]] ([[ZestFxContentPartFactory|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]]) constructs controller objects (content parts) for graphs, nodes, and edges. These are responsible for updating the visualization, synchronizing visualizations with contents, and layout integration.
-   All content parts support an adapter mechanism where you can set/query adapters for distinct keys. Functionality can be added to a content part by setting a corresponding adapter on it. For example, you can enable different interactions (moving nodes via drag, etc.) by setting the corresponding policies as adapters on the content parts.
-   A [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html) ([[ZestFxModule|Zest#zestfxmodule]]) defines bindings for the context of an application. Using this mechanism, you can specify which adapters should be set on the different content parts. For example, the adapter mechanism is used to integrate [[Layout|Layout]] into [[Zest|Zest]].

The [Zest Graph Example](GEF/GEF/Zest/Examples#Graph_Example_(Standalone,_Eclipse_UI) "wikilink") demonstrates best how to use the new API. The example is very simple as the rendered graph is not modified later on. However, it contains everything that is needed for a fully functional example. As you can see when taking a look into the source code, attributes are set on the graph model to specify certain visualization features such as label, tooltip, CSS id, etc. Actually, the whole visualization results from those attributes ([[Visualization Properties|Zest#zestproperties]]).

Some specific [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) core functionalities are implemented differently within [[Zest.FX|Zest#zestfx]]. The corresponding use case scenerios are as follows.

#### Customizing Styles

Many visual features can be specified via JavaFX CSS within [[Zest|Zest]], which would have required either a style provider or a custom figure in previous versions. The CSS styles can be applied to individual elements, or entire classes of elements. There are eight parts of the visualization which can be styled individually (defined by [[ ZestProperties|Zest#zestproperties]]):

-   "shape-css-style"
-   "label-css-style"
-   "external-label-css-style"
-   "curve-css-style"
-   "source-label-css-style"
-   "target-label-css-style"
-   "source-decoration-css-style"
-   "target-decoration-css-style"

#### Customizing Visualizations

Within [[MVC|MVC]], on which [[Zest.FX|Zest#zestfx]] is based, an [[org.eclipse.gef.mvc.parts.IContentPart|MVC#icontentpart-abstractcontentpart]] is responsible of contributing a respective visualization. You can exchange the [[parts|Zest#parts]] provided by [[Zest.FX|Zest#zestfx]] to control nodes and edges, and thereby replace their visualizations. To do so, you have to create a custom [[org.eclipse.gef.mvc.parts.IContentPartFactory|MVC#icontentpartfactory]] (e.g. by subclassing [[ZestFxContentPartFactory|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]]) to create different content parts.

To exchange the original [[ZestFxContentPartFactory|Zest#graphpart-nodepart-nodelabelpart-edgepart-edgelabelpart-zestfxcontentpartfactory]] with your custom implementation, you have to overwrite the respective binding defined within [[ZestFxModule|Zest#zestfxmodule]]. This can easily be achieved by subclassing [[ZestFxModule|Zest#zestfxmodule]] and overriding `bindIContentPartFactory()`. Your custom module has to be handed into the constructor of the [[ZestContentViewer|Zest#zestcontentviewer]], so the specified bindings are evaluated.

The [[JFaceCustomNodeExample|Zest-Examples#jfacecustomnodeexample]] demonstrates this scenario. However, be aware that colors, fonts, borders, and sizes can already be configured via JavaFX CSS and do not require a custom visualization, as outlined in [[Customizing Styles|Zest#customizing-styles]].

#### Modifying graphs

Since you cannot modify the visualization directly, you have to adjust the underlying graph model instead. The [[FullyMeshedLayoutExample|Layout-Examples#fullymeshedlayoutexample]] demonstrates this scenario.

#### Layout filter

Nodes and edges can be marked as layout-irrelevant, meaning they will not get reported to layout algorithms. The [[FilterLayoutExample|Layout-Examples#filterlayoutexample]] demonstrates this scenario.

* * * * *

### Migration from Zest 1.x JFace to GEF Zest.FX.JFace

[[Zest.FX.JFace|Zest#zestfxjface]] consists of a [[ZestContentViewer|Zest#zestcontentviewer]] and related specializations of [org.eclipse.jface.viewers.IContentProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IContentProvider.html) and [org.eclipse.jface.viewers.ILabelProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ILabelProvider.html).

In comparison to the [org.eclipse.zest.core.viewers.GraphViewer](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/viewers/GraphViewer.html) provided by [Zest 1.x](https://www.eclipse.org/gef/zest/index.php), the [[ZestContentViewer|Zest#zestcontentviewer]] is not a [org.eclipse.jface.viewers.StructuredViewer](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/StructuredViewer.html), but a [org.eclipse.jface.viewers.ContentViewer](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ContentViewer.html), which seems to be the more adequate abstraction (as a structured viewer imposes a tree-, list-, or table-based structure, which does not naturally resemble a graph).

#### Content Providers

Probably, the biggest difference between [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) and [[Zest.FX.JFace|Zest#zestfxjface]] is related to content providers. [[Zest.FX|Zest#zestfx]] defines the following ones:

-   The [[IGraphContentProvider|Zest#igraphcontentprovider]] provides all content elements that represent nodes for a flat graph. The edges are inferred via a `getAdjacentNodes(Object)` method. This is the equivalent of the [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) [org.eclipse.zest.core.viewers.IGraphEntityContentProvider](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/viewers/IGraphEntityContentProvider.html). It also covers the functionality of the [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) [org.eclipse.zest.core.viewers.INestedContentProvider](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/viewers/INestedContentProvider.html) through its `getNestedGraphNodes(Object)` method.

Both new content providers are node-oriented, i.e. they provide content elements which represent nodes, not edges. The [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) API additionally defines an [org.eclipse.zest.core.viewers.IGraphEntityRelationshipContentProvider](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/viewers/IGraphEntityRelationshipContentProvider.html) which provides content elements that represent edges. This is not yet covered by [[Zest.FX.JFace|Zest#zestfxjface]].

#### Label Providers

Similar to [Zest 1.x](https://www.eclipse.org/gef/zest/index.php), [[Zest.FX.JFace|Zest#zestfxjface]] is based on the default [org.eclipse.jface.viewers.ILabelProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/ILabelProvider.html).

#### Dedicated Providers for Styles, Tooltip, Colors, Fonts

Most of the custom [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) JFace providers have been replaced with the respective standard JFace providers:

-   The [org.eclipse.zest.core.viewers.IEntityStyleProvider](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/viewers/IEntityStyleProvider.html) provides tooltip, fisheye, border, and color information. These are now provided via [org.eclipse.jface.viewers.IToolTipProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IToolTipProvider.html), [org.eclipse.jface.viewers.IColorProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IColorProvider.html), and the [[attribute provide|Zest#igraphattributesprovider]] (which provides arbitrary attributes for nodes, edges, and graphs). Additionally, the [org.eclipse.jface.viewers.IFontProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/IFontProvider.html) is now supported, which allows to exchange the label font for a node.
-   The old [org.eclipse.zest.core.viewers. IConnectionStyleProvider](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/viewers/IConnectionStyleProvider.html) (and [org.eclipse.zest.core.viewers.IEntityStyleProvider](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/viewers/IEntityStyleProvider.html)) provide style, color, tooltip, connection router, and connection decorator. These are now provided via the [[IGraphAttributeProvider|Zest#igraphattributesprovider]]. It can also be used to overwrite the values returned by a provider for the font, foreground, and background color, which are transferred into equivalent CSS styles.

The following providers have not been migrated, because their corresponding functionality is implemented by means of default [[MVC|MVC]] mechanisms, on which [[Zest.FX|Zest#zestfx]] and thus [[Zest.FX.JFace|Zest#zestfxjface]] are based:

-   The [org.eclipse.zest.core.viewers. ISelfStyleProvider](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/viewers/ISelfStyleProvider.html) provides a custom styling for a node or an edge. This can now be achieved by applying CSS styles as outlined in [[Customizing Styles|Zest#customizing-styles]].
-   The [org.eclipse.zest.core.viewers.IFigureProvider](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/viewers/IFigureProvider.html) provides support for using a custom visualization for a node. This can now be achieved by means of [[MVC|MVC]] mechanisms, i.e. via providing a custom content part, as outlined in [[Customizing Visualizations|Zest#customizing-visualizations]]. Therefore, you can create your own content parts instead of the content parts provided by [[Zest.FX|Zest#zestfx]]. The [[JFaceCustomNodeExample|Zest-Examples#jfacecustomnodeexample]] demonstrates this scenario.

You can find examples on how to use the different providers in the [JFace-API examples](GEF/GEF/Zest/Examples#Examples.JFace_(undeployed) "wikilink").

#### Zooming

Basic support for zooming, which is specifically implemented within [org.eclipse.zest.core.viewers.GraphViewer](http://help.eclipse.org/topic/org.eclipse.zest.doc.isv/reference/api/org/eclipse/zest/core/viewers/GraphViewer.html), is already provided as a base feature of [[MVC.FX|MVC#mvcfx]], on which [[Zest.FX|Zest#zestfx]] and thus also [[Zest.FX.JFace|Zest#zestfxjface]] are based. Within [[MVC|MVC]], a ViewportModel maintains a content transformation which can be modified to zoom in/out of a visualization. [[Zest.FX|Zest#zestfx]] adds a semantic zoom that allows to zoom into nested graphs. That is, when zooming into a nesting node, it will - from a certain zoom level onwards - show the nested contents and will eventually replace the viewer contents with the nested graph.

[[Category: GEF|Category:-GEF]]
