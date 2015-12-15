# Welcome to the pa2015-classdiagram wiki!
The Class Diagram Viewer is a PIDESCO plugin to display the Class Diagram of the currently selected Element in the Project Browser View.

## The Filter Extension Point
In order the customize what kind of elements the plugin should render in the viewer, one must extend it by using it's Filter Extension point. The extension must implement the `ClassDiagramFilter` interface. 

Here is an example of a filter to only display public methods:
```java
import pt.iscde.classdiagram.extensibility.ClassDiagramFilter;
import pt.iscde.classdiagram.model.types.EChildElementType;
import pt.iscde.classdiagram.model.types.EModifierType;
import pt.iscde.classdiagram.model.types.ETopElementType;

public class ExtensionPointTestFilter implements ClassDiagramFilter {

	private boolean active;

	@Override
	public boolean acceptTopElement(ETopElementType type, String name, EModifierType visibility, Set<EModifierType> modifiers) {
		return true; //This will allow all kinds os Top Elements (E.g. Classes, Interfaces,...)
	}

	@Override
	public boolean acceptCildElement(EChildElementType type, String name, EModifierType visibility, Set<EModifierType> modifiers, String returnType) {
		return modifiers.contains(EModifierType.CONSTRUCTOR);
	}

	@Override
	public boolean isActive() {
		return active;
	}
	
}
```

## The Action Extension Point
Soon... :)