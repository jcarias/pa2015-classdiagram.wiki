# Welcome to the pa2015-classdiagram wiki!
The Class Diagram Viewer is a PIDESCO plugin to display the Class Diagram of the currently selected Element in the Project Browser View.

The diagram are shown in one of two ways:

1. By selecting a class file on the project browser view. This will display the selected class's diagram as well as it's superclass and the interfaces the class implements.

2. By double-clicking a package in the project browser. If the selected package has child classes their diagrams will be displayed.


## Extending the plugin
This plugin is able to accept extensions. It can be extended by adding filters to the diagram being shown, or by allowing the user to run actions.

### The Filter Extension Point
In order the customize what kind of elements the plugin should render in the viewer, one must extend it by using it's Filter Extension point. The extension must implement the `ClassDiagramFilter` interface. 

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
Soon... :)