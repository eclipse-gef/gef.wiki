
Examples (undeployed)
---------------------

-   **bundle: org.eclipse.gef.geometry.examples**

The examples provided by [Examples](Geometry-Examples#examples-undeployed) demonstrate how to use the API provided by the [Geometry](Geometry#geometry) module of [Geometry](Geometry). They are not deployed on our update-sites and have to checked out in source (`org.eclipse.gef.geometry.examples`) from our [GEF Git repository](https://github.com/eclipse/gef/). In order to have the example plug-in compile properly, all other required GEF bundles will either have to be installed (in a matching version) into your running eclipse platform (if this is used as target), added to a target definition (the target definitions contained in `org.eclipse.gef.target` may be augmented for this purpose), or checked out in source as well (see [GEF Project Contributor Guide](GEF-Contributor-Guide) for details on how to obtain the sources and setup your workspace). Having prepared everything as outlined before, the standalone example might easily be started by launching one of the following example classes from `org.eclipse.gef.geometry.examples` via the context menu ('Run As' -\> 'Java Application').

* * *

### Touch/Containment

-   **package: org.eclipse.gef.geometry.examples.containment**

The [Touch/Containment](Geometry-Examples#touch-containment) examples demonstrate touch and containment detection of [Ellipse](Geometry#ellipse) and [Polygon](Geometry#polygon) shapes with other [geometries](Geometry#igeometry-icurve-ishape-imultishape).

#### EllipseLineContainment

-   **class [org.eclipse.gef.geometry.examples.containment.EllipseLineContainment](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/containment/EllipseLineContainment.java)**

The `EllipseLineContainment` demonstrates touch/containment tests between [Ellipse](Geometry#ellipse) and [Line](Geometry#line).

![](images/geometry-examples/GEF-Geometry-Examples-EllipseLineContainment.png "GEF4-Geometry-Examples-EllipseLineContainment.png")

#### EllipsePolygonContainment

-   **class [org.eclipse.gef.geometry.examples.containment.EllipsePolygonContainment](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/containment/EllipsePolygonContainment.java)**

The `EllipsePolygonContainment` demonstrates touch/containment tests between [Ellipse](Geometry#ellipse) and [Polygon](Geometry#polygon).

![](images/geometry-examples/GEF-Geometry-Examples-EllipsePolygonContainment.png "GEF4-Geometry-Examples-EllipsePolygonContainment.png")

#### EllipseRectangleContainment

-   **class [org.eclipse.gef.geometry.examples.containment.EllipseRectangleContainment](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/containment/EllipseRectangleContainment.java)**

The `EllipseRectangleContainment` demonstrates touch/containment tests between [Ellipse](Geometry#ellipse) and [Rectangle](Geometry#rectangle).

![](images/geometry-examples/GEF-Geometry-Examples-EllipseRectangleContainment.png "GEF4-Geometry-Examples-EllipseRectangleContainment.png")

#### PolygonCubicCurveContainment

-   **class [org.eclipse.gef.geometry.examples.containment.PolygonCubicCurveContainment](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/containment/PolygonCubicCurveContainment.java)**

The `PolygonCubicCurveContainment` demonstrates touch/containment tests between [Polygon](Geometry#polygon) and [CubicCurve](Geometry#cubiccurve).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonCubicCurveContainment.png "GEF4-Geometry-Examples-PolygonCubicCurveContainment.png")

#### PolygonEllipseContainment

-   **class [org.eclipse.gef.geometry.examples.containment.PolygonEllipseContainment](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/containment/PolygonEllipseContainment.java)**

The `PolygonEllipseContainment` demonstrates touch/containment tests between [Polygon](Geometry#polygon) and [Ellipse](Geometry#ellipse).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonEllipseContainment.png "GEF4-Geometry-Examples-PolygonEllipseContainment.png")

#### PolygonLineContainment

-   **class [org.eclipse.gef.geometry.examples.containment.PolygonLineContainment](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/containment/PolygonLineContainment.java)**

The `PolygonLineContainment` demonstrates touch/containment tests between [Polygon](Geometry#polygon) and [Line](Geometry#line).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonLineContainment.png "GEF4-Geometry-Examples-PolygonLineContainment.png")

#### PolygonPolygonContainment

-   **class [org.eclipse.gef.geometry.examples.containment.PolygonPolygonContainment](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/containment/PolygonPolygonContainment.java)**

The `PolygonPolygonContainment` demonstrates touch/containment tests between [Polygons](Geometry#polygon).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonPolygonContainment.png "GEF4-Geometry-Examples-PolygonPolygonContainment.png")

#### PolygonPolylineContainment

-   **class [org.eclipse.gef.geometry.examples.containment.PolygonPolylineContainment](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/containment/PolygonPolylineContainment.java)**

The `PolygonPolylineContainment` demonstrates touch/containment tests between [Polygon](Geometry#polygon) and [Polyline](Geometry#polyline).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonPolylineContainment.png "GEF4-Geometry-Examples-PolygonPolylineContainment.png")

#### PolygonRectangleContainment

-   **class [org.eclipse.gef.geometry.examples.containment.PolygonRectangleContainment](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/containment/PolygonRectangleContainment.java)**

The `PolygonRectangleContainment` demonstrates touch/containment tests between [Polygon](Geometry#polygon) and [Rectangle](Geometry#rectangle).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonRectangleContainment.png "GEF4-Geometry-Examples-PolygonRectangleContainment.png")

* * *

### Demos

The [Demos](Geometry-Examples#demos) demonstrate some advanced features of [Geometry](Geometry).

#### BezierApproximationExample

-   **class [org.eclipse.gef.geometry.examples.demos.BezierApproximationExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/BezierApproximationExample.java)**

The `BezierApproximationExample` demonstrates how a [BezierCurve](Geometry#beziercurve) can be approximated from a list of [Points](Geometry#point).

![](images/geometry-examples/GEF-Geometry-Examples-BezierApproximationExample.png "GEF4-Geometry-Examples-BezierApproximationExample.png")

#### CAGExample

-   **class [org.eclipse.gef.geometry.examples.demos.CAGExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/CAGExample.java)**

The `CAGExample` demonstrates how constructive-area-geometry (CAG) can be applied through [Path](Geometry#path) representations.

![](images/geometry-examples/GEF-Geometry-Examples-CAGExample.png "GEF4-Geometry-Examples-CAGExample.png")

#### ConvexHullExample

-   **class [org.eclipse.gef.geometry.examples.demos.ConvexHullExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/ConvexHullExample.java)**

The `ConvexHullExample` demonstrates how a convex hull [Polygon](Geometry#polygon) can be computed from a set of [Points](Geometry#point).

![](images/geometry-examples/GEF-Geometry-Examples-ConvexHullExample.png "GEF4-Geometry-Examples-ConvexHullExample.png")

#### CubicCurveDeCasteljauExample

-   **class [org.eclipse.gef.geometry.examples.demos.CubicCurveDeCasteljauExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/CubicCurveDeCasteljauExample.java)**

The `CubicCurveDeCasteljauExample` demonstrates how a [CubicCurve](Geometry#cubiccurve) gets constructed using the *De Casteljau* algorithm.

![](images/geometry-examples/GEF-Geometry-Examples-CubicCurveDeCasteljauExample.png "GEF4-Geometry-Examples-CubicCurveDeCasteljauExample.png")

#### CubicInterpolationExample

-   **class [org.eclipse.gef.geometry.examples.demos.CubicInterpolationExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/CubicInterpolationExample.java)**

The `CubicInterpolationExample` demonstrates how a [CubicCurve](Geometry#cubiccurve) can be interpolated from a set of [Points](Geometry#point) using different *width coefficients*.

![](images/geometry-examples/GEF-Geometry-Examples-CubicInterpolationExample.png "GEF4-Geometry-Examples-CubicInterpolationExample.png")

#### CurvedPolygonExample

-   **class [org.eclipse.gef.geometry.examples.demos.CurvedPolygonExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/CurvedPolygonExample.java)**

The `CurvedPolygonExample` demonstrates usage of a [CurvedPolygon](Geometry#curvedpolygon), including containment tests for [Point](Geometry#point).

![](images/geometry-examples/GEF-Geometry-Examples-CurvedPolygonExample.png "GEF4-Geometry-Examples-CurvedPolygonExample.png")

#### RegionClippingExample

-   **class [org.eclipse.gef.geometry.examples.demos.RegionClippingExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/RegionClippingExample.java)**

The `RegionClippingExample` demonstrates how a [Region](Geometry#region) can be used to compute clipping areas.

![](images/geometry-examples/GEF-Geometry-Examples-RegionClippingExample.png "GEF4-Geometry-Examples-RegionClippingExample.png")

#### RegionOutlineExample

-   **class [org.eclipse.gef.geometry.examples.demos.RegionOutlineExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/RegionOutlineExample.java)**

The `RegionOutlineExample` demonstrates how a [Line](Geometry#line)-based outline can be computed from a [Region](Geometry#region).

![](images/geometry-examples/GEF-Geometry-Examples-RegionOutlineExample.png "GEF4-Geometry-Examples-RegionOutlineExample.png")

#### RingClippingExample

-   **class [org.eclipse.gef.geometry.examples.demos.RingClippingExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/RingClippingExample.java)**

The `RingClippingExample` demonstrates how demonstrates how a [Ring](Geometry#ring) can be used to compute clipping areas.

![](images/geometry-examples/GEF-Geometry-Examples-RingClippingExample.png "GEF4-Geometry-Examples-RingClippingExample.png")

#### RingOutlineExample

-   **class [org.eclipse.gef.geometry.examples.demos.RingOutlineExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/RingOutlineExample.java)**

The `RingOutlineExample` demonstrates how a [Line](Geometry#line)-based outline can be computed from a [Ring](Geometry#ring).

![](images/geometry-examples/GEF-Geometry-Examples-RingOutlineExample.png "GEF4-Geometry-Examples-RingOutlineExample.png")

#### TriangulationExample

-   **class [org.eclipse.gef.geometry.examples.demos.TriangulationExample](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/demos/TriangulationExample.java)**

The `TriangulationExample` demonstrates how a [Polygon](Geometry#polygon) can be triangulated into further triangular [Polygons](Geometry#polygon).

![](images/geometry-examples/GEF-Geometry-Examples-TriangulationExample.png "GEF4-Geometry-Examples-TriangulationExample.png")

* * *

### Intersection

-   **package: org.eclipse.gef.geometry.examples.intersection**

The [Intersection](Geometry-Examples#intersection) examples demonstrate how intersections of [geometries](Geometry#igeometry-icurve-ishape-imultishape) can be computed.

#### CubicCurvesIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.CubicCurvesIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/CubicCurvesIntersection.java)**

The `CubicCurvesIntersection` demonstrates intersection calculation for [CubicCurves](Geometry#cubiccurve).

![](images/geometry-examples/GEF-Geometry-Examples-CubicCurvesIntersection.png "GEF4-Geometry-Examples-CubicCurvesIntersection.png")

#### EllipseCubicCurveIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.EllipseCubicCurveIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/EllipseCubicCurveIntersection.java)**

The `EllipseCubicCurveIntersection` demonstrates intersection calculation between [Ellipse](Geometry#ellipse) and [CubicCurve](Geometry#cubiccurve).

![](images/geometry-examples/GEF-Geometry-Examples-EllipseCubicCurveIntersection.png "GEF4-Geometry-Examples-EllipseCubicCurveIntersection.png")

#### EllipseEllipseIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.EllipseEllipseIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/EllipseEllipseIntersection.java)**

The `EllipseEllipseIntersection` demonstrates intersection calculation between [Ellipses](Geometry#ellipse).

![](images/geometry-examples/GEF-Geometry-Examples-EllipseEllipseIntersection.png "GEF4-Geometry-Examples-EllipseEllipseIntersection.png")

#### EllipseLineIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.EllipseLineIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/EllipseLineIntersection.java)**

The `EllipseLineIntersection` demonstrates intersection calculation between [Ellipse](Geometry#ellipse) and [Line](Geometry#line).

![](images/geometry-examples/GEF-Geometry-Examples-EllipseLineIntersection.png "GEF4-Geometry-Examples-EllipseLineIntersection.png")

#### EllipsePolygonIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.EllipsePolygonIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/EllipsePolygonIntersection.java)**

The `EllipsePolygonIntersection` demonstrates intersection calculation between [Ellipse](Geometry#ellipse) and [Polygon](Geometry#polygon).

![](images/geometry-examples/GEF-Geometry-Examples-EllipsePolygonIntersection.png "GEF4-Geometry-Examples-EllipsePolygonIntersection.png")

#### EllipsePolylineIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.EllipsePolylineIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/EllipsePolylineIntersection.java)**

The `EllipsePolylineIntersection` demonstrates intersection calculation between [Ellipse](Geometry#ellipse) and [Polyline](Geometry#polyline).

![](images/geometry-examples/GEF-Geometry-Examples-EllipsePolylineIntersection.png "GEF4-Geometry-Examples-EllipsePolylineIntersection.png")

#### EllipseQuadraticCurveIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.EllipseQuadraticCurveIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/EllipseQuadraticCurveIntersection.java)**

The `EllipseQuadraticCurveIntersection` demonstrates intersection calculation between [Ellipse](Geometry#ellipse) and [QuadraticCurve](Geometry#quadraticcurve).

![](images/geometry-examples/GEF-Geometry-Examples-EllipseQuadraticCurveIntersection.png "GEF4-Geometry-Examples-EllipseQuadraticCurveIntersection.png")

#### EllipseRectangleIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.EllipseRectangleIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/EllipseRectangleIntersection.java)**

The `EllipseRectangleIntersection` demonstrates intersection calculation between [Ellipse](Geometry#ellipse) and [Rectangle](Geometry#rectangle).

![](images/geometry-examples/GEF-Geometry-Examples-EllipseRectangleIntersection.png "GEF4-Geometry-Examples-EllipseRectangleIntersection.png")

#### PolygonCubicCurveIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.PolygonCubicCurveIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/PolygonCubicCurveIntersection.java)**

The `PolygonCubicCurveIntersection` demonstrates intersection calculation between [Polygon](Geometry#polygon) and [CubicCurve](Geometry#cubiccurve).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonCubicCurveIntersection.png "GEF4-Geometry-Examples-PolygonCubicCurveIntersection.png")

#### PolygonEllipseIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.PolygonEllipseIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/PolygonEllipseIntersection.java)**

The `PolygonEllipseIntersection` demonstrates intersection calculation between [Polygon](Geometry#polygon) and [Ellipse](Geometry#ellipse).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonEllipseIntersection.png "GEF4-Geometry-Examples-PolygonEllipseIntersection.png")

#### PolygonLineIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.PolygonLineIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/PolygonLineIntersection.java)**

The `PolygonLineIntersection` demonstrates intersection calculation between [Polygon](Geometry#polygon) and [Line](Geometry#line).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonLineIntersection.png "GEF4-Geometry-Examples-PolygonLineIntersection.png")

#### PolygonPolygonIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.PolygonPolygonIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/PolygonPolygonIntersection.java)**

The `PolygonPolygonIntersection` demonstrates intersection calculation between [Polygons](Geometry#polygon).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonPolygonIntersection.png "GEF4-Geometry-Examples-PolygonPolygonIntersection.png")

#### PolygonPolylineIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.PolygonPolylineIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/PolygonPolylineIntersection.java)**

The `PolygonPolylineIntersection` demonstrates intersection calculation between [Polygon](Geometry#polygon) and [Polyline](Geometry#polyline).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonPolylineIntersection.png "GEF4-Geometry-Examples-PolygonPolylineIntersection.png")

#### PolygonQuadraticCurveIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.PolygonQuadraticCurveIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/PolygonQuadraticCurveIntersection.java)**

The `PolygonQuadraticCurveIntersection` demonstrates intersection calculation between [Polygon](Geometry#polygon) and [QuadraticCurve](Geometry#quadraticcurve).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonQuadraticCurveIntersection.png "GEF4-Geometry-Examples-PolygonQuadraticCurveIntersection.png")

#### PolygonRectangleIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.PolygonRectangleIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/PolygonRectangleIntersection.java)**

The `PolygonRectangleIntersection` demonstrates intersection calculation between [Polygon](Geometry#polygon) and [Rectangle](Geometry#rectangle).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonRectangleIntersection.png "GEF4-Geometry-Examples-PolygonRectangleIntersection.png")

#### QuadraticCurvesIntersection

-   **class [org.eclipse.gef.geometry.examples.intersection.QuadraticCurvesIntersection](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/intersection/QuadraticCurvesIntersection.java)**

The `QuadraticCurvesIntersection` demonstrates intersection calculation between [QuadraticCurves](Geometry#quadraticcurve).

![](images/geometry-examples/GEF-Geometry-Examples-QuadraticCurvesIntersection.png "GEF4-Geometry-Examples-QuadraticCurvesIntersection.png")

* * *

### Scaling/Rotating

-   **package: org.eclipse.gef.geometry.examples.scalerotate**

The [Scaling/Rotating](Geometry-Examples#scaling-rotating) examples demonstrate how to scale/rotate [geometries](Geometry#igeometry-icurve-ishape-imultishape).

#### CubicCurveScaleRotate

-   **class [org.eclipse.gef.geometry.examples.intersection.CubicCurveScaleRotate](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/scalerotate/CubicCurveScaleRotate.java)**

The `CubicCurveScaleRotate` demonstrates rotating/scaling of [CubicCurves](Geometry#cubiccurve).

![](images/geometry-examples/GEF-Geometry-Examples-CubicCurveScaleRotate.png "GEF4-Geometry-Examples-CubicCurveScaleRotate.png")

#### PolygonScaleRotate

-   **class [org.eclipse.gef.geometry.examples.intersection.PolygonScaleRotate](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.geometry.examples/src/org/eclipse/gef/geometry/examples/scalerotate/PolygonScaleRotate.java)**

The `PolygonScaleRotate` demonstrates rotating/scaling of [Polygons](Geometry#polygon).

![](images/geometry-examples/GEF-Geometry-Examples-PolygonScaleRotate.png "GEF4-Geometry-Examples-PolygonScaleRotate.png")
