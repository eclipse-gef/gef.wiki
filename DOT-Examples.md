
Examples (undeployed)
---------------------

-   **bundle: org.eclipse.gef.dot.examples**

The examples provided by [Examples](#Examples_(undeployed) "wikilink") demonstrate how to use the API provided by the [[DOT|DOT#dot]] module of [[DOT|DOT]]. They are not deployed on our update-sites and have to checked out in source (`org.eclipse.gef.dot.examples`) from our [GEF Git repository](http://git.eclipse.org/c/gef/org.eclipse.gef.git/). In order to have the example plug-in compile properly, all other required GEF bundles will either have to be installed (in a matching version) into your running eclipse platform (if this is used as target), added to a target definition (the target definitions contained in `org.eclipse.gef.target` may be augmented for this purpose), or checked out in source as well (see [[ GEF Project Contributor Guide|GEF-Contributor-Guide]] for details on how to obtain the sources and setup your workspace). Having prepared everything as outlined before, the standalone example might easily be started by launching one of the following example classes from `org.eclipse.gef.dot.examples` via the context menu ('Run As' -\> 'Java Application').

#### DotImportExample

-   **class [org.eclipse.gef.dot.examples.DotImportExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.dot.examples/src/org/eclipse/gef/dot/examples/DotImportExample.java)**

The `DotImportExample` demonstrates how a [[Graph|Graph#graph-node-edge]] with [[DotProperties|DOT#dotproperties]] can be constructed from [DOT](http://www.graphviz.org/doc/info/lang.html) input using [[DotImport|DOT#dotimport]].

#### DotExportExample

-   **class [org.eclipse.gef.dot.examples.DotExportExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.dot.examples/src/org/eclipse/gef/dot/examples/DotExportExample.java)**

The `DotExportExample` demonstrates how a [[Graph|Graph#graph-node-edge]] with [[DotProperties|DOT#dotproperties]] can be serialized into [DOT](http://www.graphviz.org/doc/info/lang.html) using [[DotExport|DOT#dotexport]].

#### DotLayoutExample

-   **class [org.eclipse.gef.dot.examples.DotLayoutExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.dot.examples/src/org/eclipse/gef/dot/examples/DotLayoutExample.java)**

![](DotLayoutExample.png "DotLayoutExample.png")

The `DotLayoutExample` is [[Zest|Zest]]-based example that demonstrates how the DOT native executable can be used to layout a [[Graph|Graph#graph]] using [[DotImport|DOT#dotimport]], [[DotExport|DOT#dotexport]], [[DotExecutableUtils|DOT#dotexecutableutils]], and [[DotAttributes|DOT#dotattributes]].
