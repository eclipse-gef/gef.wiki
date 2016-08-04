*Note to non-wiki readers: This documentation is generated from the Eclipse wiki - if you have corrections or additions it would be awesome if you added them in [the original wiki page](https://github.com/eclipse/gef/wiki/FX)*.

Introduction
------------

The <span style="color:#4C6084">[FX](FX)</span> component provides useful additions around JavaFX as well as for integrating JavaFX with SWT. It is internally composed out of three modules, namely **[FX](FX#fx)**, **[FX.SWT](FX#fxswt)**, and **[FX.JFace](FX#fxjface)**. There are also a couple of undeployed [FX Examples](FX-Examples#examples-undeployed) and [FX SWT Examples](FX-Examples#examplesswt-undeployed).

![](images/fx/components.fx.jpeg)

* * *

FX
--

The **[FX](FX#fx)** module of [FX](FX) provides enhancements for JavaFX, which can also be used independent of the Eclipse UI, e.g. visual anchors, gesture listeners, a connection implementation, or an IGeometry-based shape implementation.

* * *

<div id="FX:Root">
</div>
### {Root}

The [{Root}](FX#fx:root) package only provides the bundle activator, [FxBundle](FX#fxbundle).

![](images/fx/GEF-FX-root.png "GEF-FX-root.png")

#### FxBundle

The `FxBundle` is the bundle activator.

* * *

### Anchors

-   **package: org.eclipse.gef.fx.anchors**

The [Anchors](FX#anchors) package provides a visual anchor abstraction ([IAnchor](FX#ianchor-abstractanchor-anchorkey)), a related abstract base implementation ([AbstractAnchor](FX#ianchor-abstractanchor-anchorkey)), as well as concrete anchor implementations ([StaticAnchor](FX#staticanchor), [DynamicAnchor](FX#dynamicanchor-icomputationstrategy-projectionstrategy-orthogonalprojectionstrategy-chopboxstrategy)) to manage dynamic positioning of visuals in dependence of others.

![](images/fx/GEF-FX-anchors.png "GEF-FX-anchors.png")

#### IAnchor, AbstractAnchor, AnchorKey

An `IAnchor` is associated with one *anchorage* visual and can provide positions for several *anchored* visuals. Every anchored visual, for which a position should be computed by the anchor, has to be *attached* to the anchor. In order to allow the computation of different positions for the same visual, the anchored is wrapped in an `AnchorKey`, which combines a [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) with a [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) role. For example, imagine a self-loop (an edge that connects a vertex to itself) where the same visual (the edge) is attached to one anchorage (the vertex) with two different roles: the start of the edge, and the end of the edge.

The abstract base implementation `AbstractAnchor` triggers a re-computation for an attached `AnchorKey` when the anchorage visual changes relative to the anchored visual or vice versa. This is realized using a [VisualChangeListener](FX#visualchangelistener). When an `AnchorKey` is detached from an `IAnchor`, no further computations will be performed for that `AnchorKey`.

The anchorage visual and the positions for the anchoreds are managed using JavaFX Properties ([Using JavaFX Properties and Binding](http://docs.oracle.com/javafx/2/binding/jfxpub-binding.htm)), i.e. you can register change listeners and realize bindings based on those properties.

#### StaticAnchor

The `StaticAnchor` is, conceivably, the most simple anchor implementation. It provides an anchor position based on a static reference position (either scene-global, or relative to its anchorage visual). This type of anchor proved itself useful as a placeholder when a position currently does not depend on an anchorage visual, but eventually will.

#### DynamicAnchor, IComputationStrategy, ProjectionStrategy, OrthogonalProjectionStrategy, ChopBoxStrategy

The `DynamicAnchor` support calculation of 'dynamic' positions for anchored visuals, delegating the calculation to a respective `IComputationStrategy`, which can be exchanged.

![](images/fx/GEF-FX-anchors-chopbox.png "GEF-FX-anchors-chopbox.png")

The `IComputationStrategy`'s position computation can be based on an arbitrary number of `Parameter`s, which may either depend on the anchorage visual (static) or on the anchored visual (dynamic). These parameters are maintained by the `DynamicAnchor` and need to be provided by clients. As they are implemented as object properties, their values may simply by provided through JavaFX bindings:

~~~java
  getComputationParameter(AnchorageReferenceGeometry.class).bind(new ObjectBinding<IGeometry>() {
    {
      bind(anchorage.layoutBoundsProperty());
    }
  
    @Override
    protected IGeometry computeValue() {
      return NodeUtils.getShapeOutline(anchorage);
    }
  });
~~~

There are three concrete computation strategies, which may be used in different scenarios. The `ProjectionStrategy` computes the closest projection of a given anchored reference point to a reference anchorage geometry outline (usually the geometric or visual outline). The `ChopBoxStrategy` is a specific projection strategy that computes the intersection between a line through the center of the anchorage reference geometry and the given anchored reference point and the outline of the anchorage reference geometry. The `OrthogonalProjectionStrategy` is another specialization that computes the closest horizontal or vertical projection of the anchored reference point to the anchorage geometry outline.

* * *

### Gestures

-   **package: org.eclipse.gef.fx.gestures**

The [Gestures](FX#gestures) package provides abstractions to compose related atomic JavaFX events into gestures, i.e. [AbstractMouseDragGesture](FX#abstractmousedraggesture), [AbstractPinchSpreadGesture](FX#abstractpinchspreadgesture), [AbstractRotateGesture](FX#abstractrotategesture), and [AbstractScrollGesture](FX#abstractscrollgesture). A gesture is implemented as an abstract class, with different abstract methods for the various parts of the gesture, i.e. `press()`, `drag()`, and `release()` in the case of an [AbstractMouseDragGesture](FX#abstractmousedraggesture). Besides, every gesture provides a `setScene()` method to register/unregister JavaFX event listeners.

![](images/fx/GEF-FX-gestures.png "GEF-FX-gestures.png")

#### AbstractMouseDragGesture

This `AbstractMouseDragGesture` reports mouse press, drag, and release events.

#### AbstractPinchSpreadGesture

This `AbstractPinchSpreadGesture` reports touch pinch and spread events, i.e. moving two fingers towards each other or away from each other.

#### AbstractRotateGesture

This `AbstractRotateGesture` reports touch rotate events, i.e. dragging two fingers around each other.

#### AbstractScrollGesture

This `AbstractScrollGesture` reports scroll events.

* * *

### Listeners

-   **package: org.eclipse.gef.fx.listeners**

The [Listeners](FX#listeners) package provides a [VisualChangeListener](FX#visualchangelistener), which can be used to recognize visual changes of one observed [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) visual relative to an observer visual.

![](images/fx/GEF-FX-listeners.png "GEF-FX-listeners.png")

#### VisualChangeListener

A `VisualChangeListener` examines a visual's bounds-in-local and local-to-parent-transform properties (JavaFX Properties) and reports all related visual changes. A bounds-in-local change occurs when the observed visual's effect, clip, stroke, local transformations, or geometric bounds change. A local-to-parent-transform change occurs when the observed visual undergoes a transformation change. Transformation listeners are registered for all visuals in the hierarchy up to (but excluding) the common parent of observed and a respective observer visual, so that all changes relative to the observer visual are recognized.

The `VisualChangeListener` is realized as an abstract class (similar to the [Gestures](FX#gestures)), which has to be subclassed by clients to provide concrete reactions to the visual changes.

* * *

### Nodes

-   **package: org.eclipse.gef.fx.nodes**

The [Nodes](FX#nodes) package provides

-   an adaptation of an [org.eclipse.gef.geometry.planar.IGeometry](Geometry#igeometry-icurve-ishape-imultishape) to [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html): [GeometryNode](FX#geometrynode).
-   a connection abstraction that is based on [IAnchor](FX#ianchor-abstractanchor-anchorkey): [Connection](FX#connection) as well as related abstractions ([IConnectionRouter](FX#iconnectionrouter-straightrouter-orthogonalrouter) and [IConnectionInterpolator](FX#iconnectioninterpolator-polylineinterpolator-polybezierinterpolator)).
-   a visual to display an image which is overlayed by another image on mouse hover: [HoverOverlayImageView](FX#hoveroverlayimageview).
-   a custom infinite canvas implementation: [InfiniteCanvas](FX#infinitecanvas).
-   utilities (picking nodes, querying the pointer location, transformations): [NodeUtils](FX#nodeutils), [CursorUtils](FX#cursorutils), [Geometry2Shape, Shape2Geometry](FX#geometry2shape-shape2geometry).

![](images/fx/GEF-FX-nodes.png "GEF-FX-nodes.png")

![](images/fx/GEF-FX-nodes-connection.png "GEF-FX-nodes-connection.png")

#### GeometryNode

The `GeometryNode` is a specific [javafx.scene.layout.Region](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/layout/Region.html) that is capable of displaying an [org.eclipse.gef.geometry.planar.IGeometry](Geometry#igeometry-icurve-ishape-imultishape). In contrast to a [javafx.scene.shape.Shape](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/shape/Shape.html) its resizable.

~~~java
  GeometryNode<RoundedRectangle> n = new GeometryNode<>();
  
  // A GeometryNode has the same visible properties like a javafx.scene.shape.Shape...
  n.setFill(Color.RED);
  n.setStrokeWidth(5);
  n.setStrokeType(StrokeType.OUTSIDE);
  
  // ... but it can either be relocated/resized based on the geometry (excluding stroke) ...
  n.setGeometry(new RoundedRectangle(30, 40, 30, 40, 20, 20));
  n.relocateGeometry(50, 60);
  n.resizeGeometry(50, 60);
  
  // ... or based on the layout bounds (including stroke)
  n.relocate(50, 60);
  n.resize(50, 60);
~~~

#### InfiniteCanvas

The `InfiniteCanvas` is an alternative to the [javafx.scene.control.ScrollPane](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/control/ScrollPane.html). It consists of multiple layers: <i>underlay group</i>, <i>scrolled underlay group</i>, <i>content group</i>, <i>scrolled overlay group</i>, <i>overlay group</i>.

The `InfiniteCanvas` determines <i>scrollable bounds</i> and <i>content bounds</i>. Scrollbars will be automatically shown in case the content bounds exceed the canvas bounds.

#### HoverOverlayImageView

The `HoverOverlayImageView` displays a <i>base image</i>, for which a mouse hover effect is realized that displays an <i>overlay image</i> instead of the base image during hovering. Transitioning from one image to the other is done by gradually changing the opacities of both images. In the given example, the base image is the grey X and the overlay image is the red X.

![Base image (grey X)|104px](images/fx/GEF-FX-imageviewhoveroverlay-001.png "Base image (grey X)|104px")

![Overlayed image (red X)|104px](images/fx/GEF-FX-imageviewhoveroverlay-002.png "Overlayed image (red X)|104px")

#### Connection

The `Connection` is an implementation of a connection with two endpoints and an arbitrary number of way-/control-points. One of the endpoints is referred to as the <i>start point</i>, the other one is referred to as the <i>end point</i>. The positions for endpoints and waypoints are computed using anchors, i.e. an `Connection` provides one [AnchorKey](FX#ianchor-abstractanchor-anchorkey) per point and manages one [IAnchor](FX#ianchor-abstractanchor-anchorkey) per point. However, the API also allows directly specifying coordinates for each point, in which case a [StaticAnchor](FX#staticanchor) is created internally.

A `Connection` can have a <i>start decoration</i> and an <i>end decoration</i> which are displayed at the start point, or end point, respectively. Decorations can be used to display an arrow at one end of a connection, for example.

#### IConnectionRouter, StraightRouter, OrthogonalRouter

An `IConnectionRouter` receives the coordinates of all points of the connection (start point, way points, end point) and may insert additional (implicit) points to satisfy certain routing constraints. Currently, two connection routers are provided: 1) the `StraightRouter` (default), and 2) the `OrthogonalRouter`.

#### IConnectionInterpolator, PolylineInterpolator, PolyBezierInterpolator

A `Connection` manages a [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) (a [GeometryNode](FX#geometrynode) by default), which is referred to as the <i>curve node</i>. The updating of the curve node based on the curve's points is delegated to an `IConnectionInterpolator`. It is also responsible for placing the curve's decorations as well as for clipping the decorations. Currently two interpolators are provided: 1) the `PolylineInterpolator` and 2) the `PolyBezierInterpolator`. The first one computes a [org.eclipse.gef.geometry.planar.Polyline](Geometry#polyline) (only straight line segments) from the given points while the second one computes a [org.eclipse.gef.geometry.planar.PolyBezier](Geometry#polybezier) (consecutive Bezier curves with smooth continuity) from the given points.

#### NodeUtils

The `NodeUtils` class contains utility functionality, such as picking nodes at a current position on the scene graph, and performing local-to-parent, local-to-scene, parent-to-local, and scene-to-local transformations of geometries (GEF4 Geometry).

#### CursorUtils

The `CursorUtils` provides utility functions related to cursors. It can be used for querying the current mouse pointer location for for forcing a cursor update.

#### Geometry2Shape, Shape2Geometry

The `Geometry2Shape` and `Shape2Geometry` utility classes provide utilities to infer [Geometry](Geometry) abstractions from a [javafx.scene.shape.Shape](http://docs.oracle.com/javafx/2/api/javafx/scene/shape/Shape.html) and vice versa.

* * *

FX.SWT
------

The **[FX.SWT](FX#fxswt)** module of [FX](FX) provides enhanced support for integrating JavaFX with SWT.

* * *

### Canvas

-   **package: org.eclipse.gef.fx.swt.canvas**

The [Canvas](FX#canvas) package provides a replacement for the [javafx.embed.swt.FXCanvas](http://docs.oracle.com/javafx/2/api/index.html?javafx/embed/swt/FXCanvas.html), adding support for various JavaFX/SWT integration functionality.

![](images/fx/GEF-FX-SWT-canvas.png "GEF-FX-SWT-canvas.png")

#### FXCanvasEx

The `FXCanvasEx` is a replacement for the [javafx.embed.swt.FXCanvas](http://docs.oracle.com/javafx/2/api/index.html?javafx/embed/swt/FXCanvas.html), providing support for various functionality which is missing. The `FXCanvasEx` forwards SWT GestureEvents (touch events) to JavaFX, notifies all SWT FocusListeners (additional to forwarding them to JavaFX), and supports changing the SWT Cursor based on the [javafx.scene.Cursor](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Cursor.html).

#### IFXCanvasFactory

The `IFXCanvasFactory` handles the construction of an [javafx.embed.swt.FXCanvas](http://docs.oracle.com/javafx/2/api/index.html?javafx/embed/swt/FXCanvas.html) to render the JavaFX scene graph.

* * *

### Controls

-   **package: org.eclipse.gef.fx.swt.controls**

The [Controls](FX#controls) package provides a counterpart to the JavaFX/SWT integration, i.e. embedding SWT Controls into a JavaFX scene graph.

![](images/fx/GEF-FX-SWT-controls.png "GEF-FX-SWT-controls.png")

#### FXControlAdapter

The `FXControlAdapter` extends [javafx.scene.layout.Region](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/layout/Region.html) and allows to embed an SWT Control into a JavaFX scene graph. The control will automatically be re-created using an [IControlFactory](FX#icontrolfactory) whenever the JavaFX scene graph changes, and its bounds will be updated whenever the `FXControlAdapter` is resized or relocated.

#### IControlFactory

An `IControlFactory` is responsible for creating an SWT Control (for an [FXControlAdapter](FX#fxcontroladapter)).

#### FXColorPicker, FXSimpleLinearGradientPicker, FXAdvancedLinearGradientPicker

The `FXColorPicker` provides an SWT control which uses the system's [org.eclipse.swt.widgets.ColorDialog](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.swt.widgets.ColorDialog.html) to pick a new JavaFX color.

![](images/fx/GEF-MVC-FX-UI-FXColorPicker-control.jpg "GEF-MVC-FX-UI-FXColorPicker-control.jpg")

The `FXSimpleLinearGradientPicker` provides an SWT control which displays two `FXColorPicker` to specify a simple JavaFX linear gradient.

![](images/fx/GEF-MVC-FX-UI-FXSimpleGradientPicker-control.jpg "GEF-MVC-FX-UI-FXSimpleGradientPicker-control.jpg")

The `FXAdvancedLinearGradientPicker` provides an SWT control which displays/allows the manipulation of an advanced linear gradient (i.e. more than 2 stops).

![](images/fx/GEF-MVC-FX-UI-FXAdvancedGradientPicker-control.jpg "GEF-MVC-FX-UI-FXAdvancedGradientPicker-control.jpg")

* * *

<div id="FX.SWT:Gestures">
</div>
### Gestures

-   **package: org.eclipse.gef.fx.ui.gestures**

The [Gestures](FX#fxswt:gestures) package provides support for the conversion of SWT GestureEvent (touch events) to corresponding JavaFX events when embedding a JavaFX scene graph into an SWT application (via [javafx.embed.swt.FXCanvas](http://docs.oracle.com/javafx/2/api/index.html?javafx/embed/swt/FXCanvas.html)).

![](images/fx/GEF-FX-SWT-gestures.png "GEF-FX-SWT-gestures.png")

#### SWTToFXGestureConverter

The `SWTToFXGestureConverter` can be used to register listeners on an [javafx.embed.swt.FXCanvas](http://docs.oracle.com/javafx/2/api/index.html?javafx/embed/swt/FXCanvas.html) for an automatic conversion of SWT GestureEvents to corresponding JavaFX events ([javafx.scene.input.RotateEvent](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/input/RotateEvent.html), [javafx.scene.input.ScrollEvent](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/input/ScrollEvent.html), [javafx.scene.input.SwipeEvent](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/input/SwipeEvent.html), [javafx.scene.input.ZoomEvent](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/input/ZoomEvent.html)). It is internally used by [FXCanvasEx](FX#fxcanvasex) to transfer gesture events from SWT to JavaFX.

* * *

FX.JFace
--------

The **[FX.JFace](FX#fxjface)** module of [FX](FX) provides enhanced support for integrating JavaFX with JFace.

<div id="FX.JFace:Root">
</div>
### {Root}

The [{Root}](FX#fxjface:root) package provides cell editors and corresponding dialogs to specify JavaFX properties.

![](images/fx/GEF-FX-JFace-root.png "GEF-FX-JFace-root.png")

#### FXPaintCellEditor

The `FXPaintCellEditor` is a [org.eclipse.jface.viewers.DialogCellEditor](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.jface.viewers.DialogCellEditor.html) extension, which displays a currently selected JavaFX Paint and offers a button to change if via an [FXPaintSelectionDialog](FX#fxpaintselectiondialog).

![](images/fx/GEF-MVC-FX-UI-FXFillCellEditor-control.jpg "GEF-MVC-FX-UI-FXFillCellEditor-control.jpg")

#### FXPaintLabelProvider

The `FXPaintLabelProvider` is a [org.eclipse.jface.viewers.LabelProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/viewers/LabelProvider.html) extension, which can be used to display a JavaFX Paint (color or gradient) value. It is used by the [FXPaintPropertyDescriptor](MVC#fxpaintpropertydescriptor).

![](images/fx/GEF-FX-JFace-FXPaintLabelProvider-control.jpg "GEF-FX-JFace-FXPaintLabelProvider-control.jpg")

#### FXPaintSelectionDialog

The `FXPaintSelectionDialog` is a [org.eclipse.jface.dialogs.Dialog](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.jface.dialogs.Dialog.html) extension, which provides a menu to select a JavaFX Paint (color or gradient). It is used by the `FXPaintCellEditor`.

![](images/fx/GEF-MVC-FX-UI-FXFillSelectionDialog-advanced.png "GEF-MVC-FX-UI-FXFillSelectionDialog-advanced.png")

* * *
