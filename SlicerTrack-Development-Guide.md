## Vocabulary

* `RAS`: Right, Anterior, Superior
* `DICOM`: Industry standard file format interface for storing medical image data sets
* `Mask`: An image that is only comprised of two values 1 and 0
* `Slice Offset`: Value of the bar at the top of the slice view
* `Image Registration`: Registration in this context is the ability to align the position and orientation of different images, models and other objects in 3D space
  * https://www.mathworks.com/discovery/image-registration.html
  * https://slicer.readthedocs.io/en/latest/user_guide/registration.html
* `MRML Scene`: Set of nodes that represent all the medical data loaded onto 3D Slicer and related information that is currently being worked with
  * The "scene" is manipulated through various modules/extensions

## Development Process

* Always squash and merge your PRs so that we have a clean git tree
* Add your PR description as the "optional extended description" when you squash merge
* Please name your branches with the format `name/fix` so that the branches are easier to identify
* We try not to exceed 100 characters of text per line of code
  * If exceeded we should try to indent and/or shorten our statement/comment

## Programming Hints

* Enable developer mode in 3D Slicer
  * This will provide the "Module Reload" feature that will allow you to view the effects of your changes easily
  * `Edit > Application Settings > Developer > Enable developer mode`
* Use `print()` to print node information
```
myNode = slicer.mrmlScene.AddNewNodeByClass('vtkMRMLLabelMapVolumeNode', "MyNode")
print(myNode)
vtkMRMLLabelMapVolumeNode (0x52c1030)
  ID: vtkMRMLLabelMapVolumeNode2
  ClassName: vtkMRMLLabelMapVolumeNode
  Name: MyNode
  Debug: false
  MTime: 233317
  Description: (none)
  SingletonTag: (none)
  HideFromEditors: false
  Selectable: true
  Selected: false
  UndoEnabled: false
  Node references:
    display [displayNodeRef]: (none)
    storage [storageNodeRef]: (none)
    transform [transformNodeRef]: (none)
  TransformNodeID: (none)
  Spacing: (1, 1, 1)
  Origin: (0, 0, 0)
  VoxelVectorType: undefined
  IJKToRASDirections:
    1 0 0
    0 1 0
    0 0 1
```
* Documentation for different classes may be found on different sites. For example:
  * `QObject -> QCoreApplication -> QGUIApplication -> QApplication -> qSlicerCoreApplication -> qSlicerApplication`
  * Documentation for the first 4 classes starting with `Q` will be found on the QT website while the last 2 classes starting with `q` can be found on the [Slicer classes index](https://apidocs.slicer.org/main/classes.html)
  * Some classes such as the [CTK widgets](https://commontk.org/index.php/Documentation/ImageGallery) have missing documentation pages that can be found using [Wayback Machine](https://archive.org/web/)
* Create any slicer/ctk/vtk class in Python with this technique:
  * `myObject = slicer.<class name> ` 
  * ex. `myObject = slicer.vtkMRMLNode`


## Parameter Node Overview

* https://slicer.readthedocs.io/en/latest/developer_guide/parameter_nodes/overview.html

## Observer MVC Architecture

![](https://i.imgur.com/xTtiHEs.png)

## 3D Slicer Event System and API

* Custom events can be created through
  * `vtkCommand::UserEvent + intShift`

## Miscellaneous Resources

* https://theaisummer.com/medical-image-coordinates