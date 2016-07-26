*Note to non-wiki readers: This documentation is generated from the Eclipse wiki - if you have corrections or additions it would be awesome if you added them in [the original wiki page](https://github.com/eclipse/gef/wiki/DOT/User_Guide)*.

Introduction
------------

The <span style="color:#561D8E">[[DOT|DOT]]</span> component provides support for [Graphviz](http://www.graphviz.org/) [DOT](http://www.graphviz.org/doc/info/lang.html), in terms of

-   an Xtext-based .dot file editor
-   support for Graphviz-based generation of PDF-output for .dot files
-   a [[Zest|Zest]]-based DOT Graph Viewer

It is internally decomposed into two modules, namely [[DOT|DOT#dot]] and [[DOT.UI|DOT#dotui]]. There are also a couple of undeployed [DOT Examples](GEF/GEF/DOT/Examples#Examples_(undeployed) "wikilink") that demonstrate usage of the (still internal) API. The user documentation is provided in terms of the [[DOT User Guide|DOT-User-Guide]].

[[images/dot/components.dot.jpeg]]

* * * * *

DOT
---

-   **feature: org.eclipse.gef.dot**
-   **bundle: org.eclipse.gef.dot**

The [[DOT|DOT#dot]] module of [[DOT|DOT]] realizes the serializer and parser for the 'DOT Editor' as well as import/export functionality used by the 'DOT Graph View' and the 'Sync Graphviz Export' end-user features, as outlined in the [[DOT User Guide|DOT-User-Guide]]. It does not provide any public API (yet), but exposes its internal API (guarded by an x-friends directive).

<div id="DOT:Root">
</div>
### {Root}

-   **package: org.eclipse.gef.dot.internal**

The [[{Root}|DOT#dot:root]] package provides an importer ([[DotImport|DOT#dotimport]]) and exporter ([[DotExport|DOT#dotexport]]) between a Graphviz DOT and a related [[Graph|Graph]] representation. The imported or to be exported graph has to make use of the attributes defined in [[DotAttributes|DOT#dotattributes]].

#### DotImport

`DotImport` provides support for importing a Graphviz DOT into a [[Graph|Graph]] data model, using the attributes defined in [[DotAttributes|DOT#dotattributes]].

~~~~ {.java}
/* We can create Graphs based on Graphviz Dot files and strings */
DotImport dotImport = new DotImport();
Graph graph = dotImport.importDot("graph { 1--2 ; 1--3 }");
Graph digraph = dotImport.importDot("digraph { 1->2 ; 1->3 }");
~~~~

Internally, `DotImport` is based on an [Xtext](http://wiki.eclipse.org/Xtext)-based parser. It uses the generated Xtext switch API to dynamically create [[Graph|Graph]] graphs from the DOT abstract syntax tree (represented as an EMF model).

#### DotExport

`DotExport` can be used to serialize a [[Graph|Graph]]-model, which uses the attributes defined in [[DotAttributes|DOT#dotattributes]] to a Graphviz DOT as follows:

~~~~ {.java}
/* Set up a directed graph with a single connection: */
Graph graph = new Graph.Builder()
.attr(DotAttributes._TYPE__G, DotAttributes._TYPE__G__GRAPH)
.node("n1")
.attr(DotAttributes._NAME__GNE, "1")
.attr(DotAttributes.LABEL__GNE, "Node 1")
.node("n2")
.attr(DotAttributes._NAME__GNE, "2")
.attr(DotAttributes.LABEL__GNE, "Node 2")
.edge("n1", "n2")
.attr(DotAttributes.LABEL__GNE, "A dotted edge")
.attr(DotAttributes.STYLE__GNE, EdgeStyle.DOTTED.toString())
.build();

/* Export the graph to a DOT string or a DOT file: */
System.out.println(new DotExport().exportDot(graph));
~~~~

Internally, `DotExport` is based on [Xtend](https://www.eclipse.org/xtend/) to keep its runtime dependencies minimal.

#### DotAttributes

`DotAttributes` defines the (currently) supported [Graphviz attributes](http://www.graphviz.org/doc/info/attrs.html). It supports validation and parsing of all attribute values, using a dedicated attribute parser and validator where the attributes follow a specific grammar.

#### DotExecutableUtils

`DotExecutableUtils` is a utility class that can be used to execute the native Graphviz DOT executable, which is internally used by the 'DOT Graph View'.

In combination with [[DotAttributes|DOT#dotattributes]], `DotExecutableUtils` can e.g. be used to use the native Graphviz DOT executable for layout, as depicted in the [[DotLayoutExample|DOT-Examples#dotlayoutexample]]:

~~~~ {.java}
@Override
public void applyLayout(boolean clean) {
  // convert a Graph with LayoutAttributes (input model to ILayoutAlgorithm) into one with DotAttributes, which can be
  // exported to a DOT string; keep track of converted nodes (as a side-effect)
  final Map<Node, String> nodesToNameMap = new HashMap<>();
  IAttributeCopier layout2DotAttributesConverter = new IAttributeCopier() {
    int nodeIndex = 0;

    @Override
    public void copy(IAttributeStore source, IAttributeStore target) {
      if (source instanceof Node && target instanceof Node) {
        // convert LayoutProperties#location to DotAttributes#pos (both refer to center locations)
        Point location = LayoutProperties.getLocation((Node) source);
        org.eclipse.gef.dot.internal.parser.point.Point posParsed = PointFactory.eINSTANCE.createPoint();
        posParsed.setX(location.x);
        posParsed.setY(location.y);
        DotAttributes.setPosParsed((Node) target, posParsed);
        // provide unique names and keep track of the mapped nodes
        DotAttributes._setName((Node) target, Integer.toString(++nodeIndex));
        nodesToNameMap.put((Node) source, DotAttributes._getName((Node) target));
      }
    }                   
  };                     
  Graph dotGraph = new GraphCopier(layout2DotAttributesConverter).copy(context.getGraph());

  // set graph type
  DotAttributes._setType(dotGraph, DotAttributes._TYPE__G__DIGRAPH);

  // specify layout algorithm
  DotAttributes.setLayout(dotGraph, Layout.CIRCO.toString());

  // export the dot string and call the dot executable to add layout info to it.
  DotExport dotExport = new DotExport();
  String dot = dotExport.exportDot(dotGraph);
  File tmpFile = DotFileUtils.write(dot);
  String[] dotResult = DotExecutableUtils.executeDot(new File(dotExecutablePath), true, tmpFile, null, null);
  if (!dotResult[1].isEmpty()) {
    System.err.println(dotResult[1]);
  }
  tmpFile.delete();
  Graph layoutedDotGraph = new DotImport().importDot(dotResult[0]);

  // transfer the DOT provided position information back to the input Graph
  for (Node target : context.getGraph().getNodes()) {
    String nodeName = nodesToNameMap.get(target);
    for (Node source : layoutedDotGraph.getNodes()) {
      if (nodeName.equals(DotAttributes._getName(source))) {
        // convert back DotAttributes#pos to LayoutProperties#location
        org.eclipse.gef.dot.internal.parser.point.Point posParsed = DotAttributes.getPosParsed(source);
        LayoutProperties.setLocation(target, new Point(posParsed.getX(), posParsed.getY()));
        break;
      }
    }
  }
}
~~~~

* * * * *

DOT.UI
------

-   **feature: org.eclipse.gef.dot.internal.ui**
-   **bundle: org.eclipse.gef.dot.internal.ui**

The [[DOT.UI|DOT#dotui]] module of [[DOT|DOT]] realizes the DOT editor as well as the DOT Graph View as end-user features, as outlined in the [[DOT User Guide|DOT-User-Guide]]. It does not provide any public API (yet), but exposes its internal API (guarded by an x-friends directive).

<div id="DOT.UI:Root">
</div>
### {Root}

-   **package: org.eclipse.gef.dot.internal.ui**

The [[{Root}|DOT#dotui:root]] package provides [[org.eclipse.gef.common.attributes.IAttributeCopier|Common#iattributecopier]] implementations that can be used to transfer attributes defined by [[DotAttributes|DOT#dotattributes]] into those defined by [[org.eclipse.gef.zest.fx.ZestProperties|Zest#zestproperties]].

#### Dot2ZestAttributesConverter, Zest2DotAttributesConverter

`Dot2ZestAttributesConverter` and `Zest2DotAttributesConverter` are [[org.eclipse.gef.common.attributes.IAttributeCopier|Common#iattributecopier]] implementations that allow to convert between attributes defined by [[DotAttributes|DOT#dotattributes]] and [[org.eclipse.gef.zest.fx.ZestProperties|Zest#zestproperties]]. This is internally used by the 'DOT Graph View' to render a DOT input based on [[Zest|Zest]].

#### DotBSplineInterpolator

The `DotBSplineInterpolator` is a specific [[IConnectionInterpolator|FX#iconnectioninterpolator]] that can be used to properly render B-Splines as DOT specifies them for edge positions.

#### DotArrowShapeDecorations

The `DotArrowShapeDecorations` utility class provides implementations for the different arrow shape edge decorations supported by DOT.
