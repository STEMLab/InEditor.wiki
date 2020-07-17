## Thick vs Thin Model
　Depending on whether the wall is thick, it can be classified into the Thick or Thin model. If the wall has a significant thickness, the Thick model can be used for it. And if it is a paper wall, then the Thin model can be used.

| | Thick | Thin |
|:--:|:--:|:--:|
| | <img src="https://user-images.githubusercontent.com/16831323/56934060-90dee700-6b25-11e9-8d80-b720e5b77c19.png" title="3_1_thick" height="200px"> | <img src="https://user-images.githubusercontent.com/16831323/56934061-90dee700-6b25-11e9-9d5a-b9aa43d2a27e.png" title="3_2_thin"  height="200px"> |
| door | Define as a CellSpace and define CellSapceBoundry on the side that touches another CellSpace.  | Define as a CellSpaceBoundary on the intersection of the different CellSpaces. |
| wall | Do not allocate space on the wall.<br>Or define as a CellSpace with no state. | The boundary of the CellSpace defined as the room serves as the wall. |
| InEditor | <img src="https://user-images.githubusercontent.com/16831323/56934206-2aa69400-6b26-11e9-8c2a-4210a67cb0b2.png" title="3_3_thick_editor" height="200px"> | <img src="https://user-images.githubusercontent.com/16831323/56934207-2b3f2a80-6b26-11e9-9516-8cff7bd81b16.png" title="3_4_thin_editor" height="200px"> |
| InViewer | <img src="https://user-images.githubusercontent.com/16831323/56934208-2b3f2a80-6b26-11e9-9b75-f5ad2dcfe4a2.png" title="3_5_thick_viewer" height="200px"> | <img src="https://user-images.githubusercontent.com/16831323/56934209-2b3f2a80-6b26-11e9-9e15-42873a8c5aa7.png" title="3_6_thin_viewer" height="200px"> |

<br>
<br>

## Escalators/Stairs/Elevators
### Staircase
<img src="https://user-images.githubusercontent.com/16831323/56934734-309d7480-6b28-11e9-885a-da10f7d97762.png" title="3_7_staircase1" width="60%"/><br>
　These three spaces are the area allocated for the vertical movement. Therefore, although the concrete form of each space is different, functionally all three spaces can be regarded as the same as the staircase.

* Abstract with IndoorGML representation
<img src="https://user-images.githubusercontent.com/16831323/56935068-c5ed3880-6b29-11e9-8b10-0033d6511e2b.png" title="3_8_staircase2" width="80%"/><br>

* Creating an IndoorGML file with InEditor

| Goal | InEditor | InViewer |
|:--:|:--:|:--:|
| <img src="https://user-images.githubusercontent.com/16831323/56935146-3b590900-6b2a-11e9-8179-4d6b8f5f4df2.png" title="3_9_staircase3" /> | <img src="https://user-images.githubusercontent.com/16831323/56935147-3bf19f80-6b2a-11e9-87dd-1582dd8ddd05.png" title="3_10_staircase4" /> | <img src="https://user-images.githubusercontent.com/16831323/56935148-3bf19f80-6b2a-11e9-9133-343e760309b1.png" title="3_11_staircase5" /> |

### Escalator and Stair
| _stair#1_ A single-storey stair | _stair#2_ Single-storey stair with available space | _stair#3_ A continuous stair |
| -- | -- | -- |
| <img src="https://user-images.githubusercontent.com/16831323/56936315-b245d000-6b31-11e9-90fe-dcf0bcb248f6.png" title="3_12_stair1" /><br>This stair consists of an upper and lower part.  The upper part is where the people pass and the lower part is not used. A stair like this can be defined as a cube shape CellSpace or can be defined only the upper part as a CellSpace with a slant. | <img src="https://user-images.githubusercontent.com/16831323/56936316-b2de6680-6b31-11e9-9cbd-999bc9204a30.png" title="3_13_stair2" /><br>In this case, people can move around the lower part of the stair different from stair#1. So two different CellSpace with slant should define for this space. | <img src="https://user-images.githubusercontent.com/16831323/56935408-c5ee3800-6b2b-11e9-80d8-c6e272047d16.png" title="3_14_stair3"/><br>This type can be found on escalators and stairs in multi-story buildings. This can be defined as a continuous paste of Stair# 2. |

* Abstract with IndoorGML representation

<img src="https://user-images.githubusercontent.com/16831323/56936109-73fbe100-6b30-11e9-82d8-cc8a05bc0aab.png" title="3_15_stair4" width="60%"/> 


* Creating an IndoorGML file with InEditor

| Type | Goal | InEditor | InViewer |
|:--:|:--:|:--:|:--:|
| _**Stair#1**_ | <img src="https://user-images.githubusercontent.com/16831323/56936465-870fb080-6b32-11e9-8bd0-291b41c25890.png" title="3_16_stair5" /> | <img src="https://user-images.githubusercontent.com/16831323/56936466-870fb080-6b32-11e9-8d93-145456db45b8.png" title="3_17_stair6" /> | <img src="https://user-images.githubusercontent.com/16831323/56936468-870fb080-6b32-11e9-8589-52ad3b53d4d0.png" title="3_18_stair7" /> |
| **_Stair#2_** | <img src="https://user-images.githubusercontent.com/16831323/56936567-0a310680-6b33-11e9-8376-e3e3c53f8d26.png" title="3_19_stair8" /> | <img src="https://user-images.githubusercontent.com/16831323/56936568-0ac99d00-6b33-11e9-9ba3-4ec232c53e65.png" title="3_20_stair9" /> | <img src="https://user-images.githubusercontent.com/16831323/56936569-0ac99d00-6b33-11e9-9a93-d3de9b8493f7.png" title="3_21_stair10" /> |
| _**Stair#3**_ | <img src="https://user-images.githubusercontent.com/16831323/56936539-de158580-6b32-11e9-9bdd-ff23cc0f1f9b.png" title="3_22_stair11" /> | <img src="https://user-images.githubusercontent.com/16831323/56936540-de158580-6b32-11e9-855a-a782726b2514.png" title="3_23_stair12" /> | <img src="https://user-images.githubusercontent.com/16831323/56936541-deae1c00-6b32-11e9-801f-314298093a22.png" title="3_24_stair13" /> |



## Multilayer
Multilayer can be used to express the characteristics of interior space more variously. In this part, we will look at how to express Hierarchical Structure, Fine Network, and POI using Multilayer.

### Hierarchical Structure
<img src="https://user-images.githubusercontent.com/16831323/56936684-b96ddd80-6b33-11e9-95fc-6bfeeeda340a.png" title="3_25_hierarchical1" width="60%"/><br>
　By separating the upper layer and the lower layer, it is possible to represent a larger range of structure representation in the upper layer and a more detailed structure belonging to the upper layer in the lower layer.
 
* example
   * These two layers need two different layer id
   * You must carefully assign LLC and URC value of each layer
   * Connect the layer using InterlayerConnection.
   * In this case, top expression is Contain(upper layer - lower layer) or Within(lower layer - lower layer.
<table>
  <tr>
    <td><b>step</b></td>
    <td><b>upper layer</b></td>
    <td><b>lower layer</b></td>
  </tr>
  <tr>
    <td>1</td>
    <td colspan="2"><img src="https://user-images.githubusercontent.com/16831323/56937141-19658380-6b36-11e9-8801-409b221a6f9e.png" title="3_26_hierarchical2" width="100%"/></td>
  </tr>
  <tr>
    <td>2</td>
    <td colspan="2"><img src="https://user-images.githubusercontent.com/16831323/56937142-19658380-6b36-11e9-90b8-f1c8a930fe95.png" title="3_27_hierarchical3" width="80%"/></td>
  </tr>
  <tr>
    <td>3</td>
    <td colspan="2"><img src="https://user-images.githubusercontent.com/16831323/56937143-19658380-6b36-11e9-805b-adb48b546d0b.png" title="3_28_hierarchical4"  width="100%"/></td>
  </tr>
</table>



### Fine Network 
<img src="https://user-images.githubusercontent.com/16831323/56937392-4c5c4700-6b37-11e9-9625-f322899c89b1.png" title="3_29_finenet1"  width="50%"/>

　Based on the above figure, to move from S1 to S6, you should go along S1→S6→S7. However, this seems inefficient. This network will be more efficient if add a few more states.

* example
   * Define a sublayer in a new floor as you did in the hierarchical structure, then connect the layer using InterlayerConnection.<br><img src="https://user-images.githubusercontent.com/16831323/56937731-48c9bf80-6b39-11e9-8179-7f61b4928836.png" title="3_30_finenet2"/>

### POI
* You can manage specific points of interest in the building, such as beacons, and sensor locations, as separate layers.
* example<br><img src="https://user-images.githubusercontent.com/16831323/56938379-854aea80-6b3c-11e9-9506-f6f2330c2d92.png" title="3_31_POI"/>




