*Note to non-wiki readers: This documentation is generated from the Eclipse wiki - if you have corrections or additions it would be awesome if you added them in [the original wiki page](https://github.com/eclipse/gef/wiki/MVC)*.

Introduction
------------

The <span style="color:#05124E">[MVC](MVC)</span> component provides support for building up graphical editors and views based on a model-view-controller architecture and is the intended replacement for [GEF (MVC) 3.x](https://www.eclipse.org/gef/gef_mvc/index.php). It is internally composed out of two modules, which provide JavaFX-specific abstractions (**[MVC.FX](MVC.FX#mvcfx)**) and a related Eclipse UI-integration (**[MVC.FX.UI](MVC.FX#mvcfxui)**). In addition there is a deployed [MVC Logo Example](GEF/GEF/MVC/Examples#Logo_Example_(Standalone,_Eclipse_UI,_Web) "wikilink").

![](images/mvc/components.mvc.jpeg)

* * *

MVC.FX
------

-   **feature: org.eclipse.gef.mvc.fx**
-   **bundle: org.eclipse.gef.mvc.fx**

As indicated by its name, the [MVC.FX](MVC.FX#mvcfx) module of [MVC](MVC) provides a model-view-controller architecture that can be used to build up graphical editors and views. It is bound to [JavaFX](http://docs.oracle.com/javase/8/javase-clienttechnologies.htm) and provides abstractions and implementations that are independent of the Eclipse UI. 

In good tradition with [GEF (MVC) 3.x](https://www.eclipse.org/gef/gef_mvc/index.php), 'controllers' are referred to as 'parts' (while the term 'visual part' instead of 'edit part' is used here, to depict that the MVC framework is not limited to editors alone). A graphical application is thus composed of one or more *viewers*, where each *viewer* ([IViewer](MVC.FX#iviewer-abstractviewer)) is populated by a set of *visual parts* ([IVisualPart](MVC.FX#ivisualpart-abstractvisualpart)), which control the visuals that are rendered inside the viewer's controls. Those *visual parts* that are responsible of controlling to be visualized contents, are referred to as *content parts* ([IContentPart](MVC.FX#icontentpart-abstractcontentpart)). They are accompanied by *feedback parts* ([IFeedbackPart](MVC.FX#ifeedbackpart-abstractfeedbackpart)) and *handle parts* ([IHandlePart](MVC.FX#ihandlepart-abstracthandlepart)), which do not control visualized contents but feedback or handle visuals that are needed for user interaction. All visual parts are arranged in a hierarchy (which resembles the hierarchy of visuals) that is rooted by a 'root part' ([IRootPart](MVC.FX#irootpart-abstractrootpart)).

Besides the *parent-child* relationship that establishes the hierarchy, *visual parts* may also be related to each other by means of an *anchorage-anchor* relationship. That is, a *visual part* that is placed at an arbitrary location within the hierarchy may be *anchored* on another *anchorage* part. As the visual part hierarchy has to correspond to the visual hierarchy, this mechanism is very useful when parts that control visuals that are placed in arbitrary places within the visual hierarchy have to be related to each other. In a graphical application that usually organizes visuals into layers, it can for instance be used to update feedback or handles. By explicitly anchoring a *feedback part* on an underlying (*anchorage*) target *content part*, the *feedback part* inter alia obtains the necessary hooks to listen for changes of the *content part* visual (e.g. position changes) and to update its own feedback visual accordingly.

A user interaction is comprised of one or more (interleaving) gestures like mouse-based press-drag-release or touch-based pinch/spread. *Gestures* ([IGesture](MVC.FX#igesture-abstracttool)) are thus used to interact with the parts inside a viewer. It comprises a continuous sequence of relevated events a user produces via a single input device (while mouse events may contain information about pressed modifier keys, a key press-release gesture is considered to be conceptually independent). The gesture that initiates an interaction is responsible of determining the respective target part that can handle the interaction. The handling of an interaction is not performed directly by the target part, but by a *Handler* ([IHandler](MVC.FX#ihandler-abstractpolicy)) that is bound to it. A handler is a (passive) strategy that encapsulates a certain undoable logic. All gestures that are involved in an interaction take this into account, as they locate target parts by evaluating their supported handlers, and interacts with these handlers instead of the  part itself. In case of mouse events, handler resolution is performed through hit-testing, while for keyboard interaction a respective 'focus' part is considered. By default, the initiating gesture will identify the interaction handler, and interleaving gestures will forward their events to this handler in case it is capable of handling the interaction (or discard the events otherwise). A handler may thus handle multiple (interleaving) gestures (e.g. what to do on click/drag) or most likely a complete interaction. 

The response to an interaction is encapsulated into a (compound) operation, which is locally executed during the interaction to indicate 'live' feedback to the user. The active handler may handle the response to an interaction directly, e.g. by providing an operation that manipulates the viewer state (e.g. changing the current selection when the target part gets clicked), or it can delegate it to certain *policies* ([IPolicy](MVC.FX#ipolicy-abstractbehavior)). They are attached ot parts as well and encapsulate certain 'shared' logic. The gesture that concludes the interaction is responsible of executing the (compound) operation in a single (undoable) transaction. As an interaction may span several viewers (e.g. a drag/drop operation), gestures are bound to a *domain* ([IDomain](MVC.FX#idomain-abstractdomain)), to which also all viewers that make up a graphical application are bound. The *domain* maintains a global operation history and facilities to initialize and commit transactions.  

The viewer state (e.g. the current selection), which might be manipulated as the result of an interaction, is represented by means of dedicated models (e.g. [SelectionModel](MVC.FX#selectionmodel)), which are bound to each viewer. As changes to the viewer state, as well as to the visualized contents, may lead to necessary viewer updates as well, behaviors ([IBehavior](MVC.FX#ibehavior-abstractbehavior)) may be bound to parts similar to policies. In contrast to policies, behaviors are active themselves, that is they will actively listen for changes (e.g. newly added content) and perform a certain. Behaviors are also responsible of creating and disposing respective *visual parts* as needed (e.g. to update selection feedback as a result of changes to the selection model). In contrast to policies, the reactions performed by behaviors are not executed on the operation history and are thus not undoable.

* * *

<div id="MVC.FX:Root">
</div>

### {Root}

-   **package: org.eclipse.gef.mvc.fx**

The [{Root}](MVC.FX#mvcfx:root) package contains a Guice Module ([com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html)]) with default bindings for [MVC.FX](MVC.FX#mvcfx).

![](images/mvc/GEF-MVC-root.png "GEF-MVC-root.png")
![](images/mvc/GEF-MVC-FX-root.png "GEF-MVC-FX-root.png")

#### MvcFxModule

The `MvcFxModule` defines methods that register certain default bindings, which can be refined (overridden) by sub-classes. It also defines a couple of (empty) hook methods for bindings that subclasses should define.

* * *

<div id="MVC.FX:Behaviors">
</div>

### Behaviors

-   **package: org.eclipse.gef.mvc.fx.behaviors**

The [Behaviors](MVC.FX#MVC.FX:behaviors) package contains the [IBehavior](MVC.FX#ibehavior-abstractbehavior) and [AbstractBehavior](MVC.FX#ibehavior-abstractbehavior) definitions. Additionally, it provides various [IBehavior](MVC.FX#ibehavior-abstractbehavior) implementations and a related utility class.

![](images/mvc/GEF-MVC-behaviors.png "GEF-MVC-behaviors.png")
![](images/mvc/GEF-MVC-FX-behaviors.png "GEF-MVC-FX-behaviors.png")

#### IBehavior, AbstractBehavior

An `IBehavior` is bound to an [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart), referred to as the *host* of the behavior. It actively listens to changes (usually of a viewer model like the [SelectionModel](MVC.FX#selectionmodel) or [ContentModel](MVC.FX#contentmodel)) that affect its host and encapsulates a (not undoable) reaction to these changes, like showing or hiding feedback or handles. The [SelectionBehavior](MVC.FX#selectionbehavior) for instance listens to changes of the [SelectionModel](MVC.FX#selectionmodel) and generates (or removes) selection feedback and handles in case its host is selected or deselected. To support proper registration of listeners, `IBehavior` extends [org.eclipse.gef.common.activate.IActivatable](Common#iactivatable), so it is activated/deactivated by its host whenever the host itself is activated/deactivated. Registering and unregistering listeners can thus be performed during the activation and deactivation respectively.

An `IBehavior` is similar to an [IPolicy](MVC.FX#ipolicy-abstractpolicy) in that it is bound to an [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart). However, policies are not active by themselves (they are always called from the outside). Further, the response of an `IBehavior` is not meant to be undoable, whereas the response of an [IPolicy](MVC.FX#ipolicy-abstractpolicy) is.

The `AbstractBehavior` handles activation and deactivation and provides methods to add/remove feedback and handle parts using the [IFeedbackPartFactory](MVC.FX#ifeedbackpartfactory) and [IHandlePartFactory](MVC.FX#ihandlepartfactory) of the [IViewer](MVC.FX#iviewer-abstractviewer).

#### BehaviorUtils

The `BehaviorUtils` class provides utility methods for establishing/unestablishing anchored-anchorage relations. These methods are used by the [AbstractBehavior](MVC.FX#ibehavior-abstractbehavior) when adding/removing feedback or handles.

#### ContentBehavior, ContentPartPool

The `ContentBehavior` is listening for [ContentModel](MVC.FX#contentmodel) changes to initiate a content synchronization upon changes. During a content synchronization, the currently active content parts are checked against the current content objects, i.e. content parts are created or removed based on the parent-child and anchored-anchorage relations between the content objects as defined by the content parts.

A content part that is removed is stored in a `ContentPartPool`, so that it can be re-used if it is needed later, and does not have to be re-created.

#### HoverBehavior

The `HoverBehavior` reacts to [HoverModel](MVC.FX#hovermodel) changes. It can be bound to all content parts that should generate feedback/handles when the mouse hovers the part.

#### SelectionBehavior

The `SelectionBehavior` reacts to [SelectionModel](MVC.FX#selectionmodel) changes. It can be bound to all content parts that should generate feedback/handles when the part is selected.

#### ConnectionClickableAreaBehavior

The ` ConnectionClickableAreaBehavior ` controls the size of the connection's curve node visible area dependent on the zoom level.

#### FocusBehavior

The `FocusBehavior` is listening for [FocusModel](MVC.FX#focusmodel) changes and transfers them over to JavaFX.

#### GridBehavior

The `GridBehavior` is listening for [GridModel](MVC.FX#gridmodel) changes in order to apply those changes to the GridLayout of the [IViewer](MVC.FX#iviewer-abstractviewer).

#### HoverBehavior

The `HoverBehavior` is listening for [HoverModel](MVC.FX#hovermodel) changes in order to generate feedback/handles when hovering a part.

* * *

<div id="MVC.FX:Domain">
</div>

### Domain

-   **package: org.eclipse.gef.mvc.fx.domain**

The [Domain](MVC.FX#mvcfx:domain) package contains contains the [IDomain](MVC.FX#idomain-abstractdomain) abstraction and a related default realization.

![](images/mvc/GEF-MVC-domain.png "GEF-MVC-domain.png")
![](images/mvc/GEF-MVC-FX-domain.png "GEF-MVC-FX-domain.png")

#### IDomain

The `IDomain` represents the collective state of a graphical application, i.e. it is composed of all [IViewers](MVC.FX#iviewer-abstractviewer) and [ITools](MVC.FX#itool-abstracttool). Additionally, the `IDomain` provides an [org.eclipse.core.commands.operations.IOperationHistory](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IOperationHistory.html) and [org.eclipse.core.commands.operations.IUndoContext](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IUndoContext.html), which are used by policies to change the state of the application.

#### HistorizingDomain

The `HistorizingDomain` is the default implementation of IDomain that internally uses an IOperationHistory to execute transactions in an undoable way.

* * *

<div id="MVC.FX:Gestures">
</div>

### Gestures

-   **package: org.eclipse.gef.mvc.fx.gestures**

The [Gestures](MVC.FX#mvc.fx:gestures) package contains the [IGesture](MVC.FX#igesture-abstractgesture) abstraction and its related [AbstractGesture](MVC.FX#igesture-abstractgesture) realization.

![](images/mvc/GEF-MVC-tools.png "GEF-MVC-tools.png")
![](images/mvc/GEF-MVC-FX-tools.png "GEF-MVC-FX-tools.png")

#### IGesture, AbstractGesture

An `IGesture` delegates input events to corresponding (interaction) [IHandlers](MVC.FX#ihandler), which are responsible of handling the interaction.

#### ClickDragGesture

The `ClickDragGesture` registers listeners for mouse click and drag interactions. The target [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) is determined by searching the visual part hierarchy, beginning at the part that controls the visual, which was pressed, until a part is found that supports at least one [IFXOnClickHandler](MVC.FX#ifxonclickhandler) or [IFXOnDragHandler](MVC.FX#ifxondraghandler), respectively.

#### HoverGesture

The `HoverGesture` registers listeners for mouse hover interaction, i.e. mouse enter and mouse exit events for visuals. The target [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) is determined by searching the visual part hierarchy, beginning at the part that controls the visual, which was hovered, until a part is found that supports at least one [IFXOnHoverHandler](MVC.FX#ifxonhoverhandler).

#### PinchSpreadGesture

The `PinchSpreadGesture` registers listeners for touch pinch/spread gesture interaction, i.e. moving two fingers apart or bringing them together (the default zoom gesture on many touch displays). The target [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) is determined by searching the visual part hierarchy, beginning at the part that controls the visual, which was touched, until a part is found that supports at least one [IFXOnPinchSpreadHandler](MVC.FX#ifxonpinchspreadhandler).

#### RotateGesture

The `RotateGesture` registers listeners for touch rotate gesture interaction, i.e. moving two fingers around each other (or moving one finger around another). The target [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) is determined by searching the visual part hierarchy, beginning at the part that controls the visual, which was touched, until a part is found that supports at least one [IFXOnRotateHandler](MVC.FX#ifxonrotatehandler).

#### ScrollGesture

The `ScrollGesture` registers listeners for scroll interaction, which may either be mouse wheel scrolling, or touch scrolling, i.e. dragging two fingers up or down. The target [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) is determined by searching the visual part hierarchy, beginning at the part that controls the visual, which was scrolled or touched, until a part is found that supports at least one [IFXOnScrollHandler](MVC.FX#ifxonscrollhandler).

#### TypeStrokeGesture

The `TypeStrokeGesture` registers listeners for keyboard interaction. The currently focused (see [FocusModel](MVC.FX#focusmodel)) [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) is used as the target part for keyboard interaction if it supports at least one [IFXOnTypeHandler](MVC.FX#ifxontypehandler) and [IFXOnStrokeHandler](MVC.FX#ifxonstrokehandler).

* * *

<div id="MVC.FX:Handlers">
</div>

### Handlers

-   **package: org.eclipse.gef.mvc.fx.handlers**

The [Handlers](MVC.FX#mvcfx:handlers) package contains contains the [IHandler](MVC.FX#ihandler) abstractions for various supported gestures as well as related default implementations.

![](images/mvc/GEF-MVC-FX-policies-interaction.png "GEF-MVC-FX-policies-interaction.png")

#### IOnClickHandler

An `IOnClickHandler` is called upon mouse click events by the [ClickDragGesture](MVC.FX#fxclickdraggesture). You can use it as an adapter on any [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) for which mouse click interaction is desired.

#### IOnDragHandler

An `IOnDragHandler` is called during a mouse press-drag-release gesture by the [ClickDragGesture](MVC.FX#fxclickdraggesture). You can use it as an adapter on any [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) for which mouse drag interaction is desired.

#### IOnHoverHandler

An `IOnHoverHandler` is called upon mouse hover by the [HoverGesture](MVC.FX#fxhovergesture). You can use it as an adapter on any [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) for which mouse hover interaction is desired.

#### IOnPinchSpreadHandler

An `IOnPinchSpreadHandler` is called during a pinch/spread touch gesture by the [PinchSpreadGesture](MVC.FX#fxpinchspreadgesture). You can use it as an adapter on any [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) for which pinch/spread touch interaction is desired.

#### IOnRotateHandler

An `IOnRotateHandler` is called during a rotate touch gesture by the [RotateGesture](MVC.FX#fxrotategesture). You can use it as an adapter on any [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) for which rotate touch interaction is desired.

#### IOnScrollHandler

An `IOnScrollHandler` is called upon mouse wheel scrolling or during a touch scroll gesture by the [ScrollGesture](MVC.FX#fxscrollgesture). You can use it as an adapter on any [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) for which scroll interaction is desired.

#### IOnStrokeHandler

An `IOnStrokeHandler` is called upon key presses and releases by the [TypeStrokeGesture](MVC.FX#fxtypestrokegesture). You can use it as an adapter on any [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) for which keyboard interaction is desired.

#### IOnTypeHandler

An `IOnTypeHandler` is called upon key presses and releases by the [TypeStrokeGesture](MVC.FX#fxtypestrokegesture). You can use it as an adapter on any [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) for which keyboard interaction is desired.

#### FocusAndSelectOnClickHandler

The `FocusAndSelectOnClickHandler` is an [IOnClickHandler](MVC.FX#ionclickhandler) that focusses and selects the host part upon mouse click. It manipulates the [FocusModel](MVC.FX#focusmodel) and [SelectionModel](MVC.FX#selectionmodel).

#### MarqueeOnDragHandler

The `MarqueeOnDragHandler` is an [IOnDragHandler](MVC.FX#iondraghandler) that can be used to span a marquee selection area covering multiple parts using mouse drag. It manipulates the [SelectionModel](MVC.FX#selectionmodel).

#### TranslateSelectedOnDragHandler

The ` TranslateSelectedOnDragHandler` is an [IOnDragHandler](MVC.FX#iondraghandler) that relocates the host visual when dragging with the mouse. It is based on the [FXTransformPolicy](MVC.FX#fxtransformpolicy) of its host.

#### BendOnSegmentDragHandler

The `BendOnSegmentDragHandler` is an [IOnDragHandler](MVC.FX#iondraghandler) that can be used to drag individual segments of a [Connection](FX#connection) with an orthogonal [org.eclipse.gef.fx.nodes.OrthogonalRouter](FX#iconnectionrouter-straightrouter-orthogonalrouter). It is based on the [BendConnectionPolicy](MVC.FX#bendconnectionpolicy) of its host.

#### NormalizeConnectedOnDragHandler

The `NormalizeConnectedOnDragHandler` is an [IOnDragHandler](MVC.FX#iondraghandler) used to remove superfluous segments of outgoing or incoming [org.eclipse.gef.fx.connection.Connections](FX#connection) with an orthogonal [OrthogonalRouter](FX#iconnectionrouter-straightrouter-orthogonalrouter) when dragging the source or target element. It is based on the [BendConnectionPolicy](MVC.FX#bendconnectionpolicy) of the connected parts.

#### BendFirstAnchorageOnSegmentHandleDragHandler

The `BendFirstAnchorageOnSegmentHandleDragHandler` is an [IOnDragHandler](MVC.FX#iondraghandler) which can be applied to [SegmentHandlePart](MVC.FX#abstracthandlepart-abstractsegmenthandlepart-circlesegmenthandlepart-rectanglesegmenthandlepart-squaresegmenthandlepart) to bend the host's first anchorage, i.e. manipulate the [org.eclipse.gef.fx.nodes.Connection](FX#connection) visual of the first anchorage of the host [SegmentHandlePart](MVC.FX#abstracthandlepart-abstractsegmenthandlepart-circlesegmenthandlepart-rectanglesegmenthandlepart-squaresegmenthandlepart). It uses the [BendConnectionPolicy](MVC.FX#bendconnectionpolicy) of the first anchorage.

#### ResizeTransformSelectedOnHandleDragHandler

The `ResizeTransformSelectedOnHandleDragHandler` is an [IOnDragHandler](MVC.FX#iondraghandler) that can be applied to [SegmentHandlePart](MVC.FX#abstracthandlepart-abstractsegmenthandlepart-circlesegmenthandlepart-rectanglesegmenthandlepart-squaresegmenthandlepart) to resize and relocate the first anchorage of its host on mouse drag. It is based on [ResizePolicy](MVC.FX#resizepolicy) and [TransformPolicy](MVC.FX#transformpolicy) of the selected parts.

#### FXRotateSelectedOnHandleDragHandler

The `FXRotateSelectedOnHandleDragPolicy` is an [IFXOnDragPolicy](MVC.FX#ifxondragpolicy) that that can be applied to [FXSegmentHandlePart](MVC.FX#abstractfxhandlepart-abstractfxsegmenthandlepart-fxcirclesegmenthandlepart-fxrectanglesegmenthandlepart-fxsquaresegmenthandlepart) to rotate the selected parts on mouse drag. It is based on the [FXTransformPolicy](MVC.FX#fxtransformpolicy) of the selected parts.

#### ResizeTransformFirstAnchorageOnHandleDragHandler

The `ResizeTransformFirstAnchorageOnHandleDragHandler` is an [IOnDragHandler](MVC.FX#iondraghandler) that that can be applied to [SegmentHandlePart](MVC.FX#abstracthandlepart-abstractsegmenthandlepart-circlesegmenthandlepart-rectanglesegmenthandlepart-squaresegmenthandlepart) to resize and transform the visual of its host's first anchorage on mouse drag. It is based on the [ResizePolicy](MVC.FX#resizepolicy) and [TransformPolicy](MVC.FX#transformpolicy) of the host's first anchorage.

#### FXHoverOnHoverHandler

The `FXHoverOnHoverHandler` is an [IOnHoverHandler](MVC.FX#ionhoverhandler) that hovers the host part upon mouse hover. It manipulates the [HoverModel](MVC.FX#hovermodel).

#### ZoomOnPinchSpreadHandler

The `ZoomOnPinchSpreadHandler` is an is an [IOnPinchSpreadHandler](MVC.FX#ionpinchspreadhandler) the [InfiniteCanvas](FX#infinitecanvas) of the content [FXViewer](MVC.FX#fxviewer) with a touch pinch/spread gesture. It is based on the [ChangeViewportPolicy](MVC.FX#changeviewportpolicy) of its host.

#### RotateSelectedOnRotateHandler

The `RotateSelectedOnRotateHandler` is an is an [IOnRotateHandler](MVC.FX#ionrotatehandler) that rotates the selected parts with a touch rotate gesture. It is based on the [TransformPolicy](MVC.FX#transformpolicy) of the selected parts.

#### PanOrZoomOnScrollHandler

The `PanOrZoomOnScrollHandler` changes the scroll offset or zoom level of the [org.eclipse.gef.fx.nodes.InfiniteCanvas](FX#infinitecanvas) of the content [FXViewer](MVC.FX#fxviewer) upon mouse/touch scroll events. It is based on the [ChangeViewportPolicy](MVC.FX#changeviewportpolicy) of the [FXRootPart](MVC.FX#fxrootpart).

#### DeleteSelectedOnTypeHandler

The `DeleteSelectedOnTypeHandler` is an [IOnTypePolicy](MVC.FX#iontypepolicy) that deletes the selected parts when pressing the \<Delete\> key. It manipulates the [ContentModel](MVC.FX#contentmodel).

#### PanOnTypeHandler

The `PanOnTypeHandler` is an [IOnTypeHandler](MVC.FX#iontypehandler) that changes the scroll offset of the [org.eclipse.gef.fx.nodes.InfiniteCanvas](FX#infinitecanvas) of the content [FXViewer](MVC.FX#fxviewer) upon arrow key presses. It is based on the [FXChangeViewportPolicy](MVC.FX#fxchangeviewportpolicy) of the [FXRootPart](MVC.FX#fxrootpart).

#### SelectFocusedOnTypeHandler

The `SelectFocusedOnTypeHandler` is an [IOnTypeHandler](MVC.FX#iontypehandler) that selects/deselects the focus element on (select) key type. It manipulates the [FocusModel](MVC.FX#focusmodel).

#### TraverseFocusOnTypeHandler

The `TraverseFocusOnTypeHandler` is an [IOnTypeHandler](MVC.FX#iontypehandler) that traverses the focus element on (tab) key type. It manipulates the [FocusModel](MVC.FX#focusmodel).

* * *

<div id="MVC.FX:Models">
</div>

### Models

-   **package: org.eclipse.gef.mvc.fx.models**

The [Models](MVC.FX#MVC.FX:models) package contains all viewer models, i.e. the data constituting a viewer state.

![](images/mvc/GEF-MVC-models.png "GEF-MVC-models.png")

#### ContentModel

The `ContentModel` stores the viewer's contents, i.e. the data that is processed by your application.

#### FocusModel

The `FocusModel` stores the [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) with keyboard focus, i.e. the part that will receive all keyboard input.

#### GridModel

The `GridModel` stores the viewer's background grid settings:

-   *snap-to-grid*, `true` or `false`, indicates whether the visualization should snap to grid points.
-   *show-grid*, `true` or `false`, indicates whether to show the grid, or not.
-   *zoom-grid*, `true` or `false`, indicates whether to zoom the grid, or not.
-   *grid-cell-width*, `Double`, specifies the width of grid cells.
-   *grid-cell-height*, `Double`, specifies the height of grid cells.

#### HoverModel

The `HoverModel` stores the currently hovered [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart).

#### SelectionModel

The `SelectionModel` stores all currently selected [IContentParts](MVC.FX#icontentpart-abstractcontentpart).

* * *

<div id="MVC.FX:Operations">
</div>

### Operations

-   **package: org.eclipse.gef.mvc.fx.operations**

The [Operations](MVC.FX#mvcfx:operations) package contains all [IUndoableOperation](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IUndoableOperation.html) implementations contributed by [MVC.FX](MVC.FX#mvcfx).

![](images/mvc/GEF-MVC-operations.png "GEF-MVC-operations.png")
![](images/mvc/GEF-MVC-FX-operations.png "GEF-MVC-FX-operations.png")

#### ITransactionalOperation

The `ITransactionalOperation` is a specialization of [org.eclipse.core.commands.operations.IUndoableOperation](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IUndoableOperation.html), which further supports querying for content relevance and effect of the encapsulated operation.

#### AbstractCompositeOperation

The `AbstractCompositeOperation` is the base class for two concrete [org.eclipse.core.commands.operations.ICompositeOperation](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/ICompositeOperation.html) implementations: [ForwardUndoCompositeOperation](MVC.FX#forwardundocompositeoperation) and [ReverseUndoCompositeOperation](MVC.FX#reverseundocompositeoperation).

#### AddContentChildOperation

The `AddContentChildOperation` can be used to add a content child to an [IContentPart](MVC.FX#icontentpart-abstractcontentpart). It relies on the [IContentPart](MVC.FX#icontentpart-abstractcontentpart)'s `addContentChild()` method for doing this.

This operation is the counterpart of the [RemoveContentChildOperation](MVC.FX#removecontentchildoperation).

#### AttachToContentAnchorageOperation

The `AttachToContentAnchorageOperation` can be used to attach an [IContentPart](MVC.FX#icontentpart-abstractcontentpart) to a content anchorage. It relies on the [IContentPart](MVC.FX#icontentpart-abstractcontentpart)'s `attachToContentAnchorage()` method for doing this.

This operation is the counterpart of the [DetachFromContentAnchorageOperation](MVC.FX#detachfromcontentanchorageoperation).

#### BendContentOperation

The `BendContentOperation` allows to bend the content of an [BendableContentPart](MVC.FX#ibendablecontentpart).

#### ChangeContentsOperation

The `ChangeContentsOperation` allows to exchange the contents hold by the [ContentModel](MVC.FX#contentmodel).

#### ChangeFocusOperation

The `ChangeFocusOperation` can be used to set the currently focused part by manipulating the [FocusModel](MVC.FX#focusmodel).

#### DeselectOperation

The ` DeselectOperation ` can be used to clear the currently selected parts by manipulating the [SelectionModel](MVC.FX#selectionmodel).

#### DetachFromContentAnchorageOperation

The `DetachFromContentAnchorageOperation` can be used to detach an [IContentPart](MVC.FX#icontentpart-abstractcontentpart) from a content anchorage. It relies on the [IContentPart](MVC.FX#icontentpart-abstractcontentpart)'s `detachFromContentAnchorage()` method for doing this.

This operation is the counterpart of the [AttachToContentAnchorageOperation](MVC.FX#attachtocontentanchorageoperation).

#### ForwardUndoCompositeOperation

The `ForwardUndoCompositeOperation` is a specific [AbstractCompositeOperation](MVC.FX#abstractcompositeoperation). It will `execute()`, `redo()`, and `undo()` its operations in the order they were added to the composite operation.

#### RemoveContentChildOperation

The `RemoveContentChildOperation` can be used to remove a content child from an [IContentPart](MVC.FX#icontentpart-abstractcontentpart). It relies on the [IContentPart](MVC.FX#icontentpart-abstractcontentpart)'s `removeContentChild()` method for doing this.

This operation is the counterpart of the [AddContentChildOperation](MVC.FX#addcontentchildoperation).

#### ResizeContentOperation

The `ResizeContentOperation` allows to resize the contents of an [ResizableContentPart](MVC.FX#iresizablecontentpart).

#### ReverseUndoCompositeOperation

The `ReverseUndoCompositeOperation` is a specific [AbstractCompositeOperation](MVC.FX#abstractcompositeoperation). It will `execute()` and `redo()` its operations in the order they were added to the composite operation, however it will `undo()` its operations in reverse order.

#### SelectOperation

The `SelectOperation ` can be used to manipulate the currently selected parts by manipulating the [SelectionModel](MVC.FX#selectionmodel).

#### SetRefreshVisualOperation

The `SetRefreshVisualOperation` can be used to enable/disable the `#refreshVisual()` method for a specific [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart).

#### TransformContentOperation

The `TransformContentOperation` can be used to transform the content of an [ITransformableContentPart](MVC.FX#itransformablecontentpart).

#### BendConnectionOperation

The `BendConnectionOperation` can be used to manipulate the points constituting an [Connection](FX#connection), i.e. its start point, way points, and end point. When manipulating the start or end point, it does also connect it to the [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) under mouse when applicable.

#### ChangeViewportOperation

The `ChangeViewportOperation` can be used to manipulate the [InfiniteCanvas](FX#infinitecanvas) of the content [FXViewer](MVC.FX#fxviewer), i.e. the scroll offset and content transformation.

#### ResizeOperation

The `ResizeOperation` can be used to resize a [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html).

#### RevealOperation

The `RevealOperation` can be used to reveal an [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) in its [IViewer](MVC.FX#iviewer-abstractviewer).

#### TransformOperation

The `TransformOperation` can be used to manipulate the transformation associated with an [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) due to [FXTransformProvider](MVC.FX#transformprovider).

* * *

<div id="MVC.FX:Parts">
</div>

### Parts

-   **package: org.eclipse.gef.mvc.fx.parts**

The [Parts](MVC.FX#MVC.FX:parts) package contains all abstractions related to controllers (aka *parts*) in a model-view-controller architecture. This includes [IContentPart](MVC.FX#icontentpart-abstractcontentpart), [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart), IFeedbackPart, [IHandlePart](MVC.FX#ihandlepart-abstracthandlepart), and [IRootPart](MVC.FX#irootpart-abstracthandlepart)  abstractions and related implementations.

![](images/mvc/GEF-MVC-parts-abstractions.png "GEF-MVC-parts-abstractions.png")

#### IVisualPart, AbstractVisualPart

The `IVisualPart` interface is the main [MVC](MVC.FX#mvc) abstraction for controller objects, and therefore, controls a visual and handles user interaction. Visual parts are organized in a hierarchy, i.e. every part (except the root part) is associated with a parent part, and can control a number of children parts. Additional to the parent-child relations, visual parts can be part of anchored-anchorage relations, which are independent to the hierarchy, i.e. anchoreds and anchorages can be located at arbitrary places within the hierarchy.

Visual parts are adaptable, so that you can adapt policies and behaviors to them (as well as anything else if needed). This is an integral part of user interaction, because the tools will delegate input events to corresponding policies of the visual part which controls the event target (visual). Visual parts are also activatable. During activation/deactivation they will activate/deactivate their adapters.

Moreover, an `IVisualPart` exposes observable properties for:

-   `"active"`: This visual part was activated/deactivated.
-   `"adapters"`: The adapters (policies, behaviors, etc.) of this visual part changed.
-   `"parent"`: The parent of this visual part changed.
-   `"children"`: The children of this visual part changed.
-   `"anchorages"`: The anchorages of this visual part changed.
-   `"anchoreds"`: The anchoreds of this visual part changed.

#### IRootPart, AbstractRootPart

The `IRootPart` interface is a specialization of the [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) interface. There is exactly one `IRootPart` per [IViewer](MVC.FX#iviewer-abstractviewer). It contains all [IContentParts](MVC.FX#icontentpart-abstractcontentpart), [IFeedbackParts](MVC.FX#ifeedbackpart-abstractfeedbackpart), and [IHandleParts](MVC.FX#ihandlepart-abstracthandlepart) as children and manages the root visuals.

#### IContentPart, AbstractContentPart

The `IContentPart` interface is a specialization of the [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) interface. Content parts are bound to content model elements, i.e. they provide a link to the model, and allow manipulations of the model via `addContentChild()`, `removeContentChild()`, `attachToContentAnchorage()`, and `detachFromContentAnchorage()`.

#### IFeedbackPart, AbstractFeedbackPart

The `IFeedbackPart` interface is a specialization of the [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) interface. Feedback parts are used to give visual feedback to the user during interactions. They are usually rendered on top of the content parts.

#### IHandlePart, AbstractHandlePart

The `IHandlePart` interface is a specialization of the [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) interface. Handle parts are used for visual handles, which can be used for interaction, i.e. to manipulate elements. They are usually rendered on top of the feedback parts.

#### IContentPartFactory

The `IContentPartFactory` interface is part of a default mechanic in [MVC](MVC.FX#mvc): It is used during the content synchronization within the [ContentBehavior](MVC.FX#contentbehavior-contentpartpool) to create new content parts. Therefore, if you want to use this default mechanic, you have to supply an `IContentPartFactory` suitable to your content model.

#### ITransformableContentPart

The `ITransformableContentPart` interface is to be implemented by [IContentParts](MVC.FX#icontentpart-abstractcontentpart), which support transformations of their content. This is e.g. used to persist a translate operation.

#### IResizableContentPart

The ` IResizableContentPart ` interface is to be implemented by [IContentParts](MVC.FX#icontentpart-abstractcontentpart), which support resize of their content. This is e.g. used to persist a resize operation.

#### IBendableContentPart

The ` IBendableContentPart ` interface is to be implemented by [IContentParts](MVC.FX#icontentpart-abstractcontentpart), which support bending of their content (i.e. manipulation throw inserting or moving of bend points). This is e.g. used to persist a bend operation.

#### IFeedbackPartFactory

The `IFeedbackPartFactory` interface is part of a default mechanic in [MVC](MVC.FX#mvc): It is used for creating feedback parts within the default behaviors, i.e. in response to mouse hover or selection changes.

#### IHandlePartFactory

The `IHandlePartFactory` interface is part of a default mechanic in [MVC](MVC.FX#mvc): It is used for creating handle parts within the default behaviors, i.e. in response to mouse hover or selection changes.

#### PartUtils

The `PartUtils` class is a collection of utility methods when working with visual parts.

#### AbstractFXContentPart

The `AbstractFXContentPart` is a specialization of the AbstractContentPart which establishes [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) as the visual root type. It does also register its whole visual hierarchy at the visual-part-map.

![](images/mvc/GEF-MVC-FX-parts-contents.png "GEF-MVC-FX-parts-contents.png")

#### AbstractFXFeedbackPart, FXHoverFeedbackPart, FXSelectionFeedbackPart, FXSelectionLinkFeedbackPart

The `AbstractFXFeedbackPart` is a specialization of the [AbstractFeedbackPart](MVC.FX#ifeedbackpart-abstractfeedbackpart) which establishes [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) as the visual root type. It does also register a [org.eclipse.gef.fx.listeners.VisualChangeListener](FX#visualchangelistener) upon attachment to an anchorage which refreshes the feedback visual upon anchorage visual changes.

![](images/mvc/GEF-MVC-FX-parts-feedback.png "GEF-MVC-FX-parts-feedback.png")

The `FXHoverFeedbackPart` displays a feedback geometry in response to [HoverModel](MVC.FX#hovermodel) changes.

The `FXSelectionFeedbackPart` displays a feedback geometry in response to [SelectionModel](MVC.FX#selectionmodel) changes and [FocusModel](MVC.FX#focusmodel) changes.

The `FXSelectionLinkFeedbackPart` is a specialization of the `FXSelectionFeedbackPart` which displays a dashed feedback geometry in response to [SelectionModel](MVC.FX#selectionmodel) changes and [FocusModel](MVC.FX#focusmodel) changes.

#### FXDefaultFocusFeedbackPartFactory, FXDefaultHoverFeebackPartFactory, FXDefaultSelectionFeedbackPartFactory

The ` FXDefaultFocusFeedbackPartFactory `, `FXDefaultHoverFeebackPartFactory` and ` FXDefaultSelectionFeedbackPartFactory` use `FXHoverFeedbackPart`, `FXSelectionFeedbackPart`, and `FXSelectionLinkFeedbackPart` for generating feedback if the associated geometry provider is bound as an adapter on the hovered/selected part.

#### AbstractFXHandlePart, AbstractFXSegmentHandlePart, FXCircleSegmentHandlePart, FXRectangleSegmentHandlePart, FXSquareSegmentHandlePart

The `AbstractFXHandlePart` is a specialization of the [AbstractHandlePart](MVC.FX#ihandlepart-abstracthandlepart) which establishes [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) as the visual root type. It does also register a [org.eclipse.gef.fx.listeners.VisualChangeListener](FX#visualchangelistener) upon attachment to an anchorage which refreshes the handle visual upon anchorage visual changes.

![](images/mvc/GEF-MVC-FX-parts-handles.png "GEF-MVC-FX-parts-handles.png")

The `AbstractFXSegmentHandlePart` is a specialization of the `AbstractFXHandlePart` which is bound to a segment of a poly-bezier handle geometry, represented by an array of BezierCurves. A segment index identifies that segment (0, 1, 2, ...). A segment parameter specifies the position of this handle part on the segment (0 = start, 0.5 = mid, 1 = end).

The `FXCircleSegmentHandlePart` is a specialization of the `AbstractFXSegmentHandlePart` which uses a [javafx.scene.shape.Circle](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/shape/Circle.html) for the handle visualization.

The `FXRectangleSegmentHandlePart` is a specialization of the `AbstractFXSegmentHandlePart` which uses a [javafx.scene.shape.Rectangle](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/shape/Rectangle.html) for the handle visualization.

The `AbstractFXRootPart` is a specialization of the [AbstractRootPart](MVC.FX#irootpart-abstractrootpart) which establishes [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html) as the visual root type. It does also register the part as soon as a link to the [IViewer](MVC.FX#iviewer-abstractviewer) is obtained.

#### FXDefaultHoverHandlePartFactory, FXDefaultSelectionHandlePartFactory

The ` FXDefaultHoverHandlePartFactory ` and ` FXDefaultSelectionHandlePartFactory ` use `FXCircleSegmentHandlePart`, `FXRectangleSegmentHandlePart`, and `FXSquareSegmentHandlePart` for generating handles if the associated geometry provider is bound as an adapter on the hovered/selected part.

#### FXRootPart

The `FXRootPart` provides a content layer, a feedback layer, and a handle layer in which the visuals of the corresponding parts are displayed. The feedback layer is above the content layer, and the handle layer is above the feedback layer.

![](images/mvc/GEF-MVC-FX-parts-root.png "GEF-MVC-FX-parts-root.png")

#### FXPartUtils

![](images/mvc/GEF-MVC-FX-parts-utils.png "GEF-MVC-FX-parts-utils.png")

* * *

<div id="MVC.FX:Policies">
</div>

### Policies

-   **package: org.eclipse.gef.mvc.fx.policies**

The [Policies](MVC.FX#mvcfx:policies) package contains the [IPolicy](MVC.FX#ipolicy-abstractpolicy) abstraction, a related abstract base implementation ([AbstractPolicy](MVC.FX#ipolicy-abstractpolicy)), and concrete base implementations.

![](images/mvc/GEF-MVC-policies.png "GEF-MVC-policies.png")
![](images/mvc/GEF-MVC-FX-policies-transactional.png "GEF-MVC-FX-policies-transactional.png")

#### IPolicy, AbstractPolicy

An `IPolicy` is bound to an [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart), referred to as the *host* of the policy. There are basically two kinds of policies, interaction and transaction policies. An interaction policy is called by a [ITool](MVC.FX#itool-abstracttool) to handle part of an interaction (e.g. click, drag). A transaction policy is one that may be used by other (interaction or transaction) policies to actually perform a visual or semantic operation (e.g. create model element). It has to encapsulate the to be performed operation as an [ITransactionalOperation](MVC.FX#itransactionaloperation).

An `IPolicy` is similar to an [IBehavior](MVC.FX#ibehavior-abstractbehavior) in that it is bound to an [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart). However, behaviors are active by themselves (they actively listen to changes), while policies are always called from the outside (they are passive). Further, the response of an `IPolicy` is meant to be undoable, whereas the response of an [IBehavior](MVC.FX#ibehavior-abstractbehavior) is not.

#### AbstractPolicy

The ` AbstractPolicy ` is the base class for all policies that perform undoable changes. The offer `init()`, `commit()`, and `rollback()`, which enclose an undoable transaction.

#### ContentPolicy

The `ContentPolicy` is an [AbstractPolicy](MVC.FX#abstractpolicy) to handle content changes, i.e. adding/removing of content children, as well as attaching/detaching to/from content anchorages. Therefore, it can be used to retrieve an operation which performs the desired content changes.

#### CreationPolicy

The `CreationPolicy` is an [AbstractPolicy](MVC.FX#abstractpolicy) that handles the creation of new content objects using the [ContentPolicy](MVC.FX#contentpolicy). Therefore, it can be used to retrieve an operation which performs the desired creations.

#### DeletionPolicy

The `DeletionPolicy` is an [AbstractPolicy](MVC.FX#abstractpolicy) that handles the deletion of existing content objects using the [ContentPolicy](MVC.FX#contentpolicy). Therefore, it can be used to retrieve an operation which performs the desired deletions.

#### AbstractTransformPolicy

The `AbstractTransformPolicy` is an [AbstractPolicy](MVC.FX#abstractpolicy) that supports content transformation of [ITransformableContentParts](MVC.FX#itransformablecontentpart).

#### AbstractResizePolicy

The `AbstractResizePolicy` is an [AbstractPolicy](MVC.FX#abstractpolicy) that supports content resizing of [IResizableContentParts](MVC.FX#iresizablecontentpart).

#### AbstractBendPolicy

The `AbstractBendPolicy` is an [AbstractPolicy](MVC.FX#abstractpolicy) that supports content bending of [IBendableContentParts](MVC.FX#ibendablecontentpart).


#### FXChangeViewportPolicy

The `FXChangeViewportPolicy` is a transaction policy that can be used to manipulate [org.eclipse.gef.fx.nodes.InfiniteCanvas](FX#infinitecanvas) of the content [FXViewer](MVC.FX#fxviewer).

#### FXTransformPolicy

The `FXTransformPolicy` is a transaction policy that can be used to transform the visual of its host.

#### FXResizePolicy

The `FXResizePolicy` is a transaction policy that can be used to resize the visual of its host.

#### FXBendConnectionPolicy

The `FXBendConnectionPolicy` is a transaction policy that can be used to manipulate the points constituting an [org.eclipse.gef.fx.nodes.Connection](FX#connection), i.e. its start point, way points, and end point. When moving a point the policy takes care of:

-   Removing overlaid neighbor points.
-   Re-adding temporarily removed neighbor points.
-   Reconnecting points to the [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) under mouse when applicable.

Per default, the `FXBendConnectionPolicy` can only be applied to those [IVisualParts](MVC.FX#ivisualpart-abstractvisualpart) which use [org.eclipse.gef.fx.nodes.Connection](FX#connection) as their visual. This can be adjusted by sub-classing and overriding the corresponding `#getConnection()` method.

#### FXTransformConnectionPolicy

The `FXTransformConnectionPolicy` is a specialization of [\#FXTransformPolicy](MVC.FX#fxtransformpolicy) that can be applied to [IVisualParts](MVC.FX#ivisualpart-abstractvisualpart) which use [org.eclipse.gef.fx.nodes.Connection](FX#connection) as their visual. Per default, it transforms only those points of a connection that are not bound to an anchorage.

***

<div id="MVC.FX:Providers">
</div>

### Providers

-   **package: org.eclipse.gef.mvc.fx.providers**

The [Providers](MVC.FX#mvcfx:providers) package provides a number of [com.google.inject.Provider](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Provider.html), which are used by several mechanisms:

-   [FXBendConnectionPolicy](MVC.FX#fxbendconnectionpolicy) uses a `Provider&lt;IAnchor&gt;` to find an [org.eclipse.gef.fx.anchors.IAnchor](FX#ianchor-abstractanchor-anchorkey) for an [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) at which a point of an [org.eclipse.gef.fx.nodes.Connection](FX#connection) can be attached.
-   [FXTransformPolicy](MVC.FX#fxtransformpolicy) uses a `Provider&lt;Affine&gt;` to transform the visual of an [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart).
-   [FXDefaultFocusFeedbackPartFactory, FXDefaultHoverFeebackPartFactory, FXDefaultSelectionFeedbackPartFactory](MVC.FX#fxdefaultfocusfeedbackpartfactory-fxdefaulthoverfeebackpartfactory-fxdefaultselectionfeedbackpartfactory) and [FXDefaultHoverHandlePartFactory, FXDefaultSelectionHandlePartFactory](MVC.FX#fxdefaulthoverhandlepartfactory-fxdefaultselectionhandlepartfactory) use a `Provider&lt;IGeometry&gt;` to determine the position and shape of feedback and handle visuals.

![](images/mvc/GEF-MVC-FX-providers.png "GEF-MVC-FX-providers.png")

#### DefaultAnchorProvider

The ` DefaultAnchorProvider ` provides an anchor for a given (anchorage) [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart).

#### FXTransformProvider

The `FXTransformProvider` adds an [javafx.scene.transform.Affine](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/transform/Affine.html) to the transforms list of the visual of the part at which it is bound as an adapter. It does also allow access to that [javafx.scene.transform.Affine](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/transform/Affine.html), which is used by several (transaction) policies to perform transformations.

#### GeometricOutlineProvider, GeometricBoundsProvider, ShapeOutlineProvider, ShapeBoundsProvider

The `GeometricOutlineProvider` and `GeometricBoundsProvider` return the core geometry and related bounds of the visual of the part to which they are bound as an adapter.

The `ShapeOutlineProvider` and `ShapeBoundsProvider` do likewise for the visual (shape) outline and bounds.

* * *

<div id="MVC.FX:Viewer">
</div>

### Viewer

-   **package: org.eclipse.gef.mvc.viewer**

The [Viewer](MVC.FX#MVC.FX:viewer) package contains the [IViewer](MVC.FX#iviewer-abstractviewer) abstraction and the related [AbstractViewer](MVC.FX#iviewer-abstractviewer) realization.

![](images/mvc/GEF-MVC-viewer.png "GEF-MVC-viewer.png")

<div id="MVC.FX:Viewer">
</div>
### Viewer

-   **package: org.eclipse.gef.mvc.fx.viewer**

The [Viewer](MVC.FX#mvcfx:viewer) package contains a JavaFX-specific [IViewer](MVC.FX#iviewer-abstractviewer) implementation.

![](images/mvc/GEF-MVC-FX-viewer.png "GEF-MVC-FX-viewer.png")

#### IViewer, AbstractViewer

An `IViewer` is the container for an [IVisualPart](MVC.FX#ivisualpart-abstractvisualpart) hierarchy and provides a link to the [IDomain](MVC.FX#idomain-abstractdomain).

#### FXViewer

The `FXViewer` is a JavaFX-specific [IViewer](MVC.FX#iviewer-abstractviewer) implementation. It provides an [org.eclipse.gef.fx.nodes.InfiniteCanvas](FX#infinitecanvas) as its visual control, to which the [FXRootPart](MVC.FX#fxrootpart) adds respective top-level children.

* * *

MVC.UI
------

-   **feature: org.eclipse.gef.mvc.ui**
-   **bundle: org.eclipse.gef.mvc.ui**

The [MVC.UI](MVC.FX#mvcui) module of [MVC](MVC) provides aspects for an integration into the Eclipse UI:

-   Binding the operation history from the Eclipse Workbench.
-   An [UndoablePropertySheetPage](MVC.FX#undoablepropertysheetpage-undoablepropertysheetentry) for contribution to the Eclipse 'Properties' view.

MVC.FX.UI
---------

-   **feature: org.eclipse.gef.mvc.fx.ui**
-   **bundle: org.eclipse.gef.mvc.fx.ui**

The [MVC.FX.UI](MVC.FX#mvcfxui) module of [MVC](MVC) provides JavaFX-specific aspects for an integration into the Eclipse UI.

* * *

<div id="MVC.UI:Root">
</div>

### {Root}

-   **package: org.eclipse.gef.mvc.ui**

![](images/mvc/GEF-MVC-UI-root.png "GEF-MVC-UI-root.png")

<div id="MVC.FX.UI:Root">
</div>
### {Root}

-   **package: org.eclipse.gef.mvc.fx.ui**

The [{Root}](MVC.FX#mvcfxui:root) package contains a Guice Module which binds an [org.eclipse.jface.viewers.ISelectionProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.jface.viewers.ISelectionProvider.html) and handles the construction of an FXCanvas to render the JavaFX scene graph.

![](images/mvc/GEF-MVC-FX-UI-root.png "GEF-MVC-FX-UI-root.png")

#### MvcUiModule

The `MvcUiModule` contains bindings for the Eclipse integration. Currently, only a binding for the [org.eclipse.core.commands.operations.IOperationHistory](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IOperationHistory.html) of the Eclipse workbench is provided, so that operations executed in the context of an [IDomain](MVC.FX#idomain-abstractdomain) are undoable/redoable from the Eclipse UI.

#### MvcFxUiModule

The `MvcFxUiModule` contains bindings for the JavaFX/Eclipse integration.

* * * 

<div id="MVC.UI:Parts">
</div>

### Parts

-   **package: org.eclipse.gef.mvc.ui.parts**

![](images/mvc/GEF-MVC-UI-parts.png "GEF-MVC-UI-parts.png")

<div id="MVC.FX.UI:Parts">
</div>
### Parts

-   **package: org.eclipse.gef.mvc.fx.ui.parts**

The [Parts](MVC.FX#mvcfxui:parts) package contains spcific [org.eclipse.ui.part.ViewPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/part/ViewPart.html) and [org.eclipse.ui.part.EditorPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/part/EditorPart.html) implementations which wrap an FXCanvas.

![](images/mvc/GEF-MVC-FX-UI-parts.png "GEF-MVC-FX-UI-parts.png")

<small>The JavaFX-unrelated classes in this package will be moved to the [MVC.UI](MVC.FX#mvcui) module as outlined in Bugzilla [\#469478](https://bugs.eclipse.org/bugs/show_bug.cgi?id=469478).</small>

#### ISelectionProviderFactory

The `ISelectionProviderFactory` interface can be used to implement a factory that creates an [org.eclipse.jface.viewers.ISelectionProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.jface.viewers.ISelectionProvider.html) for a given [org.eclipse.ui.IWorkbenchPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.IWorkbenchPart.html).

#### ContentSelectionProvider

The `ContentSelectionProvider` is an implementation of the [org.eclipse.jface.viewers.ISelectionProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.jface.viewers.ISelectionProvider.html) interface that provides the content elements of the currently selected [IContentParts](MVC.FX#icontentpart-abstractcontentpart), and can select [IContentParts](MVC.FX#icontentpart-abstractcontentpart) based on their content elements.

#### FXEditor

The `AbstractFXEditor` is a [org.eclipse.ui.part.EditorPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.part.EditorPart.html) extension, which can be used to embed an editor, based on [MVC.FX](MVC.FX#mvcfx), into the Eclipse UI.

#### FXEditorActionBarContributor

The `FXEditorActionBarContributor` is an [org.eclipse.ui.part.EditorActionBarContributor](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.part.EditorActionBarContributor.html) extension, which lets the undo/redo action group of the corresponding [org.eclipse.ui.part.IEditorPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.part.IEditorPart.html) contribute to the action bars.

#### FXView

The `AbstractFXView` is a [org.eclipse.ui.part.ViewPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/part/ViewPart.html) extension, which can be used to embed a viewer, based on [MVC.FX](MVC.FX#mvcfx), into the Eclipse UI.

#### DeleteActionHandler

The `DeleteActionHandler` handles deletion based on the selected [IContentParts](MVC.FX#icontentpart-abstractcontentpart).

* * *

<div id="MVC.UI:Properties">
</div>

### Properties

-   **package: org.eclipse.gef.mvc.ui.properties**

![](images/mvc/GEF-MVC-UI-properties.png "GEF-MVC-UI-properties.png")

### Properties

-   **package: org.eclipse.gef.mvc.fx.ui.properties**

The [Properties](MVC.FX#properties) package provides support for integrating JavaFX-related cell editors into the Eclipse 'Properties' view.

![](images/mvc/GEF-MVC-FX-UI-properties.png "GEF-MVC-FX-UI-properties.png")

#### IPropertySheetPageFactory

The `IPropertySheetPageFactory` interface allows to implement a factory to create an [org.eclipse.ui.views.properties.IPropertySheetPage](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/views/properties/IPropertySheetPage.html) for an [org.eclipse.ui.IWorkbenchPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/IWorkbenchPart.html).

#### UndoablePropertySheetPage, UndoablePropertySheetEntry

The `UndoablePropertySheetPage` is a [org.eclipse.ui.views.properties.PropertySheetPage](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.views.properties.PropertySheetPage.html) extension that allows to perform undo/redo of property value changes also in case the viewer/editor is not active.

The `UndoablePropertySheetEntry` provides undo support for changes made to [org.eclipse.ui.views.properties.IPropertySource](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/views/properties/IPropertySource.html) by the Eclipse 'Properties' view. Clients can construct a [org.eclipse.ui.views.properties.PropertySheetPage](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/views/properties/PropertySheetPage.html) and use this class as the root entry. All changes made to property sources displayed on that page will be done using the provided [org.eclipse.core.commands.operations.IOperationHistory](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IOperationHistory.html).

#### SetPropertyValueOperation

The `SetPropertyValueOperation` can be used to set or reset the value of a property. It is used by the [UndoablePropertySheetEntry](MVC.FX#undoablepropertysheetpage-undoablepropertysheetentry).

#### ContentPropertySourceAdapterFactory

The `ContentPropertySourceAdapterFactory` adapts the content model objects of [IContentPart](MVC.FX#icontentpart-abstractcontentpart) to [org.eclipse.ui.views.properties.IPropertySource](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/views/properties/IPropertySource.html).

#### FXPaintPropertyDescriptor

An `FXPaintPropertyDescriptor` is a property descriptor that integrates an [org.eclipse.gef.fx.jface.FXPaintLabelProvider](FX#fxpaintlabelprovider) and [org.eclipse.gef.fx.jface.FXPaintCellEditor](FX#fxpaintcelleditor).

* * *

Migration from GEF (MVC) 3.x to MVC, MVC.FX, MVC.UI, MVC.FX.UI
--------------------------------------------------------------

[MVC](MVC) was written completely from scratch. While some proven concepts have been transferred from GEF (MVC) 3.x, central concepts and mechanisms have been reworked. The most notable differences are:

-   More modularity, separating out Eclipse Workbench UI dependencies: While GEF (MVC) 3.x provided a single bundle (with Eclipse UI dependencies), [MVC](MVC) clearly separates out those dependencies into the [MVC.UI](MVC.FX#mvcui) and [MVC.FX.UI](MVC.FX#mvcfxui) bundles, so that standalone graphical applications can be realized based on [MVC](MVC.FX#mvc) and [MVC.FX](MVC.FX#mvcfx) alone. Furthermore, rendering toolkit independent abstractions (provided by [MVC](MVC.FX#mvc)) are now clearly separated from rendering toolkit (i.e. JavaFX) specific concretizations (provided by [MVC.FX](MVC.FX#mvcfx).
-   Usage of JavaFX instead of SWT/Draw2d.
-   Usage of adapter pattern throughout: While GEF (MVC) 3.x only used the Eclipse Platform provided adaptable pattern for Eclipse Workbench UI integration tasks (e.g. integration with properties view), this mechanism is used intensively within [MVC](MVC) to configure the complete graphical application. That is, tools and viewers are adapted to the domain, viewer models and the root part are adapted to the viewer, policies and behaviors are adapted to visual parts.
-   Usage of dependency injection
-   Own visual parts for feedback and handles (compared to 'lightweight' feedback)
-   Separation of policies (passive, invoked by tools) and behaviors (active, listening for changes)
-   Separation of interaction policies (directly invoked by tools, related to interaction) and transaction policies (called by interaction policies, realize the content manipulation)
-   Pure interaction-gesture-based tools without own transactional logic (compared to monolithic 'selection tool'): In contrast to GEF (MVC) 3.x, where tools were dedicated to certain semantic operations (creation, selection, etc.), tools are now pretty dumb and dedicated to interaction gestures (click/drag, scroll, etc.), and forward all interactions to respective interaction policies. While the tools provides the transactional context (i.e. it opens and closes a respective operation via the domain, so that all operations that are executed as a result of the interaction can be undone together) they do not translate the gesture-based interaction into semantical operations themselves. This responsibility lies with the interaction policies alone. Where a GEF (MVC) 3.x application had thus to specialize one of the default tools to add different semantic behavior, this can now be achieved by registering different interaction policies, which is much more lightweight.
