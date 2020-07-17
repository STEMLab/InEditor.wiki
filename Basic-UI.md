<img src="https://user-images.githubusercontent.com/16831323/56896248-2e0a3300-6ac6-11e9-8967-74d28c7f5429.png" title="2_2_1_ui"/>
<br>



### Menubar
<table>
  <tr>
    <th></th>
    <th>menu title</th>
    <th>function</th>
  </tr>
  <tr>
    <td rowspan="6">PROJECT<br><img src="https://user-images.githubusercontent.com/16831323/56896672-58a8bb80-6ac7-11e9-9a9d-6092f305941f.png" title="2_2_2_project"/></td>
    <td>New</td>
    <td>Make new project on this window</td>
  </tr>
  <tr>
    <td>Load</td>
    <td>Load saved project(.bson)</td>
  </tr>
  <tr>
    <td>Save</td>
    <td>Save this project</td>
  </tr>
  <tr>
    <td>Save As...</td>
    <td>Save this project to different name</td>
  </tr>
  <tr>
    <td>Import</td>
    <td>Import IndoorGML file on new project</td>
  </tr>
  <tr>
    <td>Export</td>
    <td>Export this project to IndoorGML file</td>
  </tr>
  <tr>
  <td rowspan="3">SETTING<br><img src="https://user-images.githubusercontent.com/16831323/56897863-8f340580-6aca-11e9-9464-2a9541b8392c.png" title="2_2_3_setting"/></td>
    <td>Conditions</td>
    <td>Modify constant values used in projects</td>
  </tr>
  <tr>
    <td>Description</td>
    <td>Edit common description values for each object</td>
  </tr>
  <tr>
    <td>Code</td>
    <td>Edit code list</td>
  </tr>
</table>



### Toolbar
<table>
  <tr>
    <th>Action</th>
    <th>icon</th>
    <th>Action</th>
    <th>icon</th>
    <th>Action</th>
    <th>icon</th>
  </tr>
  <tr>
    <td>Add new floor</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898100-2e58fd00-6acb-11e9-85cb-e71fc52a62b8.png" title="2_2_4_flooricon" width="35px"/></td>
    <td>Add new cellspace</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898098-2dc06680-6acb-11e9-93bb-fbc12a89151a.png" title="2_2_5_cellicon" width="35px"/></td>
    <td>Add new hole in cellspace</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898103-2e58fd00-6acb-11e9-8a48-5624d18b93c9.png" title="2_2_6_holeicon" width="35px"/></td>
  </tr>
  <tr>
    <td>Add new cellspaceboundary</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898099-2dc06680-6acb-11e9-8a44-0c0f41d6798a.png" title="2_2_7_cellboundaryicon" width="35px"/></td>
    <td>Add new state</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898095-2dc06680-6acb-11e9-955a-015522139840.png" title="2_2_8_stateicon" width="35px"/></td>
    <td>Add new transition</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898097-2dc06680-6acb-11e9-9b2a-3832f61e6256.png" title="2_2_9_transitionicon" width="35px"/></td>
  </tr>
  <tr>
    <td>Add new interlayerConnection</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898105-2ef19380-6acb-11e9-95d7-9d1b4b0f3269.png" title="2_2_10_inetericon" width="35px"/></td>
    <td>Add new stair(transition between two different floor)</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898094-2d27d000-6acb-11e9-9145-306eb319ce33.png" title="2_2_11_stairicon" width="35px"/></td>
    <td>Add new cell with slant</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898090-2d27d000-6acb-11e9-95e1-1b1d61010532.png" title="2_2_12_slanticon" width="35px"/></td>
  </tr>
  <tr>
    <td>Add new two cells with slant</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898093-2d27d000-6acb-11e9-8605-1b3b0dba10f8.png" title="2_2_13_twoslanticon" width="35px"/></td>
    <td>Call viewer</td>
    <td><img src="https://user-images.githubusercontent.com/16831323/56898102-2e58fd00-6acb-11e9-92c7-fd43e11e8564.png" title="2_2_14_goviewericon" width="35px"/></td>
    <td></td>
    <td><img src="" title="" width="35px"/></td>
  </tr>
</table>



### Tree View
　It is composed of `By Floor` tab for classifying elements by floor and `By Class` tab for classifying by element type.

| By Floor | By Class |
|:--------:|:--------:|
|<img src="https://user-images.githubusercontent.com/16831323/56899234-e9829580-6acd-11e9-8720-3c9ec1571949.png" title="2_2_15_byfloor"/>|<img src="https://user-images.githubusercontent.com/16831323/56899235-e9829580-6acd-11e9-99f4-a3bbcac8a94e.png" title="2_2_16_byclass"/>|




### Property tabs
　View / modify the properties of the generated object.<br>
　Click on the object in the tree view or right click on the canvas element and click 'Edit Properties' in the context menu that is called.




### Workspace
　A space with a canvas to draw the object. One canvas is one floor<br><br>
