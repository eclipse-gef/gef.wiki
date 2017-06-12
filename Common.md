*Note to non-wiki readers: This documentation is generated from the GEF@github.com wiki - if you have corrections or additions it would be awesome if you could contribute them to [the original wiki page](https://github.com/eclipse/gef/wiki/Common)*.

Introduction
------------

The <span style="color:#5B8E92">[Common](Common)</span> component provides key concepts and infrastructure to be potentially used by all other GEF components. It is internally comprised out of a single **[Common](Common#common)** module.

![](images/common/components.common.jpeg)

* * *

Common
------

-   **feature: org.eclipse.gef.common**
-   **bundle: org.eclipse.gef.common**

The [Common](Common#common) module of [Common](Common) provides basic abstractions and related support classes within the following packages:

-   [Activate](Common#activate): A general abstraction for *activatable* objects and a related support class
-   [Adapt](Common#adapt): A general abstraction for *adaptable* objects and related support classes
-   [Adapt.Inject](Common#adaptinject): [Google Guice](https://github.com/google/guice)-based support for injecting and scoping adapters at adaptable objects
-   [Attributes](Common#attributes): A general abstraction of an attribute store
-   [Beans.Binding](Common#beansbinding): JavaFX-style bindings for the properties provided by [Beans.Property](Common#beansproperty).
-   [Beans.Property](Common#beansproperty): JavaFX-style properties for [Google Guava](https://github.com/google/guava)'s [com.google.common.collect.Multiset](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/Multiset.html) and [com.google.common.collect.SetMultimap](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/SetMultimap.html) as well as replacements for JavaFX's Set, List, and Map collection properties
-   [Beans.Value](Common#beansvalue): Observable value abstraction related to the collections offered by [Collections](Common#collections) as well as writable value abstractions related to the properties offered by [Beans.Property](Common#beansproperty).
-   [Collections](Common#collections): JavaFX-style observable collections for [Google Guava](https://github.com/google/guava)'s [com.google.common.collect.Multiset](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/Multiset.html) and [com.google.common.collect.SetMultimap](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/SetMultimap.html) collections and related listener abstractions.
-   [Dispose](Common#dispose): A general abstraction for *disposable* objects
-   [Reflect](Common#reflect): A utility class for working with Java Reflection

* * *

### [Activate](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/activate)

-   **package: org.eclipse.gef.common.activate**

The [Activate](Common#activate) package provides a general abstraction for objects that maintain an active state ([IActivatable](Common#iactivatable)) as well as a support-class ([ActivatableSupport](Common#activatablesupport)) that can be used as a delegate to simply implement [IActivatable](Common#iactivatable) conferment to its contract.

#### [IActivatable](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/activate/IActivatable.java)

An `IActivatable` maintains an 'active' state and can be activated and deactivated. The active state of an `IActivatable` is exposed via an (observable) [javafx.beans.property.ReadOnlyBooleanProperty](http://docs.oracle.com/javafx/2/api/javafx/beans/property/ReadOnlyBooleanProperty.html), so listeners can easily observe the active state.

#### [ActivatableSupport](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/activate/ActivatableSupport.java)

To enforce that implementers of [IActivatable](Common#iactivatable) properly follow the above outlined contract, `ActivatableSupport` may be used. It does not formally implement the [IActivatable](Common#iactivatable) interface but provides implementations for all its methods and can thus be simply used as a delegate, as follows:

~~~java
public class MyActivatable implements IActivatable {

  // create delegate
  private ActivatableSupport acs = new ActivatableSupport(this);

  public void activate() {
    acs.activate(null /* pre-activation hook */, this::doActivate /* post-activation hook */);
  }
  
  ...
}
~~~

* * *

### [Adapt](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt)

-   **package: org.eclipse.gef.common.adapt**

The [Adapt](Common#adapt) package provides a modernized interpretation of [org.eclipse.core.runtime.IAdaptable](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/runtime/IAdaptable.html). The motivation behind this extension and a short overview is given in [IAdaptable - GEF's Interpretation of a Classic](http://nyssen.blogspot.de/2014/11/iadaptable-gef4s-interpretation-of.html). In detail, the enhancements provided by [Adapt](Common#adapt) are:

1.  Adapters may be registered and retrieved by means of a [com.google.common.reflect.TypeToken](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/reflect/TypeToken.html) key as an alternative to a Class key, which ensures that adapters with parameterized types may also be registered and retrieved in a type-safe manner, not only via their raw type. For instance, an adapter instance *a1* of parameterized type *A<T1>* and an instance *a2* of type *A<T2>* can both be registered at an [IAdaptable](Common#iadaptable-adapterkey). The [MVC](MVC) component makes use of this intensively, when registering providers, i.e. a Provider<? extends IGeometry> and a Provider<? extends IFXAnchor> can both be registered at an IVisualPart simultaneously.
2.  Adapters may (optionally) be registered and retrieved by providing an additional role key, which allows to register multiple adapters of the same type (using different roles) at an [IAdaptable](Common#iadaptable-adapterkey). For instance, adapter instances *a1* and *a2* of type *A* can both be registered at an adaptable using different roles. The [MVC](MVC) component again makes use of this, when registering providers. Different geometry providers (Provider<? extends IGeometry>) are e.g. registered for selection and hover feedback, by registering respective providers with respective roles.
3.  Adapters may request a back-reference to the respective [IAdaptable](Common#iadaptable-adapterkey) they get registered at, by implementing a respective back-interface ([IAdaptable.Bound](Common#iadaptablebound)). Again, this is intensively used within [MVC](MVC), where an IBehavior or IPolicy for instance needs to be aware of the host IVisualPart it is registered at.
4.  IAdaptable provides support for registering property change listeners, to be notified whenever adapters are registered or unregistered.

Besides the [IAdaptable](Common#iadaptable-adapterkey), [IAdaptable.Bound](Common#iadaptablebound), and [AdapterKey](Common#iadaptable-adapterkey) abstractions that formalize the modernized adaptable pattern, the package also provides a supporting class ([AdaptableSupport](Common#adaptablesupport)) to implement [IAdaptable](Common#iadaptable-adapterkey) in compliance with its contract, as well as a standalone implementation ([AdapterStore](Common#adapterstore)).

#### [IAdaptable](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/IAdaptable.java), [AdapterKey](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/AdapterKey.java)

An `IAdaptable` provides facilities to register adapters and to retrieve them via a combination of a type key ([java.lang.Class](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Class.html) or [com.google.common.reflect.TypeToken](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/reflect/TypeToken.html)) and an (optional) [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) role, which are combined in an `AdapterKey`. Having the option to use a [com.google.common.reflect.TypeToken](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/reflect/TypeToken.html) instead of a simple [java.lang.Class](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Class.html) key, enables the type-safe retrieval of adapters with parameterized types. The combination with an additional (optional) role enables that multiple adapters of the same type may be registered at an `IAdaptable`.

The 'traditional' getAdapter(Class&lt;T&gt;) method provided by the Eclipse Core Runtime [org.eclipse.core.runtime.IAdaptable](http://help.eclipse.org/topic/org.eclipse.platform.doc.isv/reference/api/org/eclipse/core/runtime/IAdaptable.html) here is a mere convenience operation that will retrieve the single adapter registered with the respective [java.lang.Class](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Class.html) key and the *default* role (or the only adapter registered under the given [java.lang.Class](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Class.html) key, if there is only one adapter for that type key).

Before retrieving adapters from an `IAdaptable`, they have to be registered. The registration again includes a role (while a 'default' role is used in case no role is provided) and might require additional information about the actual adapter type by means of a [com.google.common.reflect.TypeToken](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/reflect/TypeToken.html). The additional type information is required in case it cannot be inferred from the registered adapter instance itself (which is the case for parameterized types).

An adapter can thus now be registered and retrieved in various ways:

~~~java
  // register and retrieve adapter 'a' of raw type 'A' under 'default' role (type info not required)
  adaptable.setAdapter(a);
  A a = adaptable.getAdapter(A.class);

  // register and retrieve adapter 'a' of parameterized type 'A<T>' under 'default' role (type info required)
  adaptable.setAdapter(new TypeToken<A<T>>(){}, a);
  A<T> a = adaptable.getAdapter(new TypeToken<A<T>>(){});

  // register and retrieve adapter 'a' of raw type 'A' under role 'a1' (type info not required)
  adaptable.setAdapter(a, "a1");
  A a = adaptable.getAdapter(AdapterKey.get(A.class, "a1"));

  // register and retrieve adapter 'a' of parameterized type 'A<T>' under role 'a1' (type info required)
  adaptable.setAdapter(new TypeToken<A<T>>(){}, a, "a1");
  A a = adaptable.getAdapter(AdapterKey.get(new TypeToken<A<T>>(){}, "a1"));
~~~

To formalize support for notifying listeners about registration and unregistration of adapters, `IAdaptable` provides its adapters via an [javafx.collections.ObservableMap](http://docs.oracle.com/javafx/2/api/javafx/collections/ObservableMap.html) and an (unmodifiable) [javafx.beans.property.ReadOnlyMapProperty](http://docs.oracle.com/javafx/2/api/javafx/beans/property/ReadOnlyMapProperty.html).

#### <a name="iadaptablebound"></a>[IAdaptable.Bound](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/IAdaptable.java)

To formalize that an adapter may need to obtain a back reference to an [IAdaptable](Common#iadaptable-adapterkey), the `IAdaptable.Bound` interface was introduced. If an adapter implements this interface, the adaptable at which the adapter is registered is responsible of providing a back reference to the adapter as follows:

~~~java
public class MyAdaptable implements IAdaptable {
  
  public <T> void setAdapter(T adapter) {
    ...
    if (adapter instanceof IAdaptable.Bound) {
      ((IAdaptable.Bound<A>) adapter).setAdaptable(this);
    ...
  }

  public <T> void unsetAdapter(T adapter) {
    ...
    if (adapter instanceof IAdaptable.Bound) {
      ((IAdaptable.Bound<A>) adapter).setAdaptable(null);
    }
    ...
  }

  ...
}
~~~

#### [AdaptableSupport](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/AdaptableSupport.java)

To enforce that implementers of [IAdaptable](Common#iadaptable-adapterkey) properly follow the above outlined contract, `AdaptableSupport` may be used. It does not formally implement the [IAdaptable](Common#iadaptable-adapterkey) interface but provides implementations for all its methods and can thus be simply used as a delegate, as follows:

~~~java
public class MyAdaptable implements IAdaptable {

  // create delegate
  private AdaptableSupport<MyAdaptable> ads = new AdaptableSupport<MyAdaptable>(this);

  public <T> T getAdapter(AdapterKey<T> key){
    return ads.getAdapter(key);
  }

  ...
}
~~~

#### [AdapterStore](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/AdapterStore.java)

An `AdaptableStore` is an [IAdaptable](Common#iadaptable-adapterkey) implementation that can be used standalone.

* * *

### <a name="adaptinject"></a>[Adapt.Inject](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/inject)

-   **package: org.eclipse.gef.common.adapt.inject**

The [Adapt.Inject](Common#adaptinject) package contains [Google Guice](https://github.com/google/guice)-based support for injecting adapters into an [IAdaptable](Common#iadaptable-adapterkey). That is, if an [IAdaptable](Common#iadaptable-adapterkey) implementation provides an @InjectAdapters annotation on its &lt;T&gt; setAdapter(TypeToken&lt;T&gt;, T, String) method, and if corresponding adapter (map) bindings qualified with an @AdapterMap annotation are provided within a [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html), adapter instances can automatically be injected into instances of the [IAdaptable](Common#iadaptable-adapterkey). It needs to be pointed out that respective adapter (map) bindings are evaluated polymorphically, i.e. a concrete adaptable will also be injected with all adapters that registered for super types of it.

In addition to basic injection support for adapters, the package also provides support for scoping all objects that are injected in the (transitive) context of an [IAdaptable](Common#iadaptable-adapterkey) by means of a dedicated [com.google.inject.Scope](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Scope.html) ([AdaptableScope](Common#adaptablescope-adaptablescopes)).

#### [AdapterInjectionSupport](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/inject/AdapterInjectionSupport.java), [AdaptableTypeListener](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/inject/AdaptableTypeListener.java), [AdapterInjector](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/inject/AdapterInjector.java)

To enable injection of adapters to an [IAdaptable](Common#iadaptable-adapterkey), a specific [com.google.inject.spi.TypeListener](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/spi/TypeListener.html) (`AdaptableTypeListener`) needs to be registered in the [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html). To ensure this is done properly, a respective support [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html) is provided, namely `AdapterInjectionSupport`, which can easily be integrated into a custom [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html) as follows:

~~~java
public class MyModule extends AbstractModule {

  @Override
  protected void configure() {
    // register adapter map injection support
    install(new AdapterInjectionSupport());

    ...
  }
}
~~~

This will ensure that the `AdaptableTypeListener` is properly registered (and itself injected). The `AdaptableTypeListener` will register a dedicated [com.google.inject.MembersInjector](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/MembersInjector.html) (`AdapterInjector`) on all suitable [IAdaptable](Common#iadaptable-adapterkey) implementations it encounters.

#### [@InjectAdapters](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/inject/InjectAdapters.java)

Specifying the injection point (i.e. the &lt;T&gt; setAdapter(TypeToken&lt;T&gt;, T, String) method within a respective [IAdaptable](Common#iadaptable-adapterkey) implementation is achieved by adding an @InjectAdapters annotation as follows:

~~~java
public class MyAdaptable implements IAdaptable {

  @InjectAdapters
  public <T> void setAdapter(TypeToken<T> adapterType, T adapter, String role) {
    ...
  }
}
~~~

#### [AdapterMap](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/inject/AdapterMap.java), [AdapterMaps](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/inject/AdapterMaps.java)

Specifying the to be injected adapters is performed by means of map bindings in the [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html), which are qualified with an @AdapterMap annotation. In case the actual type of the to be registered adapter cannot be inferred from the adapter instance itself, or from the respective binding, information about the actual adapter type has to be provided via the [AdapterKey](Common#iadaptable-adapterkey) used in all bindings. Where the type of an adapter can be inferred from the instance or the binding itself, it may be omitted.

~~~java
public class MyModule extends AbstractModule {

  @Override
  protected void configure() {
    ...

   // obtain a map binder to bind adapters for the respective IAdaptable type.
   MapBinder<AdapterKey<?>, Object> adapterMapBinder = AdapterMaps.getAdapterMapBinder(binder(), MyAdaptable.class);
    
   // add adapter (map) binding for binding adapter 'a' of raw type 'A' with 'default' role to each MyAdaptable instance;
   // type information can be omitted, as it can be inferred from the adapter instance
   adapterMapBinder.addBinding(AdapterKey.defaultRole()).toInstance(a);

   // add adapter (map) binding for binding an instance of raw type 'A' with role 'r' to each MyAdaptable instance;
   // type information can be omitted, as it can be inferred from the binding
   adapterMapBinder.addBinding(AdapterKey.role("r").to(A.class);

   // add adapter (map) binding for binding adapter 'a' of parameterized type 'A<T>' with 'default' role to each MyAdaptable instance;
   // type information is required, as it cannot be inferred from the adapter instance, nor from the binding
   adapterMapBinder.addBinding(AdapterKey.get(new TypeToken<A<T>>(){})).toInstance(a); 

   ...
  }
}
~~~

When adapter map injection is properly enabled in the [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html), all suitable [IAdaptable](Common#iadaptable-adapterkey) instances that are created through an [com.google.inject.Injector](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Injector.html), which is aware of the respective [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html), will be injected.

To this extend, the `@AdapterMap`-bindings can be compared to the Guice [@Named](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/name/Named.html)-bindings, only that a [java.lang.Class](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Class.html) instead of a [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) key is used. However, `@AdapterMap`-bindings are more powerful, as they are evaluated polymorphically. That is, if a binding is specified for a specific [IAdaptable](Common#iadaptable-adapterkey), let's say 'A', it will be evaluated for instances of all subtypes of 'A' as well, as long as they are suitable for injection (i.e. they directly or via inheritance provide a respective method eligible for adapter injection). This is a very powerful mechanism that is used intensively by the [MVC](MVC) component. It allows to register certain adapters already for some abstract base type, so that each concrete sub-type will be injected with a respective adapter instance.

In addition, adapter map bindings can be conditional, by qualifying them with a (transitive) adaptable type and role. The respective binding will then only be evaluated in case an adaptable of specified type (which is itself adapted under a specific role) exists in the adaptable-adapter chain of the adaptable that is to be injected. A potential use case is to bind different behaviors and policies for visual parts within respective viewers:

~~~java
  // bindings related to GeometricShapePart within content viewer
  bindGeometricShapePartAdaptersInContentViewerContext(AdapterMaps.getAdapterMapBinder(
    binder(), 
    GeometricShapePart.class,
    AdapterKey.get(IViewer.class, CONTENT_VIEWER_ROLE)));
    
  // bindings related to GeometricShapePart within palette viewer  
  bindGeometricShapePartAdapterInPaletteViewerContext(AdapterMaps.getAdapterMapBinder(
    binder(), 
    GeometricShapePart.class, 
    AdapterKey.get(IViewer.class, PALETTE_VIEWER_ROLE)));
~~~

In case an adapter map binding is conditional, the AdapterInjector defers its injection until the complete adaptable-adapter chain has been established.

#### [AdaptableScope](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/inject/AdaptableScope.java), [AdaptableScopes](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/adapt/inject/AdaptableScopes.java)

An `AdaptableScope` is a Guice [com.google.inject.Scope](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Scope.html) that is bound to an [IAdaptable](Common#iadaptable-adapterkey) instance. It can be used to scope the object instances (not limited to adapters) during injection. To enable this, bindings have to be 'scoped' and the scope has to be entered for the respective [IAdaptable](Common#iadaptable-adapterkey) instance before injection of adapters is triggered (which is supported best by using the `AdaptableScopes` support class).

Scoping bindings can simply be performed in a Guice [com.google.inject.Module](http://google.github.io/guice/api-docs/3.0/javadoc/com/google/inject/Module.html) as follows:

~~~java
public class MyModule extends AbstractModule {

  @Override
  protected void configure() {
    ...

    // within the context of IAdaptable 'A', reuse a single instance of type 'B'
    binder().bind(B.class).in(AdaptableScopes.typed(A.class));

    ...
  }
}
~~~

Entering the respective AdaptableScope is internally performed by the AdapterInjector.

* * *

### [Attributes](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/attributes)

-   **package: org.eclipse.gef.common.attributes**

The [Attributes](Common#attributes) package provides abstractions around string-key based (object) properties.

#### [IAttributeStore](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/attributes/IAttributeStore.java)

The `IAttributeStore` is a general abstraction that provides support for storing and retrieving [java.lang.Object](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/Object.html) attributes via [java.lang.String](http://docs.oracle.com/javase/7/docs/api/index.html?java/lang/String.html) keys in the form of an (observable) map property.

#### [IAttributeCopier](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/attributes/IAttributeCopier.java)

The `IAttributeCopier` is a general abstraction for a copier that can transfer/copy attributes from one [IAttributeStore](Common#iattributestore) to another. It provides static `NULL_COPY` and `SHALLOW_COPY` default copier implementations.

* * *

### <a name="beansbinding"></a>[Beans.Binding](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/beans/binding)

-   **package: org.eclipse.gef.common.beans.binding**

The [Beans.Binding](Common#beansbinding) package provides binding implementations for [Google Guava](https://github.com/google/guava)'s [com.google.common.collect.Multiset](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/Multiset.html) and [com.google.common.collect.SetMultimap](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/SetMultimap.html) collections, as well as replacements for JavaFX's (internal) expression helper classes, which are used by the JavaFX property replacement classes provided by [Beans.Property](Common#beansproperty).

* * *

### <a name="beansproperty"></a>[Beans.Property](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/beans/property)

-   **package: org.eclipse.gef.common.beans.property**

The [Beans.Property](Common#beansproperty) package provides (observable) property abstractions and implementations for [Google Guava](https://github.com/google/guava)'s [com.google.common.collect.Multiset](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/Multiset.html) and [com.google.common.collect.SetMultimap](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/SetMultimap.html) collections, as well as replacements for JavaFX's list, set, and map property base classes ([javafx.beans.property.ReadOnlyMapPropertyBase](http://docs.oracle.com/javafx/2/api/javafx/beans/property/ReadOnlyMapPropertyBase.html), [javafx.beans.property.ReadOnlyListPropertyBase](http://docs.oracle.com/javafx/2/api/javafx/beans/property/ReadOnlyListPropertyBase.html), [javafx.beans.property.ReadOnlySetPropertyBase](http://docs.oracle.com/javafx/2/api/javafx/beans/property/ReadOnlySetPropertyBase.html), [javafx.beans.property.SimpleMapProperty](http://docs.oracle.com/javafx/2/api/javafx/beans/property/SimpleMapProperty.html), [javafx.beans.property.SimpleListProperty](http://docs.oracle.com/javafx/2/api/javafx/beans/property/SimpleListProperty.html), [javafx.beans.property.SimpleSetProperty](http://docs.oracle.com/javafx/2/api/javafx/beans/property/SimpleSetProperty.html)).

A good overview about how to use the properties provided by [Beans.Property](Common#beansproperty) is given in [GEF Common Collections and Properties - Guava goes FX](http://nyssen.blogspot.de/2016/04/gef4-common-collections-and-properties.html).

* * *

### <a name="beansvalue"></a>[Beans.Value](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/beans/value)

-   **package: org.eclipse.gef.common.beans.value**

The [Beans.Value](Common#beansvalue) package provides ObservableValue and WritableValue abstractions related to [Google Guava](https://github.com/google/guava)'s [com.google.common.collect.Multiset](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/Multiset.html) and [com.google.common.collect.SetMultimap](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/SetMultimap.html) collections. These are implemented by the observable collections and properties provided by [Collections](Common#collections) and [Beans.Property](Common#beansproperty).

* * *

### [Collections](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/collections)

-   **package: org.eclipse.gef.common.collections**

The [Collections](Common#collections) package provides observable variants of [Google Guava](https://github.com/google/guava)'s [com.google.common.collect.Multiset](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/Multiset.html) and [com.google.common.collect.SetMultimap](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/SetMultimap.html) collections as well as a utility class via which these observable collection as well replacements for JavaFX's observable collections (that fix some issues) can be instantiated.

A good overview about how to use the collections provided by [Collections](Common#collections) and some insight about the additions and workarounds for the JavaFX provided collections is given in [GEF Common Collections and Properties - Guava goes FX](http://nyssen.blogspot.de/2016/04/gef4-common-collections-and-properties.html).

#### CollectionUtils

`CollectionUtils` is a utility class that augments [javafx.collections.FXCollections](http://docs.oracle.com/javafx/2/api/javafx/collections/FXCollections.html). It provides static utility methods to create the observable equivalents for [com.google.common.collect.Multiset](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/Multiset.html) and [com.google.common.collect.SetMultimap](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/SetMultimap.html), as well as the replacement classes for the JavaFX collections that are provided.

#### ObservableMultiset, ObservableMultisetWrapper, UnmodifiableObservableMultisetWrapper

`ObservableMultiset` is an observable variant of [Google Guava](https://github.com/google/guava)'s [com.google.common.collect.Multiset](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/Multiset.html) in the style of a JavaFX observable collection. There are two concrete (internal) implementations, `ObservableMultisetWrapper` as well as `UnmodifiableObservableMultisetWrapper`, which should not be accessed directly but can be created using the utility operations provided by [CollectionUtils](Common#collectionutils).

#### ObservableSetMultimap, ObservableSetMultimapWrapper, UnmodifiableObservableSetMultimapWrapper

`ObservableSetMultimap` is an observable variant of [com.google.common.collect.SetMultimap](http://google.github.io/guava/releases/15.0/api/docs/com/google/common/collect/SetMultimap.html) in the style of a JavaFX observable collection. There are two concrete (internal) implementations, `ObservableSetMultimapWrapper` as well as `UnmodifiableObservableSetMultimapWrapper`, which should not be accessed directly but can be created using the utility operations provided by [CollectionUtils](Common#collectionutils).

#### MultisetListenerHelper, SetMultimapListenerHelper

The `MultisetListenerHelper` and `SetMultimapListenerHelper` are (internal) delegate classes that are used internally by [ObservableMultiset](Common#observablemultiset-observablemultisetwrapper-unmodifiableobservablemultisetwrapper) and [\#ObservableSetMultimap, ObservableSetMultimapWrapper, UnmodifiableObservableSetMultimapWrapper |ObservableSetMultimap]], as well as the related properties and bindings within [Beans.Binding](Common#beansbinding) and [Beans.Property](Common#beansproperty) to maintain and notify registered listeners.

#### ObservableListWrapperEx

`ObservableListWrapperEx` is an (internal) replacement class for the ObservableListWrapper returned by [javafx.collections.FXCollections](http://docs.oracle.com/javafx/2/api/javafx/collections/FXCollections.html) in its utility functions related to observable lists. It can be constructed using respective utility methods provided by [CollectionUtils](Common#collectionutils).

#### ListListenerHelperEx, SetListenerHelperEx, MapListenerHelperEx

The `ListListenerHelperEx`, `SetListenerHelperEx`, and `MapListenerHelperEx` are (internal) delegate classes that replace the respective delegate classes used internally by the JavaFX implementations provided for [javafx.collections.ObservableList](http://docs.oracle.com/javafx/2/api/javafx/collections/ObservableList.html), [javafx.collections.ObservableSet](http://docs.oracle.com/javafx/2/api/javafx/collections/ObservableSet.html), and [javafx.collections.ObservableMap](http://docs.oracle.com/javafx/2/api/javafx/collections/ObservableMap.html). They are used by the [ObservableListWrapperEx](Common#observablelistwrapperex) as well as the replacements provided by [Beans.Binding](Common#beansbinding) and [Beans.Property](Common#beansproperty) .

* * *

### [Dispose](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/dispose)

-   **package: org.eclipse.gef.common.dispose**

The [Dispose](Common#dispose) package provides an abstraction ([IDisposable](Common#idisposable)) for objects that need to be notified when being disposed.

#### IDisposable

An `IDisposable` needs to be disposed. While the `IDisposable` encapsulates the necessary steps that have to be performed when being disposed, the initiation of the disposal is left to its clients.

* * *

### [Reflect](https://github.com/eclipse/gef/blob/master/org.eclipse.gef.common/src/org/eclipse/gef/common/reflect)

-   **package: org.eclipse.gef.common.reflect**

The [Reflect](Common#reflect) package provides a utility class ([ReflectionUtils](Common#reflectionutils)) that offers convenience operations in the context of Java reflection.

#### Types

The `Types` utilities provide support for handling different TypeToken implementations.

#### ReflectionUtils

The `ReflectionUtils` utilities provide support for getting and setting values of private fields by means of Java reflection.
