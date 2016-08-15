
Logo Example (Standalone, Eclipse UI, Web)
------------------------------------------

The GEF MVC Logo example demonstrates the interplay of all MVC components (i.e. MVC, MVC.FX, MVC.UI, and MVC.FX.UI), and is also based on other GEF components. It comes in three variants: a [standalone JavaFX application](#Logo_Example_(Standalone) "wikilink"), a deployed [Eclipse UI-integration](#Logo_Example_(UI-integration) "wikilink"), as well as a JNLP-based [web integration](##Logo_Example_(Web-integration) "wikilink").

### Logo Example (Standalone)

-   **bundle: org.eclipse.gef.mvc.examples.logo**

The standalone JavaFX application is only indirectly-bundled on our update-site and can better be checked out in source (`org.eclipse.gef.mvc.examples.logo`) from our [GEF Git repository](https://github.com/eclipse/gef/). In order to have the example plug-in compile properly, all other required GEF bundles will either have to be installed (in a matching version) into your running eclipse platform (if this is used as target), added to a target definition (the target definitions contained in `org.eclipse.gef.target` may be augmented for this purpose), or checked out in source as well. You will also have to install e(fx)clipse in your running eclipse instance and target platform (see [GEF Project Contributor Guide](GEF-Contributor-Guide) for details on how to obtain the sources and setup your workspace). Having prepared everything as outlined before, the standalone example might easily be started by launching `org.eclipse.gef.mvc.examples.logo.MvcLogoExample` via the context menu ('Run As' -\> 'Java Application').

![](images/mvc-logo-example/GEF_MVC_FX_Example.png "GEF_MVC_FX_Example.png")

### Logo Example (UI-integration)

-   **feature: org.eclipse.gef.mvc.examples**
-   **bundle: org.eclipse.gef.mvc.examples**
-   **bundle: org.eclipse.gef.mvc.examples.logo**
-   **bundle: org.eclipse.gef.mvc.examples.logo.ui**

The Eclipse UI-integrated version of the [Logo Example](#Logo_Example_(Standalone) "wikilink"), which integrates with the Eclipse Workbench operation history as well as the Eclipse UI properties view, can simply be installed from our update-sites. It is accessible via the 'GEF4 MVC Logo Example' view, which can be opened via the *Window -\> Show View -\> Other...* menu, being located in the *Other* category.

<small>Note that, if you are running on Linux with GTK3, you have to force SWT to use the GTK2 API by setting the environment variable SWT\_GTK3 to 0, because of a JavaFX/SWT integration bug ([Bugzilla \#469126](https://bugs.eclipse.org/bugs/show_bug.cgi?id=469126)).</small>

![](images/mvc-logo-example/GEF_MVC_FX_UI_Example.png "GEF_MVC_FX_UI_Example.png")

### Logo Example (Web-integration)

-   **bundle: org.eclipse.gef.mvc.examples.logo.web**

The web-integrated version of the standalone application is realized via Java WebStart.

![](images/mvc-logo-example/GEF_MVC_FX_Example_Web.png "GEF_MVC_FX_Example_Web.png")

The web-integrated version of the standalone example is provided in a bundled form on hudson.eclipse.org and can be accessed at [<https://hudson.eclipse.org/gef/job/gef-master/lastSuccessfulBuild/artifact/org.eclipse.gef.mvc.examples.logo.web-files/index.html>](https://hudson.eclipse.org/gef/job/gef-master/lastSuccessfulBuild/artifact/org.eclipse.gef.mvc.examples.logo.web-files/index.html). You will need to have the Java plug-in installed into your browser (see [How can I run or activate Java in the browser?](https://www.java.com/en/download/help/browser_activate_plugin.xml) for details) to properly run the example, and you will have to adjust your Java plug-in security settings to *Enable Java content in the browser* and use security level *High* instead of *Very High* (see [How do I control when an untrusted applet or application runs in my web browser?](https://www.java.com/en/download/help/jcp_security.xml)).

**Please note that running the web example from your local workspace will not be possible if you use a Java plug-in of Java 8 Update 20 and later versions. This is because the *Medium* security level that still allowed the execution of unsigned applications has been removed, and because the MVC Logo web example, if built locally (using Maven/Tycho), is unsigned (we use a special Maven profile that enables signing with the Eclipse Foundation certificate on hudson.eclipse.org only).**
