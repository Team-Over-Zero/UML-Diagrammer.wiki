TODO 
Finalize Design


## UI editor specification
### Shapes to draw
A. line
  Initially lines should be drawn straight between objects to begin with though a future feature may make them follow the x y axis with corners. 
  1. line type 
    1. solid
    2. dashed
  2. line tip
    1. nothing
    2. open arrow
    3. white triangle
    4. black triangle
    5. white diamond
    6. black diamond
  3. text locations
    1. ends
    2. center


B. for class diagrams
  1. class box
    1. text locations
      1. name at top
      2. attributes
      3. methods 


C. for use cases
  1. use case circle
    1. text for name
  2. system box container
    1. text for name
  3. actor stick-figure 
    1. text for name


D. for sequence diagrams
  1. class boxes
    1. text for name
  2. lifeline 
  3. boxes on lifeline
  4. sub-routine box 
    1. text for name


E. for state chart
  1. state box
    1 text for name

### Use Cases

| Add Line                                                               |
|------------------------------------------------------------------------|
| 1. The draw lines tool is selected                                     |
| 2. The user clicks on an object that can be connected with lines       |
| 3. The user clicks on a second object that can be connected with lines |
| 4. The system adds a line between the two objects                      |

| Delete Line                             |
|-----------------------------------------|
| 1. The system is in select mode         |
| 2. The user clicks on line              |
| 3. The user clicks on the delete button |
| 4. The system removes the line          |

| Edit a Line                                    |
|------------------------------------------------|
| 1. The system is in select mode                |
| 2. The user clicks on line                     |
| 3. The user makes a change to the line options |
| 4. The system updates the line                 |

| Add Shape                                                                  |
|----------------------------------------------------------------------------|
| 1. The user pressed the button to add a desired shape                      |
| 2. The user clicks on the diagram                                          |
| 3. The System adds a shape to the diagram in the location the user clicked |
| 4. The system returns to select mode                                       |

| Delete Shape                                            |
|---------------------------------------------------------|
| 1. The tool is in select mode                           |
| 2. The user clicks on shape                             |
| 3. The user clicks on the delete button                 |
| 4. The system removes the shape and all connected lines |


