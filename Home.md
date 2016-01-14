# Welcome to the pa2015-classdiagram wiki!
The Class Diagram Viewer is a PIDESCO plugin to display the Class Diagram of the currently selected Element in the Project Browser View.

The diagram is shown in one of two ways:

1. By selecting a class file on the project browser view. This will display the selected class's diagram as well as it's superclass and the interfaces the class implements.

2. By double-clicking a package in the project browser. If the selected package has child classes their diagrams will be displayed.



## Extending the plugin
This plugin is able to accept extensions. It can be extended by adding filters to the diagram being shown, or by allowing the user to run actions.

### The Filter Extension Point
In order the customise what kind of elements the plugin should render in the viewer, one must extend it by using it's Filter Extension point. The extension must implement the `ClassDiagramFilterV2` interface. <br>

<p>**WARNING**: The first version is no longer supported. Please see the migration section in the link below!</p>

See more details [here](https://github.com/jcarias/pa2015-classdiagram/wiki/The-Filter-Extension-Point-2.0).

### The Action Extension Point

The action extension point allows for Action contributions to be added to the right click menu in the Class Diagram.
The extension must implement "ClassDiagramAction" interface, and the the TopLevelElement will be at disposal for Actions to be performed on by overriding the "run" method.

Usage Example:

Printing Element name to Console:

```java
public interface IClassDiagramAction {

	
	
	
	/**
	 * Executes an action defined in the implementing class over the selected element (if any).
	 * 
	 * @param selectedElement represents the selected element in the Class Diagram. It may be null.

	 * 
	 */
	public void run(TopLevelElement selectedElement);
	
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