#The Filter Extension Point 2.0

####Disclaimer:
**The first version of the filter is no longer supported in the plugin. Implementers must update to the new version A.S.A.P.!**

***

###Migrate to version 2.0
The list of steps needed to update to the new version:<br>

1. Change the Extension from *Filter* to *FilterV2*
2. Classes implementing `ClassDiagramFilter` must be changed to implement `ClassDiagramFilterV2`
3. The method implementations of `acceptTopElement` and `acceptCildElement` were not changed so they can be copied to the new implementation
4. All other methods were removed.

**NOTE: Old implementations depending on the removed methods will not work properly because no action will be taken regarding them.**

##Description
In order to customize what kind of elements the plugin should render in the viewer, one must extend it by using it's ***FilterV2*** Extension point.<br> 
The filters need to define which **TopElements** (Classes, Interfaces, Enums, etc.), can be displayed, and for those, which **ChildElements** (Attributes or Methods) will also by displayed.

##Implementation
To extend this you need to supply 3 things to the extension:

1. the **DiagramFilterImpl** (required): The class implementig the Interface `ClassDiagramFilterV2` defining which elements are to be filtered/rendered.
2.  the **filterText** (required): A String containing the filter's name. This text will be displayed in the context menu used in the class diagram.
3. the **filterShortDescription** (optional): A String containing a short description of the filter. This text will be used for the tooltip on the context menu.

###Interface `ClassDiagramFilterV2` Documentation
 This is the interface a filter must implement in order to allow/disallow the rendering of class diagram elements.
####Method `acceptTopElement`
If this method returns `true` the Top Element will be displayed.

```java
public boolean acceptTopElement(ETopElementType type, String name, EModifierType visibility, Set<EModifierType> modifiers)
```

| Parameter  | Type | Description |
| :-- |:--| :--|
| *type*| `ETopElementType`| The element type (`CLASS`, `INTERFACE`, `ENUM`, `SUPERCLASS`).|
| *name*| `String`| The element name.|
| *visibility*| `EModifierType`| The access control type (`PUBLIC`,`PRIVATE`, etc.)|
| *modifiers*| `Set<EModifierType>`| a set of top element's modifiers (e.g. `STATIC`, `FINAL`, etc.).|

####Method `acceptCildElement`
If this method returns `true` the child Element will be displayed. But only is it's top element will also be displayed.

```java
public boolean acceptCildElement(EChildElementType type, String name, EModifierType visibility, Set<EModifierType> modifiers, String returnType)
```

| Parameter  | Type | Description |
| :-- |:--| :--|
| *type*| `EChildElementType`| The element type (one of `Attribute` or `Method`).|
| *name*| `String`| The element name.|
| *visibility*| `EModifierType`| The access control type (`PUBLIC`,`PRIVATE`, etc.)|
| *modifiers*| `Set<EModifierType>`| a set of top element's modifiers (e.g. `STATIC`, `FINAL`, etc.).|
|*returnType*|`String`|the String with the return type.|

###Implementig the Interface `ClassDiagramFilterV2`
Here you can find an example of the implementation of the interface. 
```java
public class ExtensionPointTestFilter implements ClassDiagramFilterV2 {

	@Override
	public boolean acceptTopElement(ETopElementType type, String name, EModifierType visibility, Set<EModifierType> modifiers) {
		//This will display classes and super-classes
		return ETopElementType.CLASS.equals(type) || ETopElementType.SUPERCLASS.equals(type);
	}

	@Override
	public boolean acceptCildElement(EChildElementType type, String name, EModifierType visibility, Set<EModifierType> modifiers, String returnType) {
		//This will display public attributes and methods  
		return EModifierType.PUBLIC.equals(visibility);
	}
}
```

##Lifecycle
Once a filter is added to the class diagram nothing will happen immediately. To activate the filters two conditions are to be met:

1. The filter button (on the top-right corner of the diagram view) must be selected
2. The filter must be active (default behavior). To verify this, check if the filter is selected on the context menu of the view.

If both conditions were met, then you can now see the diagram being displayed using the constraints defined in the filter(s).

To deactivate your filter, you just have to deselect it in the context menu. If you want to disable all the filters at once, simply uncheck the filter button on the top-right corner of the view.

##Understanding How it Works
On the refresh phase of the diagram, before a top element is displayed, it's properties are sent against the filter's `acceptTopElement` method implementation. If it returns **true** the element will be displayed. If the element is to be displayed, then each of the element's child elements is tested against the `acceptCildElement` method implementation. If it returns **true** the child is included in the drawing.