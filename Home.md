# Welcome to the pa2015-classdiagram wiki!
The Class Diagram Viewer is a PIDESCO plugin to display the Class Diagram of the currently selected Element in the Project Browser View.

## The Filter Extension Point
In order the customize what kind of elements the plugin should render in the viewer, one must extend it by using it's Filter Extension point. The extension must extend the abstract class `ClassDiagramFilter`. 

Here is an example of a filter to only display public methods:
```java
public class ClassDiagramFilterExtensionTest implements ClassDiagramFilter {

	// (...)

	@Override
	public boolean acceptCildElement(EChildElementType type, String name, EModifierType visibility, Set<EModifierType> modifiers, String returnType) {

		return EChildElementType.Method.equals(type) && visibility.equals("PUBLIC");
	}

	// (...)
	
}
```

## The Action Extension Point
Soon... :)