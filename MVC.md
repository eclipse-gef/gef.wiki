*Note to non-wiki readers: This documentation is generated from the GEF@github.com wiki - if you have corrections or additions it would be awesome if you could contribute them to [the original wiki page](https://github.com/eclipse/gef/wiki/MVC)*.

Introduction
------------

The <span style="color:#05124E">[MVC](MVC)</span> component provides support for building up graphical applications based on a model-view-controller architecture. It is internally composed out of two modules, which provide JavaFX-specific abstractions (**[MVC.FX](MVC#mvcfx)**) and a related Eclipse UI-integration (**[MVC.FX.UI](MVC#mvcfxui)**). In addition there is a deployed [MVC Logo Example](https://github.com/eclipse/gef/wiki/MVC-Logo-Example#logo-example-standalone-eclipse-ui-web "wikilink").

![](images/mvc/components.mvc.jpeg)

* * *

MVC.FX
------

-   **feature: org.eclipse.gef.mvc.fx**
-   **bundle: org.eclipse.gef.mvc.fx**

As indicated by its name, the [MVC.FX](MVC#mvcfx) module of [MVC](MVC) provides a model-view-controller architecture that can be used to build up graphical editors and views. It is bound to [JavaFX](http://docs.oracle.com/javase/8/javase-clienttechnologies.htm) but provides abstractions and implementations that are independent of the Eclipse UI. 

In good tradition with [GEF (MVC) 3.x](https://www.eclipse.org/gef/gef_mvc/index.php), 'controllers' are referred to as 'parts', while the term 'visual part' instead of 'edit part' is used here, to depict that the MVC framework is not limited to editors alone. A graphical application is thus composed of one or more *viewers*, where each *viewer* ([IViewer](MVC#iviewer-abstractviewer)) is populated by a set of *visual parts* ([IVisualPart](MVC#ivisualpart-abstractvisualpart)), which control the visuals that are rendered inside the viewer's controls. Those *visual parts* that are responsible of controlling to be visualized contents, are referred to as *content parts* ([IContentPart](MVC#icontentpart-abstractcontentpart)). They are accompanied by *feedback parts* ([IFeedbackPart](MVC#ifeedbackpart-abstractfeedbackpart)) and *handle parts* ([IHandlePart](MVC#ihandlepart-abstracthandlepart)), which do not control visualized contents but feedback or handle visuals that are needed for user interaction. All visual parts are arranged in a hierarchy (which resembles the hierarchy of visuals) that is rooted by a 'root part' ([IRootPart](MVC#irootpart-abstractrootpart)).

Besides the *parent-child* relationship that establishes the hierarchy, *visual parts* may also be related to each other by means of an *anchorage-anchor* relationship. That is, a *visual part* that is placed at an arbitrary location within the hierarchy may be *anchored* on another *anchorage* part. As the visual part hierarchy has to correspond to the visual hierarchy, this mechanism is very useful when parts that control visuals that are placed in arbitrary places within the visual hierarchy have to be related to each other. In a graphical application that usually organizes visuals into layers, it can for instance be used to update feedback or handles. By explicitly anchoring a *feedback part* on an underlying (*anchorage*) target *content part*, the *feedback part* inter alia obtains the necessary hooks to listen for changes of the *content part* visual (e.g. position changes) and to update its own feedback visual accordingly.

A user interaction is comprised of one or more (interleaving) gestures, for example, a mouse-based press-drag-release gesture, or a touch-based pinch-spread gesture. *Gestures* ([IGesture](MVC#igesture-abstracttool)) are thus used to interact with the parts inside a viewer. Each gesture comprises a continuous sequence of relevated events produced by a user via a single input device (while mouse events may contain information about pressed modifier keys, a key press-release gesture is considered to be conceptually independent). The gesture that initiates an interaction is responsible of determining the respective target part that can handle the interaction. The handling of an interaction is not performed directly by the target part, but by a *Handler* ([IHandler](MVC#ihandler-abstractpolicy)) that is bound to it. A handler is a (passive) strategy that encapsulates a certain undoable logic that is carried out by transactional operations, which might eventually be constructed by so-called policies. All gestures that are involved in an interaction take this into account, as they locate target parts by evaluating their supported handlers, and interacting with these handlers instead of the part itself. In case of mouse events, handler resolution is performed through hit-testing, while for keyboard interaction a respective 'focus' part is considered. By default, the initiating gesture will identify the interaction handler(s), and interleaving gestures will forward their events to this/these handler(s) in case it is/they are capable of handling the interaction. A handler may thus handle multiple (interleaving) gestures (e.g. pressing keys while dragging the mouse).

The response to an interaction is encapsulated into a (compound) operation, which is locally executed during the interaction to indicate 'live' feedback to the user. The active handler may handle the response to an interaction directly, e.g. by providing an operation that manipulates the viewer state (e.g. changing the current selection when the target part gets clicked), or it can delegate it to certain *policies* ([IPolicy](MVC#ipolicy-abstractbehavior)). They are attached to parts as well and encapsulate certain 'shared' logic. The gesture that concludes the interaction is responsible of executing the (compound) operation in a single (undoable) transaction. As an interaction may span several viewers (e.g. a drag/drop operation), gestures are bound to a *domain* ([IDomain](MVC#idomain-abstractdomain)), which also all viewers that make up a graphical application are bound to. The *domain* maintains a global operation history and facilities to initialize and commit transactions.  

The viewer state (e.g. the current selection), which might be manipulated as the result of an interaction, is represented by means of dedicated models (e.g. [SelectionModel](MVC#selectionmodel)), which are bound to each viewer. As changes to the viewer state, as well as to the visualized contents, may lead to necessary viewer updates as well, behaviors ([IBehavior](MVC#ibehavior-abstractbehavior)) may be bound to parts similar to policies. In contrast to policies, behaviors are active themselves, that is, they will actively listen for changes (e.g. newly added content) and perform a certain. Behaviors are also responsible of creating and disposing respective *visual parts* as needed (e.g. to update selection feedback as a result of changes to the selection model). In contrast to policies, the reactions performed by behaviors are not executed on the operation history and are thus not undoable.

* * *

<div id="MVC.FX:Root">
</div>

### [{Root}](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx)

-   **package: org.eclipse.gef.mvc.fx**

The [{Root}](MVC#mvcfx:root) package contains a Guice Module ([com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html)) with default bindings for [MVC.FX](MVC#mvcfx).

#### [MvcFxBundle](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/MvcFxBundle.java)

The `MvcFxBundle` is the bundle activator of the MVC.FX bundle.

#### [MvcFxModule](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/MvcFxModule.java)

The `MvcFxModule` defines methods that register certain default bindings, which can be refined (overridden) by sub-classes. It also defines a couple of (empty) hook methods for bindings that subclasses should define.

* * *

<div id="MVC.FX:Behaviors">
</div>

### [Behaviors](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors)

-   **package: org.eclipse.gef.mvc.fx.behaviors**

The [Behaviors](MVC#MVC.FX:behaviors) package contains the [IBehavior](MVC#ibehavior-abstractbehavior) and [AbstractBehavior](MVC#ibehavior-abstractbehavior) definitions, as well as various [IBehavior](MVC#ibehavior-abstractbehavior) implementations.

#### [IBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/IBehavior.java), [AbstractBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/AbstractBehavior.java)

An `IBehavior` is bound to an [IVisualPart](MVC#ivisualpart-abstractvisualpart), referred to as the *host* of the behavior. It actively listens to changes (usually of a viewer model like the [SelectionModel](MVC#selectionmodel)) that affect its host and encapsulates a (not undoable) reaction to these changes, like showing or hiding feedback or handles. The [SelectionBehavior](MVC#selectionbehavior) for instance listens to changes of the [SelectionModel](MVC#selectionmodel) and generates (or removes) selection feedback and handles in case its host is selected or deselected. To support proper registration of listeners, `IBehavior` extends [org.eclipse.gef.common.activate.IActivatable](Common#iactivatable), so it is activated/deactivated by its host whenever the host itself is activated/deactivated. Registering and unregistering of listeners can thus be performed during activation and deactivation, respectively.

An `IBehavior` is similar to an [IPolicy](MVC#ipolicy-abstractpolicy) in that it is bound to an [IVisualPart](MVC#ivisualpart-abstractvisualpart). However, policies are not active by themselves (they are always called from the outside). Further, the response of an `IBehavior` is not meant to be undoable, whereas the response of an [IPolicy](MVC#ipolicy-abstractpolicy) is.

The `AbstractBehavior` handles activation and deactivation and provides methods to add/remove feedback and handle parts using the [IFeedbackPartFactory](MVC#ifeedbackpartfactory) and [IHandlePartFactory](MVC#ihandlepartfactory) of the [IViewer](MVC#iviewer-abstractviewer).

#### [ConnectionClickableAreaBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/ConnectionClickableAreaBehavior.java)

The `ConnectionClickableAreaBehavior` controls the size of the connection's curve node (invisible) clickable area dependent on the zoom level. This allows to 'hit' connections even when the zoom level is very low.

#### [ContentBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/ContentBehavior.java), [ContentPartPool](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/ContentPartPool.java)

Conceptually, the content parts manifest a 'projection' of the contents of a viewer towards its visualization. They are created recursively, beginning with those contents elements referred to by the viewer's contents property. By providing respective hook methods (getContentChildrenUnmodifiable() and getContentAnchoragesUnmodifiable()) each content part indicates for which child content elements additional content parts are to be created, and to which content parts it is to be attached. The `ContentBehavior` listens for content changes (on the viewer contents property as well as on the content children and anchorages of all content parts) to initiate a content synchronization. During a content synchronization, the currently existing content parts are checked against the current content objects, so that content parts are created or removed as needed, and respective parent-child and anchored-anchorage relations are established as inferred from the contents via the hook methods of the content parts. 

A content part that is removed is stored in a `ContentPartPool`, so that it can be re-used if it is needed later, and does not have to be re-created.

#### [FocusBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/FocusBehavior.java)

The `FocusBehavior` is listening for [FocusModel](MVC#focusmodel) changes and transfers them over to JavaFX.

#### [GridBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/GridBehavior.java)

The `GridBehavior` is listening for [GridModel](MVC#gridmodel) changes in order to apply those changes to the GridLayout of the [IViewer](MVC#iviewer-abstractviewer).

#### [HoverBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/HoverBehavior.java), [HoverIntentBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/HoverIntentBehavior.java)

The `HoverBehavior` and `HoverIntentBehavior` react to [HoverModel](MVC#hovermodel) changes. They are attached to the [IRootPart](MVC#irootpart) and will handle creation of feedback and handles for transient hover (mouse moved over visual) and intended hover (mouse stays over visual). Usually, `HoverBehavior` will care about creation of feedback, while handles are created by `HoverIntentBehavior`.

#### [RevealPrimarySelectionBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/RevealPrimarySelectionBehavior.java)

The `SelectionBehavior` reacts to [SelectionModel](MVC#selectionmodel) changes. The `RevealPrimarySelectionBehavior` ensures that the primarily selected part is made visual within the viewport of the viewer.

#### [SelectionBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/SelectionBehavior.java)

The `SelectionBehavior` reacts to [SelectionModel](MVC#selectionmodel) changes. It generates feedback/handles when the part is selected.

#### [SnappingBehavior](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/behaviors/SnappingBehavior.java)

The `SnappingBehavior` listens for [SnappingModel](MVC#snappingmodel) changes and generates 'alignment' feedback.

* * *

<div id="MVC.FX:Domain">
</div>

### [Domain](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/domain)

-   **package: org.eclipse.gef.mvc.fx.domain**

The [Domain](MVC#mvcfx:domain) package contains contains the [IDomain](MVC#idomain-abstractdomain) abstraction and a related default realization.

#### [IDomain](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/domain/IDomain.java), [HistoricizingDomain](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/domain/HistoricizingDomain.java)

The `IDomain` represents the collective state of a graphical application, i.e. it is composed of all [IViewers](MVC#iviewer-abstractviewer) and [IGesture](MVC#igesture-abstractgesture). Additionally, the `IDomain` provides means to execute (undoable) transactions, which is used by gestures/handlers to change the state of the application.

The `HistoricizingDomain` is the default implementation of IDomain that internally uses an [org.eclipse.core.commands.operations.IOperationHistory](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IOperationHistory.html) and an [org.eclipse.core.commands.operations.IUndoContext](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IUndoContext.html) to realize undoable transactions. 

* * *

<div id="MVC.FX:Gestures">
</div>

### [Gestures](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/gestures)

-   **package: org.eclipse.gef.mvc.fx.gestures**

The [Gestures](MVC#mvc.fx:gestures) package contains the [IGesture](MVC#igesture-abstractgesture) abstraction and its related [AbstractGesture](MVC#igesture-abstractgesture) realization.

#### [IGesture](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/gestures/IGesture.java), [AbstractGesture](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/gestures/AbstractGesture.java)

An `IGesture` delegates input events to corresponding (interaction) [IHandlers](MVC#ihandler-abstracthandler), which are actually responsible of handling the interaction. An interaction usually consists of more than one gesture, so gestures may be interleaving. While each gesture maintains a list of active handlers, by default, a gesture resolves handlers by first checking the active handlers of already running gestures. All those handlers, which can also handle the new gesture (i.e. they implement the flag interface) will be considered as active handlers also by the new gesture. If at least one active handler has been resolved this way, no additional handlers will be resolved. Otherwise active handlers for the new scene are resolved as by the initial gesture).

#### [ClickDragGesture](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/gestures/ClickDragGesture.java)

The `ClickDragGesture` registers listeners for mouse click and drag interactions. The target [IVisualPart](MVC#ivisualpart-abstractvisualpart) is determined by searching the visual part hierarchy, beginning at the part that controls the visual, which was pressed, until a part is found that supports at least one [IOnClickHandler](MVC#ionclickhandler) or [IOnDragHandler](MVC#iondraghandler), respectively.

#### [HoverGesture](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/gestures/HoverGesture.java)

The `HoverGesture` registers listeners for mouse hover interaction, i.e. mouse enter and mouse exit events for visuals. The target [IVisualPart](MVC#ivisualpart-abstractvisualpart) is determined by searching the visual part hierarchy, beginning at the part that controls the visual, which was hovered, until a part is found that supports at least one [IOnHoverHandler](MVC#ionhoverhandler). The HoverGesture also supports "hover intent", i.e. holding the mouse over a visual and keeping it still for some delay, which is used for the addition/removal of hover (intent) handles by default.

#### [PinchSpreadGesture](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/gestures/PinchSpreadGesture.java)

The `PinchSpreadGesture` registers listeners for touch pinch/spread gesture interaction, i.e. moving two fingers apart or bringing them together (the default zoom gesture on many touch displays). The target [IVisualPart](MVC#ivisualpart-abstractvisualpart) is determined by searching the visual part hierarchy, beginning at the part that controls the visual, which was touched, until a part is found that supports at least one [IOnPinchSpreadHandler](MVC#ionpinchspreadhandler).

#### [RotateGesture](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/gestures/RotateGesture.java)

The `RotateGesture` registers listeners for touch rotate gesture interaction, i.e. moving two fingers around each other (or moving one finger around another). The target [IVisualPart](MVC#ivisualpart-abstractvisualpart) is determined by searching the visual part hierarchy, beginning at the part that controls the visual, which was touched, until a part is found that supports at least one [IOnRotateHandler](MVC#ionrotatehandler).

#### [ScrollGesture](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/gestures/ScrollGesture.java)

The `ScrollGesture` registers listeners for scroll interaction, which may either be mouse wheel scrolling, or touch scrolling, i.e. dragging two fingers up or down. The target [IVisualPart](MVC#ivisualpart-abstractvisualpart) is determined by searching the visual part hierarchy, beginning at the part that controls the visual, which was scrolled or touched, until a part is found that supports at least one [IOnScrollHandler](MVC#ionscrollhandler).

#### [TypeStrokeGesture](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/gestures/TypeStrokeGesture.java)

The `TypeStrokeGesture` registers listeners for keyboard interaction. When resolving [IOnTypeHandler](MVC#iontypehandler) and [IOnStrokeHandler](MVC#ionstrokehandler), the content part controlling the current focus figure will be used as a starting point (it should correspond to the current focus part of the [FocusModel](MVC#focusmodel), as the focus figure is synchronized with it).

* * *

<div id="MVC.FX:Handlers">
</div>

### [Handlers](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers)

-   **package: org.eclipse.gef.mvc.fx.handlers**

The [Handlers](MVC#mvcfx:handlers) package contains contains the [IHandler](MVC#ihandler) abstractions for various supported gestures as well as related default implementations.

#### [IHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/IHandler.java), [AbstractHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/AbstractHandler.java)

An `IHandler` encapsulates the response to an interaction gesture into a transactional operation. The operation may be directly constructed or a policy may be used for this purpose.

#### [IOnClickHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/IOnClickHandler.java)

An `IOnClickHandler` is called upon mouse click events by the [ClickDragGesture](MVC#fxclickdraggesture). You can use it as an adapter on any [IVisualPart](MVC#ivisualpart-abstractvisualpart) for which mouse click interaction is desired.

#### [IOnDragHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/IOnDragHandler.java)

An `IOnDragHandler` is called during a mouse press-drag-release gesture by the [ClickDragGesture](MVC#fxclickdraggesture). You can use it as an adapter on any [IVisualPart](MVC#ivisualpart-abstractvisualpart) for which mouse drag interaction is desired.

#### [IOnHoverHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/IOnHoverHandler.java)

An `IOnHoverHandler` is called upon mouse hover by the [HoverGesture](MVC#fxhovergesture). You can use it as an adapter on any [IVisualPart](MVC#ivisualpart-abstractvisualpart) for which mouse hover interaction is desired.

#### [IOnPinchSpreadHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/IOnPinchSpreadHandler.java)

An `IOnPinchSpreadHandler` is called during a pinch/spread touch gesture by the [PinchSpreadGesture](MVC#fxpinchspreadgesture). You can use it as an adapter on any [IVisualPart](MVC#ivisualpart-abstractvisualpart) for which pinch/spread touch interaction is desired.

#### [IOnRotateHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/IOnRotateHandler.java)

An `IOnRotateHandler` is called during a rotate touch gesture by the [RotateGesture](MVC#rotategesture). You can use it as an adapter on any [IVisualPart](MVC#ivisualpart-abstractvisualpart) for which rotate touch interaction is desired.

#### [IOnScrollHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/IOnScrollHandler.java)

An `IOnScrollHandler` is called upon mouse wheel scrolling or during a touch scroll gesture by the [ScrollGesture](MVC#scrollgesture). You can use it as an adapter on any [IVisualPart](MVC#ivisualpart-abstractvisualpart) for which scroll interaction is desired.

#### [IOnStrokeHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/IOnStrokeHandler.java)

An `IOnStrokeHandler` is called upon key presses and releases by the [TypeStrokeGesture](MVC#typestrokegesture). You can use it as an adapter on any [IVisualPart](MVC#ivisualpart-abstractvisualpart) for which keyboard interaction is desired.

#### [IOnTypeHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/IOnTypeHandler.java)

An `IOnTypeHandler` is called upon key presses and releases by the [TypeStrokeGesture](MVC#typestrokegesture). You can use it as an adapter on any [IVisualPart](MVC#ivisualpart-abstractvisualpart) for which keyboard interaction is desired.

#### [BendFirstAnchorageOnSegmentHandleDragHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/BendFirstAnchorageOnSegmentHandleDragHandler.java)

The `BendFirstAnchorageOnSegmentHandleDragHandler` is an [IOnDragHandler](MVC#iondraghandler) which can be applied to [SegmentHandlePart](MVC#abstracthandlepart-abstractsegmenthandlepart-circlesegmenthandlepart-rectanglesegmenthandlepart-squaresegmenthandlepart) to bend the host's first anchorage, i.e. manipulate the [org.eclipse.gef.fx.nodes.Connection](FX#connection) visual of the first anchorage of the host [SegmentHandlePart](MVC#abstracthandlepart-abstractsegmenthandlepart-circlesegmenthandlepart-rectanglesegmenthandlepart-squaresegmenthandlepart). It uses the [BendConnectionPolicy](MVC#bendconnectionpolicy) of the first anchorage.

#### [BendOnSegmentDragHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/BendOnSegmentDragHandler.java)

The `BendOnSegmentDragHandler` is an [IOnDragHandler](MVC#iondraghandler) that can be used to drag individual segments of a [Connection](FX#connection) with an orthogonal [org.eclipse.gef.fx.nodes.OrthogonalRouter](FX#iconnectionrouter-straightrouter-orthogonalrouter). It is based on the [BendConnectionPolicy](MVC#bendconnectionpolicy) of its host.

#### [DeleteSelectedOnTypeHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/DeleteSelectedOnTypeHandler.java)

The `DeleteSelectedOnTypeHandler` is an [IOnTypePolicy](MVC#iontypepolicy) that deletes the selected parts when pressing the \<Delete\> key.

#### [FocusAndSelectOnClickHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/FocusAndSelectOnClickHandler.java)

The `FocusAndSelectOnClickHandler` is an [IOnClickHandler](MVC#ionclickhandler) that focusses and selects the host part upon mouse click. It manipulates the [FocusModel](MVC#focusmodel) and [SelectionModel](MVC#selectionmodel).

#### [HoverOnHoverHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/HoverOnHoverHandler.java)

The `HoverOnHoverHandler` is an [IOnHoverHandler](MVC#ionhoverhandler) that hovers the host part upon mouse hover. It manipulates the [HoverModel](MVC#hovermodel).

#### [MarqueeOnDragHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/MarqueeOnDragHandler.java)

The `MarqueeOnDragHandler` is an [IOnDragHandler](MVC#iondraghandler) that can be used to span a marquee selection area covering multiple parts using mouse drag. It manipulates the [SelectionModel](MVC#selectionmodel).

#### [PanOnStrokeHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/PanOnStrokeHandler.java)

The `PanOnStrokeHandler` is an [IOnTypeHandler](MVC#iontypehandler) that changes the scroll offset of the [org.eclipse.gef.fx.nodes.InfiniteCanvas](FX#infinitecanvas) of the content [InfiniteCanvasViewer](MVC#infinitecanvasviewer) upon arrow key presses. It is based on the [ChangeViewportPolicy](MVC#changeviewportpolicy) of the [IRootPart](MVC#irootpart).

#### [PanOrZoomOnScrollHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/PanOrZoomOnScrollHandler.java)

The `PanOrZoomOnScrollHandler` changes the scroll offset or zoom level of the [org.eclipse.gef.fx.nodes.InfiniteCanvas](FX#infinitecanvas) of the content [InfiniteCanvasViewer](MVC#infinitecanvasviewer) upon mouse/touch scroll events. It is based on the [ChangeViewportPolicy](MVC#changeviewportpolicy) of the [IRootPart](MVC#irootpart).

#### [ResizeTransformSelectedOnHandleDragHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/ResizeTransformSelectedOnHandleDragHandler.java)

The `ResizeTransformSelectedOnHandleDragHandler` is an [IOnDragHandler](MVC#iondraghandler) that can be applied to [SegmentHandlePart](MVC#abstracthandlepart-abstractsegmenthandlepart-circlesegmenthandlepart-rectanglesegmenthandlepart-squaresegmenthandlepart) to resize and relocate the first anchorage of its host on mouse drag. It is based on [ResizePolicy](MVC#resizepolicy) and [TransformPolicy](MVC#transformpolicy) of the selected parts.

#### [ResizeTranslateFirstAnchorageOnHandleDragHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/ResizeTranslateFirstAnchorageOnHandleDragHandler.java)

The `ResizeTranslageFirstAnchorageOnHandleDragHandler` is an [IOnDragHandler](MVC#iondraghandler) that that can be applied to [SegmentHandlePart](MVC#abstracthandlepart-abstractsegmenthandlepart-circlesegmenthandlepart-rectanglesegmenthandlepart-squaresegmenthandlepart) to resize and transform the visual of its host's first anchorage on mouse drag. It is based on the [ResizePolicy](MVC#resizepolicy) and [TransformPolicy](MVC#transformpolicy) of the host's first anchorage.

#### [RotateSelectedOnHandleDragHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/RotateSelectedOnHandleDragHandler.java)

The `RotateSelectedOnHandleDragPolicy` is an [IFXOnDragPolicy](MVC#ifxondragpolicy) that that can be applied to [SegmentHandlePart](MVC#abstracthandlepart-abstractsegmenthandlepart-circlesegmenthandlepart-rectanglesegmenthandlepart-squaresegmenthandlepart) to rotate the selected parts on mouse drag. It is based on the [TransformPolicy](MVC#transformpolicy) of the selected parts.

#### [RotateSelectedOnRotateHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/RotateSelectedOnRotateHandler.java)

The `RotateSelectedOnRotateHandler` is an is an [IOnRotateHandler](MVC#ionrotatehandler) that rotates the selected parts with a touch rotate gesture. It is based on the [TransformPolicy](MVC#transformpolicy) of the selected parts.

#### [SelectAllOnTypeHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/SelectAllOnTypeHandler.java)

The `SelectAllOnTypeHandler` is an [IOnTypeHandler](MVC#iontypehandler) that selects all content parts of the viewer.

#### [SelectFocusedOnTypeHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/SelectFocusedOnTypeHandler.java)

The `SelectFocusedOnTypeHandler` is an [IOnTypeHandler](MVC#iontypehandler) that selects/deselects the focus element on (select) key type. It manipulates the [FocusModel](MVC#focusmodel).

#### [TranslateSelectedOnDragHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/TranslateSelectedOnDragHandler.java)

The ` TranslateSelectedOnDragHandler` is an [IOnDragHandler](MVC#iondraghandler) that relocates the host visual when dragging with the mouse. It is based on the [TransformPolicy](MVC#transformpolicy) of its host.

#### [TraverseFocusOnTypeHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/TraverseFocusOnTypeHandler.java)

The `TraverseFocusOnTypeHandler` is an [IOnTypeHandler](MVC#iontypehandler) that traverses the focus element on (tab) key type. It manipulates the [FocusModel](MVC#focusmodel).

#### [ZoomOnPinchSpreadHandler](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/handlers/ZoomOnPinchSpreadHandler.java)

The `ZoomOnPinchSpreadHandler` is an is an [IOnPinchSpreadHandler](MVC#ionpinchspreadhandler) the [InfiniteCanvas](FX#infinitecanvas) of the content [FXViewer](MVC#fxviewer) with a touch pinch/spread gesture. It is based on the [ChangeViewportPolicy](MVC#changeviewportpolicy) of its host.

* * *

<div id="MVC.FX:Models">
</div>

### [Models](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/models)

-   **package: org.eclipse.gef.mvc.fx.models**

The [Models](MVC#MVC.FX:models) package contains all viewer models, i.e. the data constituting a viewer state.

#### [FocusModel](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/models/FocusModel.java)

The `FocusModel` stores the [IVisualPart](MVC#ivisualpart-abstractvisualpart) with keyboard focus, i.e. the part that will receive all keyboard input.

#### [GridModel](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/models/GridModel.java)

The `GridModel` stores the viewer's background grid settings:

-   *show-grid*, `true` or `false`, indicates whether to show the grid, or not.
-   *zoom-grid*, `true` or `false`, indicates whether to zoom the grid, or not.
-   *grid-cell-width*, `Double`, specifies the width of grid cells.
-   *grid-cell-height*, `Double`, specifies the height of grid cells.

#### [HoverModel](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/models/HoverModel.java)

The `HoverModel` stores the currently hovered [IVisualPart](MVC#ivisualpart-abstractvisualpart).

#### [SelectionModel](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/models/SelectionModel.java)

The `SelectionModel` stores all currently selected [IContentParts](MVC#icontentpart-abstractcontentpart).

#### [SnappingModel](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/models/SnappingModel.java)

The `SnappingModel` stores all currently available snapping locations, which is used to indicate alignment feedback.

* * *

<div id="MVC.FX:Operations">
</div>

### [Operations](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations)

-   **package: org.eclipse.gef.mvc.fx.operations**

The [Operations](MVC#mvcfx:operations) package contains all [IUndoableOperation](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IUndoableOperation.html) implementations contributed by [MVC.FX](MVC#mvcfx).

#### [ITransactionalOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/ITransactionalOperation.java)

The `ITransactionalOperation` is a specialization of [org.eclipse.core.commands.operations.IUndoableOperation](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IUndoableOperation.html). 

An `ITransactionalOperation`can be queried for content relevance of a change via isContentRelevant(). This allows to filter out non-content related operations in the operation history. Further, an `ITransactionalOperation` should be safe against repeated execution. This is required, as they are continuously executed during an interaction to indicate 'live feedback'. Therefore, execute() and redo() should always transfer a given 'current' state to a dedicated 'final' state, while undo() should always transfer a 'current' state back to the 'initial' state (when the operation was created). After having been executed, an `ITransactionalOperation` will only be added to the operation history, if it actually had an effect. An isNoop() callback is provided to compare the 'initial' against the 'final' state in order to decide this.

#### [AbstractCompositeOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/AbstractCompositeOperation.java), [ForwardUndoCompositeOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/ForwardUndoCompositeOperation.java), [ReverseUndoCompositeOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/ReverseUndoCompositeOperation.java)

The `AbstractCompositeOperation` is the base class for two concrete [org.eclipse.core.commands.operations.ICompositeOperation](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/ICompositeOperation.html) implementations:

* The `ForwardUndoCompositeOperation` is a specific [AbstractCompositeOperation](MVC#abstractcompositeoperation-forwardundocompositeoperation-reverseundocompositeoperation). It will `execute()`, `redo()`, and `undo()` its operations in the order they were added to the composite operation.

* The `ReverseUndoCompositeOperation` is a specific [AbstractCompositeOperation](MVC#abstractcompositeoperation-forwardundocompositeoperation-reverseundocompositeoperation). It will `execute()` and `redo()` its operations in the order they were added to the composite operation, however it will `undo()` its operations in reverse order.

#### [AddContentChildOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/AddContentChildOperation.java)

The `AddContentChildOperation` can be used to add a content child to an [IContentPart](MVC#icontentpart-abstractcontentpart). It relies on the [IContentPart](MVC#icontentpart-abstractcontentpart)'s `addContentChild()` method for doing this.

This operation is the counterpart of the [RemoveContentChildOperation](MVC#removecontentchildoperation).

#### [AttachToContentAnchorageOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/AttachToContentAnchorageOperation.java)

The `AttachToContentAnchorageOperation` can be used to attach an [IContentPart](MVC#icontentpart-abstractcontentpart) to a content anchorage. It relies on the [IContentPart](MVC#icontentpart-abstractcontentpart)'s `attachToContentAnchorage()` method for doing this.

This operation is the counterpart of the [DetachFromContentAnchorageOperation](MVC#detachfromcontentanchorageoperation).

#### [BendVisualOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/BendVisualOperation.java)

The `BendVisualOperation` can be used to manipulate the points constituting an [Connection](FX#connection), i.e. its start point, way points, and end point. When manipulating the start or end point, it does also connect it to the [IVisualPart](MVC#ivisualpart-abstractvisualpart) under mouse when applicable.

#### [BendContentOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/BendContentOperation.java)

The `BendContentOperation` allows to bend the content of an [BendableContentPart](MVC#ibendablecontentpart).

#### [ChangeContentsOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/ChangeContentsOperation.java)

The `ChangeContentsOperation` allows to exchange the contents hold by the [ContentModel](MVC#contentmodel).

#### [ChangeFocusOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/ChangeFocusOperation.java)

The `ChangeFocusOperation` can be used to set the currently focused part by manipulating the [FocusModel](MVC#focusmodel).

#### [ChangeSelectionOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/ChangeSelectionOperation.java)

The `ChangeSelectionOperation` can be used to set the currently selected part8s) by manipulating the [SelectionModel](MVC#selectionmodel).

#### [ChangeViewportOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/ChangeViewportOperation.java)

The `ChangeViewportOperation` can be used to manipulate the [InfiniteCanvas](FX#infinitecanvas) of the content [FXViewer](MVC#fxviewer), i.e. the scroll offset and content transformation.

#### [DeselectOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/DeselectOperation.java)

The ` DeselectOperation ` can be used to clear the currently selected parts by manipulating the [SelectionModel](MVC#selectionmodel).

#### [DetachFromContentAnchorageOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/DetachFromContentAnchorageOperation.java)

The `DetachFromContentAnchorageOperation` can be used to detach an [IContentPart](MVC#icontentpart-abstractcontentpart) from a content anchorage. It relies on the [IContentPart](MVC#icontentpart-abstractcontentpart)'s `detachFromContentAnchorage()` method for doing this.

This operation is the counterpart of the [AttachToContentAnchorageOperation](MVC#attachtocontentanchorageoperation).

#### [RemoveContentChildOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/RemoveContentChildOperation.java)

The `RemoveContentChildOperation` can be used to remove a content child from an [IContentPart](MVC#icontentpart-abstractcontentpart). It relies on the [IContentPart](MVC#icontentpart-abstractcontentpart)'s `removeContentChild()` method for doing this.

This operation is the counterpart of the [AddContentChildOperation](MVC#addcontentchildoperation).

#### [ResizeContentOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/ResizeContentOperation.java)

The `ResizeContentOperation` allows to resize the contents of an [ResizableContentPart](MVC#iresizablecontentpart).

#### [ResizeOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/ResizeOperation.java)

The `ResizeOperation` can be used to resize a [javafx.scene.Node](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/Node.html).

#### [RevealOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/RevealOperation.java)

The `RevealOperation` can be used to reveal an [IVisualPart](MVC#ivisualpart-abstractvisualpart) in its [IViewer](MVC#iviewer-abstractviewer).

#### [SelectOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/SelectOperation.java)

The `SelectOperation ` can be used to manipulate the currently selected parts by manipulating the [SelectionModel](MVC#selectionmodel).

#### [SetRefreshVisualOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/SetRefreshVisualOperation.java)

The `SetRefreshVisualOperation` can be used to enable/disable the `#refreshVisual()` method for a specific [IVisualPart](MVC#ivisualpart-abstractvisualpart).

#### [TransformContentOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/TransformContentOperation.java)

The `TransformContentOperation` can be used to transform the content of an [ITransformableContentPart](MVC#itransformablecontentpart).

#### [TransformVisualOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/operations/TransformVisualOperation.java)

The `TransformVisualOperation` can be used to manipulate the visual associated with an [ITransformableContentPart](MVC#itransformablecontentpart).

* * *

<div id="MVC.FX:Parts">
</div>

### Parts

-   **package: org.eclipse.gef.mvc.fx.parts**

The [Parts](MVC#MVC.FX:parts) package contains all abstractions related to controllers (aka *parts*) in a model-view-controller architecture. This includes [IContentPart](MVC#icontentpart-abstractcontentpart), [IVisualPart](MVC#ivisualpart-abstractvisualpart), IFeedbackPart, [IHandlePart](MVC#ihandlepart-abstracthandlepart), and [IRootPart](MVC#irootpart-abstracthandlepart)  abstractions and related implementations.

#### [IVisualPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/IVisualPart.java), [AbstractVisualPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/AbstractVisualPart.java)

The `IVisualPart` interface is the main [MVC](MVC#mvc) abstraction for controller objects, and therefore, controls a visual and handles user interaction. Visual parts are organized in a hierarchy, i.e. every part (except the root part) is associated with a parent part, and can control a number of children parts. Additional to the parent-child relations, visual parts can be part of anchored-anchorage relations, which are independent to the hierarchy, i.e. anchoreds and anchorages can be located at arbitrary places within the hierarchy.

Visual parts are adaptable, so that you can adapt policies and behaviors to them (as well as anything else if needed). This is an integral part of user interaction, because the tools will delegate input events to corresponding policies of the visual part which controls the event target (visual). Visual parts are also activatable. During activation/deactivation they will activate/deactivate their adapters.

Moreover, an `IVisualPart` exposes observable properties for:

-   `"active"`: This visual part was activated/deactivated.
-   `"adapters"`: The adapters (policies, behaviors, etc.) of this visual part changed.
-   `"parent"`: The parent of this visual part changed.
-   `"children"`: The children of this visual part changed.
-   `"anchorages"`: The anchorages of this visual part changed.
-   `"anchoreds"`: The anchoreds of this visual part changed.

#### [IRootPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/IRootPart.java), [LayeredRootPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/LayeredRootPart.java)

The `IRootPart` interface is a specialization of the [IVisualPart](MVC#ivisualpart-abstractvisualpart) interface. There is exactly one `IRootPart` per [IViewer](MVC#iviewer-abstractviewer). It contains all [IContentParts](MVC#icontentpart-abstractcontentpart), [IFeedbackParts](MVC#ifeedbackpart-abstractfeedbackpart), and [IHandleParts](MVC#ihandlepart-abstracthandlepart) as children and manages the root visuals.

The `LayeredRootPart` is the default implementation, which provides a content layer, a feedback layer, and a handle layer in which the visuals of the corresponding parts are displayed. The feedback layer is above the content layer, and the handle layer is above the feedback layer.

#### [IContentPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/IContentPart.java), [AbstractContentPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/AbstractContentPart.java)

The `IContentPart` interface is a specialization of the [IVisualPart](MVC#ivisualpart-abstractvisualpart) interface. Content parts are bound to content model elements, i.e. they provide a link to the model, and allow manipulations of the model via `addContentChild()`, `removeContentChild()`, `attachToContentAnchorage()`, and `detachFromContentAnchorage()`.

#### [ITransformableContentPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/ITransformableContentPart.java)

The `ITransformableContentPart` interface is to be implemented by [IContentParts](MVC#icontentpart-abstractcontentpart), which support transformations of their content. This is e.g. used to persist a translate operation.

#### [IResizableContentPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/IResizableContentPart.java)

The ` IResizableContentPart ` interface is to be implemented by [IContentParts](MVC#icontentpart-abstractcontentpart), which support resize of their content. This is e.g. used to persist a resize operation.

#### [IBendableContentPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/IBendableContentPart.java)

The ` IBendableContentPart ` interface is to be implemented by [IContentParts](MVC#icontentpart-abstractcontentpart), which support bending of their content (i.e. manipulation throw inserting or moving of bend points). This is e.g. used to persist a bend operation.

#### [IContentPartFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/IContentPartFactory.java)

The `IContentPartFactory` interface is part of a default mechanic in [MVC](MVC#mvc): It is used during the content synchronization within the [ContentBehavior](MVC#contentbehavior-contentpartpool) to create new content parts. Therefore, if you want to use this default mechanic, you have to supply an `IContentPartFactory` suitable to your content model.

#### [IFeedbackPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/IFeedbackPart.java), [AbstractFeedbackPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/AbstractFeedbackPart.java)

The `IFeedbackPart` interface is a specialization of the [IVisualPart](MVC#ivisualpart-abstractvisualpart) interface. Feedback parts are used to give visual feedback to the user during interactions. They are usually rendered on top of the content parts.

#### [FocusFeedbackPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/FocusFeedbackPart.java), [HoverFeedbackPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/HoverFeedbackPart.java), [SelectionFeedbackPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/SelectionFeedbackPart.java), [SelectionLinkFeedbackPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/SelectionLinkFeedbackPart.java), [SnappingFeedbackPart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/SnappingFeedbackPart.java)

`FocusFeedbackPart`, `HoverFeedbackPart`, `SelectionFeedbackPart`, `SelectionLinkFeedbackPart`, and `SnappingFeedbackPart` are concrete feedback part implementations that are used for default feedback.

#### [IFeedbackPartFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/IFeedbackPartFactory.java), [DefaultFocusFeedbackPartFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/DefaultFocusFeedbackPartFactory.java), [DefaultHoverFeedbackPartFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/DefaultHoverFeedbackPartFactory.java), [DefaultSelectionFeedbackPartFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/DefaultSelectionFeedbackPartFactory.java), [DefaultSnappingFeedbackPartFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/DefaultSnappingFeedbackPartFactory.java)

The `IFeedbackPartFactory` interface is part of a default mechanic in [MVC](MVC#mvc): It is used for creating feedback parts within the default behaviors, i.e. in response to mouse hover or selection changes.

The `DefaultFocusFeedbackPartFactory `, `DefaultHoverFeedbackPartFactory`, `DefaultSelectionFeedbackPartFactory`, and `DefaultSnappingFeedbackPartFactory` use `FocusFeedbackPart`, `HoverFeedbackPart`, `SelectionFeedbackPart`, `SelectionLinkFeedbackPart`, and `SnappingFeedbackPart` for generating feedback.

#### [IHandlePart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/IHandlePart.java), [AbstractHandlePart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/AbstractHandlePart.java)

The `IHandlePart` interface is a specialization of the [IVisualPart](MVC#ivisualpart-abstractvisualpart) interface. Handle parts are used for visual handles, which can be used for interaction, i.e. to manipulate elements. They are usually rendered on top of the feedback parts.

#### [AbstractSegmentHandlePart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/AbstractSegmentHandlePart.java), [CircleSegmentHandlePart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/CircleSegmentHandlePart.java), [RectangleSegmentHandlePart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/RectangleSegmentHandlePart.java), [SquareSegmentHandlePart](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/SquareSegmentHandlePart.java)

The `AbstractSegmentHandlePart` is a specialization of the `AbstractHandlePart` which is bound to a segment of a poly-bezier handle geometry, represented by an array of BezierCurves. A segment index identifies that segment (0, 1, 2, ...). A segment parameter specifies the position of this handle part on the segment (0 = start, 0.5 = mid, 1 = end).

The `CircleSegmentHandlePart` is a specialization of the `AbstractSegmentHandlePart` which uses a [javafx.scene.shape.Circle](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/shape/Circle.html) for the handle visualization.

The `RectangleSegmentHandlePart` is a specialization of the `AbstractSegmentHandlePart` which uses a [javafx.scene.shape.Rectangle](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/shape/Rectangle.html) for the handle visualization.

#### [IHandlePartFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/IHandlePartFactory.java), [DefaultHoverIntentHandlePartFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/DefaultHoverIntentHandlePartFactory.java), [DefaultSelectionHandlePartFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/DefaultSelectionHandlePartFactory.java)

The `IHandlePartFactory` interface is part of a default mechanic in [MVC](MVC#mvc): It is used for creating handle parts within the default behaviors, i.e. in response to mouse hover or selection changes.

The ` DefaultHoverIntentHandlePartFactory ` and ` DefaultSelectionHandlePartFactory ` use `CircleSegmentHandlePart`, `RectangleSegmentHandlePart`, and `SquareSegmentHandlePart` for generating handles if the associated geometry provider is bound as an adapter on the hovered/selected part.

#### [PartUtils](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/parts/PartUtils.java)

The `PartUtils` class is a collection of utility methods when working with visual parts.

* * *

<div id="MVC.FX:Policies">
</div>

### Policies

-   **package: org.eclipse.gef.mvc.fx.policies**

The [Policies](MVC#mvcfx:policies) package contains the [IPolicy](MVC#ipolicy-abstractpolicy) abstraction, a related abstract base implementation ([AbstractPolicy](MVC#ipolicy-abstractpolicy)), and concrete base implementations.

#### [IPolicy](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/policies/IPolicy.java), [AbstractPolicy](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/policies/AbstractPolicy.java)

An `IPolicy` is bound to an [IVisualPart](MVC#ivisualpart-abstractvisualpart), referred to as the *host* of the policy. There are basically two kinds of policies, interaction and transaction policies. An interaction policy is called by a [ITool](MVC#itool-abstracttool) to handle part of an interaction (e.g. click, drag). A transaction policy is one that may be used by other (interaction or transaction) policies to actually perform a visual or semantic operation (e.g. create model element). It has to encapsulate the to be performed operation as an [ITransactionalOperation](MVC#itransactionaloperation).

An `IPolicy` is similar to an [IBehavior](MVC#ibehavior-abstractbehavior) in that it is bound to an [IVisualPart](MVC#ivisualpart-abstractvisualpart). However, behaviors are active by themselves (they actively listen to changes), while policies are always called from the outside (they are passive). Further, the response of an `IPolicy` is meant to be undoable, whereas the response of an [IBehavior](MVC#ibehavior-abstractbehavior) is not.

The ` AbstractPolicy ` is the base class for all policies that perform undoable changes. The offer `init()`, `commit()`, and `rollback()`, which enclose an undoable transaction.

#### [BendConnectionPolicy](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/policies/BendConnectionPolicy.java)

The `BendConnectionPolicy` is an [AbstractPolicy](MVC#abstractpolicy) that can be used to manipulate the points constituting an [org.eclipse.gef.fx.nodes.Connection](FX#connection), i.e. its start point, way points, and end point. When moving a point the policy takes care of:

-   Removing overlaid neighbor points.
-   Re-adding temporarily removed neighbor points.
-   Reconnecting points to the [IVisualPart](MVC#ivisualpart-abstractvisualpart) under mouse when applicable.

Per default, the `BendConnectionPolicy` can only be applied to those [IVisualParts](MVC#ivisualpart-abstractvisualpart) which use [org.eclipse.gef.fx.nodes.Connection](FX#connection) as their visual. This can be adjusted by sub-classing and overriding the corresponding `#getConnection()` method.

#### [ContentPolicy](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/policies/ContentPolicy.java)

The `ContentPolicy` is an [AbstractPolicy](MVC#abstractpolicy) to handle content changes, i.e. adding/removing of content children, as well as attaching/detaching to/from content anchorages. Therefore, it can be used to retrieve an operation which performs the desired content changes.

#### [CreationPolicy](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/policies/CreationPolicy.java)

The `CreationPolicy` is an [AbstractPolicy](MVC#abstractpolicy) that handles the creation of new content objects using the [ContentPolicy](MVC#contentpolicy). Therefore, it can be used to retrieve an operation which performs the desired creations.

#### [DeletionPolicy](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/policies/DeletionPolicy.java)

The `DeletionPolicy` is an [AbstractPolicy](MVC#abstractpolicy) that handles the deletion of existing content objects using the [ContentPolicy](MVC#contentpolicy). Therefore, it can be used to retrieve an operation which performs the desired deletions.

#### [FocusTraversalPolicy](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/policies/FocusTraversalPolicy.java)

The `FocusTraversalPolicy` is an [AbstractPolicy](MVC#abstractpolicy) that supports changing the focus part according to a defined but exchangeable strategy.

#### [ResizePolicy](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/policies/ResizePolicy.java)

The `ResizePolicy` is an [AbstractPolicy](MVC#abstractpolicy) that supports content resizing of [IResizableContentParts](MVC#iresizablecontentpart).

#### [TransformPolicy](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/policies/TransformPolicy.java)

The `TransformPolicy` is an [AbstractPolicy](MVC#abstractpolicy) that supports content transformation of [ITransformableContentParts](MVC#itransformablecontentpart).

#### [ViewportPolicy](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/policies/ViewportPolicy.java)

The `ViewportPolicy` is a transaction policy that can be used to manipulate [org.eclipse.gef.fx.nodes.InfiniteCanvas](FX#infinitecanvas) of the content [InfiniteCanvasViewer](MVC#infinitecanvasviewer).

***

<div id="MVC.FX:Providers">
</div>

### [Providers](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers)

-   **package: org.eclipse.gef.mvc.fx.providers**

The [Providers](MVC#mvcfx:providers) package provides a number of [com.google.inject.Provider](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Provider.html) or similar interfaces, which are used by several mechanisms:

-   [IBendableContentPart](MVC#ibendablecontentpart) uses an `IAnchorProvider` to find an [org.eclipse.gef.fx.anchors.IAnchor](FX#ianchor-abstractanchor-anchorkey) for an [IVisualPart](MVC#ivisualpart-abstractvisualpart) at which a point of an [org.eclipse.gef.fx.nodes.Connection](FX#connection) can be attached.
-   [ITransformableContentPart](MVC#itransformablecontentpart) uses a `Provider<Affine>` to transform the visual of an [IVisualPart](MVC#ivisualpart-abstractvisualpart).
-   [DefaultFocusFeedbackPartFactory, DefaultHoverFeebackPartFactory, DefaultSelectionFeedbackPartFactory](MVC#defaultfocusfeedbackpartfactory-defaulthoverfeebackpartfactory-defaultselectionfeedbackpartfactory) and [DefaultHoverIntentHandlePartFactory, DefaultSelectionHandlePartFactory](MVC#defaulthoverintenthandlepartfactory-defaultselectionhandlepartfactory) use a `Provider<IGeometry>` to determine the position and shape of feedback and handle visuals.

#### [IAnchorProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/IAnchorProvider.java), [DefaultAnchorProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/DefaultAnchorProvider.java)

The ` DefaultAnchorProvider ` provides an anchor for a given (anchorage) [IVisualPart](MVC#ivisualpart-abstractvisualpart).

#### [TransformProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/TransformProvider.java)

The `TransformProvider` adds an [javafx.scene.transform.Affine](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/transform/Affine.html) to the transforms list of the visual of the part at which it is bound as an adapter. It does also allow access to that [javafx.scene.transform.Affine](http://docs.oracle.com/javafx/2/api/index.html?javafx/scene/transform/Affine.html), which is used by several (transaction) policies to perform transformations.

#### [GeometricOutlineProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/GeometricOutlineProvider.java), [GeometricBoundsProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/GeometricBoundsProvider.java), [ShapeOutlineProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/ShapeOutlineProvider.java), [ShapeBoundsProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/ShapeBoundsProvider.java)

The `GeometricOutlineProvider` and `GeometricBoundsProvider` return the core geometry and related bounds of the visual of the part to which they are bound as an adapter.

The `ShapeOutlineProvider` and `ShapeBoundsProvider` do likewise for the visual (shape) outline and bounds.

#### [ISnappingLocationProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/ISnappingLocationProvider.java), [BoundsSnappingLocationProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/BoundsSnappingLocationProvider.java), [CenterSnappingLocationProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/CenterSnappingLocationProvider.java), [TopLeftSnappingLocationProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/providers/TopLeftSnappingLocationProvider.java)

The `ISnappingLocationProvider` provides snapping locations for alignment feedback. The `BoundsSnappingLocationProvider`, `CenterSnappingLocationProvider`, and `TopLeftSnappingLocationProvider` provide different default behaviors.

* * *

<div id="MVC.FX:Viewer">
</div>

### [Viewer](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/viewer)

-   **package: org.eclipse.gef.mvc.fx.viewer**

The [Viewer](MVC#MVC.FX:viewer) package contains the [IViewer](MVC#iviewer-abstractviewer) abstraction and a related default implementation.

#### [IViewer](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/viewer/IViewer.java)

An `IViewer` is the container for an [IVisualPart](MVC#ivisualpart-abstractvisualpart) hierarchy and provides a link to the [IDomain](MVC#idomain-historicizingdomain).

#### [InfiniteCanvasViewer](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx/src/org/eclipse/gef/mvc/fx/viewer/InfiniteCanvasViewer.java)

The `InfiniteCanvasViewer` is a [IViewer](MVC#iviewer-abstractviewer) implementation that provides an [org.eclipse.gef.fx.nodes.InfiniteCanvas](FX#infinitecanvas) as its visual control, to which the [IRootPart](MVC#fxirootpart) adds respective top-level children.

* * *

MVC.FX.UI
------

-   **feature: org.eclipse.gef.mvc.fx.ui**
-   **bundle: org.eclipse.gef.mvc.fx.ui**

The [MVC.FX.UI](MVC#mvcfxui) module of [MVC](MVC) provides aspects for an integration into the Eclipse UI:
-   Binding the operation history from the Eclipse Workbench.
-   An [UndoablePropertySheetPage](MVC#undoablepropertysheetpage-undoablepropertysheetentry) for contribution to the Eclipse 'Properties' view.

* * *

<div id="MVC.FX.UI:Root">
</div>

### [{Root}](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui)

-   **package: org.eclipse.gef.mvc.fx.ui**

The [{Root}](MVC#mvcfxui:root) package contains a Guice Module which binds an [org.eclipse.jface.viewers.ISelectionProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.jface.viewers.ISelectionProvider.html) and handles the construction of an FXCanvas to render the JavaFX scene graph.

#### [MvcFxUiModule](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/MvcFxUiModule.java)

The `MvcFxUiModule` contains bindings for the Eclipse integration. Currently, only a binding for the [org.eclipse.core.commands.operations.IOperationHistory](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IOperationHistory.html) of the Eclipse workbench is provided, so that operations executed in the context of an [IDomain](MVC#idomain-abstractdomain) are undoable/redoable from the Eclipse UI.

* * * 

<div id="MVC.FX.UI:Actions">
</div>

### [Actions](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions)

-   **package: org.eclipse.gef.mvc.fx.ui.actions**

The [Actions](MVC#mvcfxui:actions) package contains specific [org.eclipse.jface.action.IAction](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/action/IAction.html) and [org.eclipse.jface.action.ContributionItem](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/action/ContributionItem.html) implementations for deleting, scrolling, and zooming, as well as specific related [org.eclipse.ui.actions.ActionGroups](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/actions/ActionGroup.html).

#### [AbstractViewerAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/AbstractViewerAction.java), [AbstractViewerContributionItem](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/AbstractViewerContributionItem.java)

The `AbstractViewerAction` and `AbstractViewerContributionItem`are extensions of JFace [org.eclipse.jface.action.Action](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/action/Action.html) and [org.eclipse.jface.action.ContributionItem](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/jface/action/ContributionItem.html), which make them IAdaptable.Bound to an IViewer.

#### [AbstractViewerActionGroup](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/AbstractViewerActionGroup.java)

The `AbstractViewerActionGroup` is an extension of [org.eclipse.ui.actions.ActionGroup](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/actions/ActionGroup.html), which can group AbstractViewerActions and AbstractViewerContributionsItems.

#### [DeleteAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/DeleteAction.java)

The `DeleteAction` handles deletion based on the selected [IContentParts](MVC#icontentpart-abstractcontentpart) in the content viewer.

#### [SelectAllAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/SelectAllAction.java)

The `SelectAllAction` handles selection of all [IContentParts](MVC#icontentpart-abstractcontentpart) in the content viewer.

#### [AbstractZoomAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/AbstractZoomAction.java), [ZoomInAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ZoomInAction.java), [ZoomOutAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ZoomOutAction.java), [ZoomResetAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ZoomResetAction.java), [ZoomComboContributionItem](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ZoomComboContributionItem.java), [ZoomScaleContributionItem](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ZoomScaleContributionItem.java), [ZoomActionGroup](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ZoomActionGroup.java)

The `AbstractZoomAction` is an abstract base implementation for all actions that are related to zooming of the content viewer. `ZoomInAction`, `ZoomOutAction`, and `ZoomResetAction` provide concrete implementations based on it. The `ZoomComboContributionItem` and `ZoomScaleContributionItem` provide SWT combo and scales for adjusting the zoom level. The `ZoomActionGroup` combines the different zoom-related actions and contribution items into a single action group.

#### [AbstractScrollAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/AbstractScrollAction.java), [ScrollBottomLeftAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ScrollBottomLeftAction.java), [ScrollBottomRightAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ScrollBottomRightAction.java), [ScrollCenterAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ScrollCenterAction.java), [ScrollTopLeftAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ScrollTopLeftAction.java), [ScrollTopRightAction](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ScrollTopRightAction.java), [ScrollActionGroup](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/actions/ScrollActionGroup.java).

The `AbstractScrollAction` is an abstract base implementation for all actions that are related to scrolling of the content viewer's viewport. `ScrollBottomLeftAction`, `ScrollBottomRightAction`, `ScrollCenterAction`, `ScrollTopLeftAction`, and `ScrollTopRightAction` provide concrete implementations based on it. The `ScrollActionGroup` combines the different scroll-related actions into a single action group.

* * * 

<div id="MVC.FX.UI:Parts">
</div>

### [Parts](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/parts)

-   **package: org.eclipse.gef.mvc.fx.ui.parts**

The [Parts](MVC#mvcfxui:parts) package contains specific [org.eclipse.ui.part.ViewPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/part/ViewPart.html) and [org.eclipse.ui.part.EditorPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/part/EditorPart.html) implementations which wrap an FXCanvas.

<small>The JavaFX-unrelated classes in this package will be moved to the [MVC.UI](MVC#mvcfxui) module as outlined in Bugzilla [\#469478](https://bugs.eclipse.org/bugs/show_bug.cgi?id=469478).</small>

#### [ISelectionProviderFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/parts/ISelectionProviderFactory.java)

The `ISelectionProviderFactory` interface can be used to implement a factory that creates an [org.eclipse.jface.viewers.ISelectionProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.jface.viewers.ISelectionProvider.html) for a given [org.eclipse.ui.IWorkbenchPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.IWorkbenchPart.html). It is used in assisted injection.

#### [ContentSelectionProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/parts/ContentSelectionProvider.java)

The `ContentSelectionProvider` is an implementation of the [org.eclipse.jface.viewers.ISelectionProvider](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.jface.viewers.ISelectionProvider.html) interface that provides the content elements of the currently selected [IContentParts](MVC#icontentpart-abstractcontentpart), and can select [IContentParts](MVC#icontentpart-abstractcontentpart) based on their content elements.

#### [IDirtyStateProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/parts/IDirtyStateProvider.java), [IDirtyStateProviderFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/parts/IDirtyStateProviderFactory.java)

The `IDirtyStateProvider` defines an interface that can be used by an AbstractFXEditor to determine and mark the editor state. The `IDirtyStateProviderFactory` can be used to create an `IDirtyStateProvider` for a given [org.eclipse.ui.IWorkbenchPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.IWorkbenchPart.html). It is used for assisted injection.

#### [HistoryBasedDirtyStateProvider](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/parts/HistoryBasedDirtyStateProvider.java)

A specific IDirtyStateProvider that depends on an IOperationHistory.

#### [AbstractFXEditor](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/parts/AbstractFXEditor.java)

The `AbstractFXEditor` is a [org.eclipse.ui.part.EditorPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.part.EditorPart.html) extension, which can be used to embed an editor, based on [MVC.FX](MVC#mvcfx), into the Eclipse UI.

#### [FXEditorActionBarContributor](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/parts/FXEditorActionBarContributor.java)

The `FXEditorActionBarContributor` is an [org.eclipse.ui.part.EditorActionBarContributor](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.part.EditorActionBarContributor.html) extension, which lets the undo/redo action group of the corresponding [org.eclipse.ui.part.IEditorPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.part.IEditorPart.html) contribute to the action bars.

#### [AbstractFXView](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/parts/AbstractFXView.java)

The `AbstractFXView` is a [org.eclipse.ui.part.ViewPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/part/ViewPart.html) extension, which can be used to embed a viewer, based on [MVC.FX](MVC#mvcfx), into the Eclipse UI.

* * *

<div id="MVC.FX.UI:Properties">
</div>

### [Properties](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/properties)

-   **package: org.eclipse.gef.mvc.fx.ui.properties**

The [Properties](MVC#properties) package provides support for integrating JavaFX-related cell editors into the Eclipse 'Properties' view.

#### [IPropertySheetPageFactory](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/properties/IPropertySheetPageFactory.java)

The `IPropertySheetPageFactory` interface allows to implement a factory to create an [org.eclipse.ui.views.properties.IPropertySheetPage](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/views/properties/IPropertySheetPage.html) for an [org.eclipse.ui.IWorkbenchPart](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/IWorkbenchPart.html).

#### [UndoablePropertySheetPage](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/properties/UndoablePropertySheetPage.java), [UndoablePropertySheetEntry](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/properties/UndoablePropertySheetEntry.java)

The `UndoablePropertySheetPage` is a [org.eclipse.ui.views.properties.PropertySheetPage](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org.eclipse.ui.views.properties.PropertySheetPage.html) extension that allows to perform undo/redo of property value changes also in case the viewer/editor is not active.

The `UndoablePropertySheetEntry` provides undo support for changes made to [org.eclipse.ui.views.properties.IPropertySource](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/views/properties/IPropertySource.html) by the Eclipse 'Properties' view. Clients can construct a [org.eclipse.ui.views.properties.PropertySheetPage](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/ui/views/properties/PropertySheetPage.html) and use this class as the root entry. All changes made to property sources displayed on that page will be done using the provided [org.eclipse.core.commands.operations.IOperationHistory](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/commands/operations/IOperationHistory.html).

#### [SetPropertyValueOperation](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/properties/SetPropertyValueOperation.java)

The `SetPropertyValueOperation` can be used to set or reset the value of a property. It is used by the [UndoablePropertySheetEntry](MVC#undoablepropertysheetpage-undoablepropertysheetentry).

#### [FXPaintPropertyDescriptor](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.mvc.fx.ui/src/org/eclipse/gef/mvc/fx/ui/properties/FXPaintPropertyDescriptor.java)

An `FXPaintPropertyDescriptor` is a property descriptor that integrates an [org.eclipse.gef.fx.jface.FXPaintLabelProvider](FX#fxpaintlabelprovider) and [org.eclipse.gef.fx.jface.FXPaintCellEditor](FX#fxpaintcelleditor).

* * *

Migration from GEF4 MVC 1.x to GEF MVC 5.x
------------------------------------------

When rewriting GEF 3.x MVC we initially took much care of separating generic, rendering-toolkit-independent concepts (MVC) from JavaFX-specific aspects (MVC.FX). The motivation behind was to enable a potential reuse of generic concepts also for other rendering toolkits than JavaFX. As it turned out, this was not a wise decision, which is why we merged MVC with MVC.FX (and MVC.UI with MVC.FX.UI) when developing GEF MVC 5.x. As a consequence, several indirections have been removed and several implementation classes were merged. The 'FX'-prefix, which was used to differentiate JavaFX-specific implementations from core abstractions, was removed as well. Therefore, most of the migration consists of dropping type parameters and adapting names.

* * *

Migration from GEF (MVC) 3.x to GEF4 MVC 1.x
--------------------------------------------

[MVC](MVC) was written completely from scratch. While some proven concepts have been transferred from GEF (MVC) 3.x, central concepts and mechanisms have been reworked. The most notable differences are:

-   More modularity, separating out Eclipse Workbench UI dependencies: While GEF (MVC) 3.x provided a single bundle (with Eclipse UI dependencies), [MVC](MVC) clearly separates out those dependencies into the [MVC.UI](MVC#mvcui) and [MVC.FX.UI](MVC#mvcfxui) bundles, so that standalone graphical applications can be realized based on [MVC](MVC#mvc) and [MVC.FX](MVC#mvcfx) alone. Furthermore, rendering toolkit independent abstractions (provided by [MVC](MVC#mvc)) are now clearly separated from rendering toolkit (i.e. JavaFX) specific concretizations (provided by [MVC.FX](MVC#mvcfx).
-   Usage of JavaFX instead of SWT/Draw2d.
-   Usage of adapter pattern throughout: While GEF (MVC) 3.x only used the Eclipse Platform provided adaptable pattern for Eclipse Workbench UI integration tasks (e.g. integration with properties view), this mechanism is used intensively within [MVC](MVC) to configure the complete graphical application. That is, tools and viewers are adapted to the domain, viewer models and the root part are adapted to the viewer, policies and behaviors are adapted to visual parts.
-   Usage of dependency injection
-   Own visual parts for feedback and handles (compared to 'lightweight' feedback)
-   Separation of policies (passive, invoked by tools) and behaviors (active, listening for changes)
-   Separation of interaction policies (directly invoked by tools, related to interaction) and transaction policies (called by interaction policies, realize the content manipulation)
-   Pure interaction-gesture-based tools without own transactional logic (compared to monolithic 'selection tool'): In contrast to GEF (MVC) 3.x, where tools were dedicated to certain semantic operations (creation, selection, etc.), tools are now pretty dumb and dedicated to interaction gestures (click/drag, scroll, etc.), and forward all interactions to respective interaction policies. While the tools provides the transactional context (i.e. it opens and closes a respective operation via the domain, so that all operations that are executed as a result of the interaction can be undone together) they do not translate the gesture-based interaction into semantical operations themselves. This responsibility lies with the interaction policies alone. Where a GEF (MVC) 3.x application had thus to specialize one of the default tools to add different semantic behavior, this can now be achieved by registering different interaction policies, which is much more lightweight.