# Welcome to the pa2015-classdiagram wiki!
The Class Diagram Viewer is a PIDESCO plugin to display the Class Diagram of the currently selected Element in the Project Browser View.

The diagram is shown in one of two ways:

1. By selecting a class file on the project browser view. This will display the selected class's diagram as well as it's superclass and the interfaces the class implements.

2. By double-clicking a package in the project browser. If the selected package has child classes their diagrams will be displayed.



## Extending the plugin
This plugin is able to accept extensions. It can be extended by adding filters to the diagram being shown, or by allowing the user to run actions.

### The Filter Extension Point
In order the customise what kind of elements the plugin should render in the viewer, one must extend it by using it's Filter Extension point. The extension must implement the `ClassDiagramFilter` interface. 

Here is an example of a filter to only display public methods:
```java
import pt.iscde.classdiagram.extensibility.ClassDiagramFilter;
import pt.iscde.classdiagram.model.types.EChildElementType;
import pt.iscde.classdiagram.model.types.EModifierType;
import pt.iscde.classdiagram.model.types.ETopElementType;

public class ExtensionPointTestFilter implements ClassDiagramFilter {

	@Override
	public boolean acceptTopElement(ETopElementType type, String name, EModifierType visibility, Set<EModifierType> modifiers) {
		return true; //This will allow all kinds os Top Elements (E.g. Classes, Interfaces,...)
	}

	@Override
	public boolean acceptCildElement(EChildElementType type, String name, EModifierType visibility, Set<EModifierType> modifiers, String returnType) {
		return visibility.equals(EModifierType.PUBLIC);
	}

	// (The remaining methods declared in the interface...)
}
```

### The Action Extension Point

The action extension point allows for Action contributions to be added to the right click menu in the Class Diagram.
The extension must extend "ClassDiagramAction" class, and the the TopLevelElement will be at disposal for Actions to be performed on by overriding the "run" method.

Usage Example:

Printing Element name to Console:

```java
import pt.iscde.classdiagram.extensibility.ClassDiagramAction;

public class ClassDiagramActionTest extends ClassDiagramAction {

	@Override
	public void run() {
		if(selectedElement!=null){
			System.out.println(selectedElement.getName());
		}else{
			System.out.println("Nenhum elemento");
		}
	}

}
```


### The Layout Changer Extension Point

This extension point allows for Layout contributions to be added to the right click menu in the Class Diagram.
The extension must implement "ILayoutExtender" interface and a name (to be presented at the menu) must be provided.

Usage Example

```java

import org.eclipse.zest.layouts.LayoutStyles;
import org.eclipse.zest.layouts.algorithms.AbstractLayoutAlgorithm;
import org.eclipse.zest.layouts.algorithms.SpringLayoutAlgorithm;

import pt.iscde.classdiagram.extensibility.ILayoutExtender;

public class SpringsLayoutAlgorithm implements ILayoutExtender {

	@Override
	public AbstractLayoutAlgorithm getLayout() {
		// TODO Auto-generated method stub
		return new SpringLayoutAlgorithm(LayoutStyles.NO_LAYOUT_NODE_RESIZING);
	}

	@Override
	public String getLayoutName() {
		// TODO Auto-generated method stub
		return "Spring Layout";
	}

}

```
