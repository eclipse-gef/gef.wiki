This wiki provides the [user documentation](#user-documentation) for the end-user tools, as well as the [developer documentation](#developer-documentation) for the different framework components offered by the [Eclipse Graphical Editing Framework (GEF)](https://www.eclipse.org/gef/). You may also consult the [Further Reading](#further-reading) section if you are interested in the evolution and future plans of this project.

For a general introduction and guidelines about how to install the end-user tools or how to get started with the framework components, please refer to the [README](https://github.com/eclipse/gef#eclipse-graphical-editing-framework-gef) first.

<sub>The documentation for the legacy components [Draw2d 3.x](https://www.eclipse.org/gef/draw2d/index.php), [GEF (MVC) 3.x](https://www.eclipse.org/gef/gef_mvc/index.php), and [Zest 1.x](https://www.eclipse.org/gef/zest/index.php) are located in the [eclipse/gef-legacy wiki](https://github.com/eclipse/gef-legacy/wiki).</sub>

User Documentation
------------------
GEF provides a Graphviz DOT authoring component and a Tag Cloud renderer component, which may be used as end-user tools in an Eclipse environment. The user documentation for both end-user tools is provided in terms of a [[DOT User Guide|DOT User Guide]] and a [[Cloudio User Guide|Cloudio User Guide]].

[[images/dot-ui-sample.png]][[images/cloudio-ui-sample.png]]

Developer Documentation
------------------
GEF is constituted of nine loosely coupled framework components, each broken down into one or more modules. Each module is technically realized through a pair of Eclipse bundle and related feature, each component accordingly through an SDK feature that bundles all module features with their respective sources, as well as a shared documentation feature.

[[images/components.all.jpeg]]

*The naming of the components' modules indicate their UI-toolkit and Eclipse UI dependencies. That is, module names containing '.SWT', '.JFace', or '.FX' indicate a respective dependency to SWT, JFace, or JavaFX. Module names containing '.UI' indicate a dependency to the Eclipse UI. Please note that '.FX' is only used to indicate dependencies on the JavaFX UI toolkit and that JavaFX [collections](http://docs.oracle.com/javase/8/javafx/collections-tutorial/collections.htm#JFXCL107) and [properties](http://www.oracle.com/pls/topic/lookup?ctx=javase80&id=JFXBD107) are used throughout (except by [[Geometry|Geometry]] and [[Cloudio|Cloudio]]).*

-   [[Common|Common]] - Provides basic abstractions and infrastructure used by (potentially) all other components, including an enhanced [adaptable pattern](http://nyssen.blogspot.de/2014/11/iadaptable-gef4s-interpretation-of.html) and notification support.

-   [[Geometry (Geometry / Geometry.Convert.SWT / Geometry.Convert.FX)|Geometry]] - Provides different abstractions (Euclidean, Projective, Planar) for 2D geometric calculations, and conversions of planar geometries (curves, shapes, poly shapes) to/from respective SWT, AWT, and JavaFX equivalents (as well as conversions between SWT and AWT geometries).
<sub><br>[[images/idea.png]] Usage of API is demonstrated by undeployed [[Geometry Examples|Geometry Examples]].</sub>

-   [[FX (FX / FX.SWT / FX.JFace)|FX]] - Provides support for rendering [[Geometry|Geometry]]-based shapes, as well as abstractions that are needed in the context of graphical editors and views, i.e. visual anchor implementations and a connection abstraction. Also enhances the JavaFX-SWT-Integration with forwarding of touch gestures and provides proper support for embedding SWT Controls via a generic adapter into a JavaFX scene graph (within the context of the JavaFX SWT integration).
<sub><br>[[images/idea.png]] Usage of API is demonstrated by undeployed [[FX Examples|FX Examples]] and [[FX SWT Examples|FX-Examples#examplesswt-undeployed]].</sub>

-   [[Graph|Graph]] - Provides a simple, UI-independent data-model (Graph, Node, Edge) for representing directed graphs. It is used as the data model for [[DOT|DOT]] and the underlying visualization-model for [[Zest|Zest]].
<sub><br>[[images/idea.png]] Usage of API is demonstrated by undeployed [[Graph Examples|Graph Examples]].</sub>

-   [[Layout|Layout]] - Provides layout algorithm implementations as well as a model facade to adapt layout model data for these algorithms.
<sub><br>[[images/idea.png]] Usage of API is demonstrated by undeployed [[Layout Examples|Layout Examples]].</sub>

-   [[MVC (MVC.FX / MVC.FX.UI)|MVC]] - Provides the core model-view-controller framework to build up graphical editors and views. It provides an Eclipse UI independent (JavaFX specific) and an Eclipse UI integration layer (based on the Eclipse 3.x compatibility layer) and can be used to build standalone and Eclipse-integrated editors and views.
<sub><br>[[images/idea.png]] Usage of API is demonstrated by a bundled [[MVC Logo Example|MVC Logo Example]], which is available as a standalone application, an Eclipse Workbench UI integrated view, as well as a JNLP-based web application.</sub>

-   [[Zest (Zest.FX / Zest.FX.JFace / Zest.FX.UI)|Zest]] - Provides support for visualization of [[Graph|Graph]]-based models, integrating automated layout based on [[Layout|Layout]]. Internally built on [[FX|FX]] and [[MVC|MVC]].
<sub><br>[[images/idea.png]] Usage of API is demonstrated by a bundled [[Zest Graph Example|Zest-Examples#graph-example-standalone-eclipse-ui]], which is available as a standalone application and an Eclipse Workbench UI integrated view, as well as undeployed [[Zest Examples|Zest-Examples#examples-undeployed]] and [[Zest JFace Examples|Zest-Examples#examplesjface-undeployed]].</sub>

-   [[DOT (DOT / DOT.UI)|DOT]] - Provides a basic [Graphviz](http://www.graphviz.org) [DOT](http://www.graphviz.org/content/dot-language)-Editor (Xtext) as well as a [[Zest|Zest]]-based [DOT](http://www.graphviz.org/content/dot-language)-visualization.
<sub><br>[[images/idea.png]] Usage of (still internal) API is demonstrated by undeployed [[DOT Examples|DOT Examples]].</sub>

-   [[Cloudio (Coudio.UI)|Cloudio]] - Provides support for visualizing tag clouds. It is based on SWT/JFace, integrated in the Eclipse UI, and will (at least for now) not be ported to JavaFX.
<sub><br>[[images/idea.png]] Usage of (still internal) API is demonstrated by undeployed [[Cloudio UI Examples|Cloudio-Examples#examplesui-undeployed]].</sub>

Further Reading
---------------

Further information about the history and current plans, as well as on technical details can be inferred from the following presentations/articles/posts:
-   [itemis AG: Blog Articles about Eclipse GEF](https://blogs.itemis.com/topic/gef)
-   [itemis AG: Getting started with GEF 5.0 - GEF Mindmap Tutorial](https://info.itemis.com/en/gef/tutorials/)
-   [Camille Letavernier, Philip Langer (2019): Papyrus with GEF5.x, EclipseCon Europe, Ludwigsburg, 2019](https://www.eclipsecon.org/europe2019/sessions/evolution-papyrus-open-sysml-and-uml-tool), [Video at 27:46](https://youtu.be/TmjahlJo76c?t=1666)
-   [Matthias Wienand, Tamas Miklossy (2018): Eclipse GEF DOT - Graphviz authoring environment in Eclipse, EclipseCon Europe, Ludwigsburg, 2018](https://www.eclipsecon.org/europe2018/sessions/eclipse-gef-dot-graphviz-authoring-environment-eclipse), [Video](https://www.youtube.com/watch?v=GnSVLNYfGlk)
-   [Alexander Nyßen (2017): GEF 5.0.0 - From a User's Perspective, EclipseCon Europe, Ludwigsburg, 2017](https://de.slideshare.net/AlexanderNyssen/gef-500-from-a-users-perspective), [Video](https://www.youtube.com/watch?v=2enAXmY3FpM&list=PLy7t4z5SYNaSGuPFhGykvEalf5xyb9y5m&index=35)
-   [Xavier Jacques (2017): A new aircraft fuselage configuration? Easy with GEF4!, EclipseCon France, Toulouse, 2017](https://www.youtube.com/watch?v=G3--A-CTP5c)
-   [Alexander Nyßen (2017): The Next Generation Eclipse Graphical Editing Framework, EclipseConverge, San Jose (CA), 2017](https://de.slideshare.net/AlexanderNyssen/the-next-generation-eclipse-graphical-editing-framework-73423135)
-   [Alexander Nyßen (2016): GEF(4) Dot Oh Dot Oh, EclipseCon Europe, Ludwigsburg, 2016, ](http://www.slideshare.net/AlexanderNyssen/gef4-dot-oh-dot-oh) [Video](https://www.youtube.com/watch?v=fU0hAqY4AtE&list=PLy7t4z5SYNaTweHMSmT4L4hHeV2RpJcLR&index=46)
-   [Alexander Nyßen (2016): GEF4 Common Collections and Properties - Guava goes FX, ANy's Argument (Blog)](http://nyssen.blogspot.de/2016/04/gef4-common-collections-and-properties.html)
-   [Alexander Nyßen (2015): GEF4 - Sightseeing Mars, EclipseCon Europe, Ludwigsburg, 2015](http://de.slideshare.net/AlexanderNyssen/gef4-sightseeing-mars)
-   [Alexander Nyßen (2015): GEF4 - Mission to Mars Accomplished!, ANy's Argument (Blog)](http://nyssen.blogspot.de/2015/06/gef4-mission-to-mars-accomplished.html)
-   [Alexander Nyßen (2014): IAdaptable - GEF4's Interpretation of a Classic, ANy's Argument (Blog)](http://nyssen.blogspot.de/2014/11/iadaptable-gef4s-interpretation-of.html)
-   [Alexander Nyßen (2014): GEF4 - Our mission to Mars, EclipseCon Europe, Ludwigsburg, 2014](http://de.slideshare.net/AlexanderNyssen/gef4-our-mission-to-mars)
-   [Alexander Nyßen (2014): GEF4 - There's really something going on!, EclipseCon NA, San Francisco (CA), 2014](http://www.slideshare.net/AlexanderNyssen/gef4-there-there-sreallysomethinggoingon)
-   [ Alexander Nyßen (2013): GEF4, RheinJug, Düsseldorf, 2013 ](media:GEF4.pdf "wikilink"), [Video (German)](https://lecture2go.uni-hamburg.de/veranstaltungen/-/v/15671)
-   [ Alexander Nyßen (2013): GEF4 SwtFX (Lightning Talk), EclipseCon Europe, Ludwigsburg, 2013 ](media:GEF4_SwtFX.pdf "wikilink")
-   [Alexander Nyßen (2013): GEF4 - (Continue to) Share and Enjoy..., EclipseCon NA, Boston (MA), 2013](http://www.slideshare.net/AlexanderNyssen/gef4-continue-to-share-and-enjoy)
-   [Alexander Nyßen (2012): GEF4 - Share And Enjoy..., EclipseCon Europe, Ludwigsburg, 2012](http://www.slideshare.net/AlexanderNyssen/gef4-share-enjoy)
-   [Alexander Nyßen (2012): GEF - Past, Present, and Future, EclipseCon NA, Reston (VA), 2012](http://www.slideshare.net/AlexanderNyssen/gef-past-present-and-future)
