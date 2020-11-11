This plugin Creates a non-spatial table layer, which is used by the **valueMap_in_attributeTable.js** file javascript. This file allows displaying descriptions instead of codes for columns with Value Map widget in the Attribute Table tool of Lizmap Web Client. By default, the Attribute Table tool shows the code of the ValuMap and not the related description.
The table is automatically created and filled by the Plugin with all codes and descriptions from all columns with ValueMap widget. Moreover, the table is automatically named _**valuemap**_ and loaded in the QGIS Project. The valuemap table is made of four columns:
* _fieldname_ --> stores the name of the field with the ValueMap widget
* _cod_ --> stores the label of the ValueMap
* _description_ --> stores the description of the ValueMap
* _layer_ --> stores the related layer name

The _**valuemap**_ table is saved in the related QGIS project _**media**_ folder. If this folder does not exist, it is automatically created.

The _**valuemap**_ table must be added as **layer WFS** in Lizmap Web Client (it is not necessary to show the table in the layer tree).

The plugin also compiles the **valueMap_in_attributeTable.js** file adding the list of layers names with ValueMap columns. The javascript file must be saved in the proper folder (media/js/project_name). If it does not already exist, the file is automatically saved in the proper folder. If the folder does not exist, it is automatically created by the plugin.

The script **valueMap_in_attributeTable.js** only works for fields of type text with Lizmap 3.3. Numerical fields will be supported starting from Lizmap 3.4. At the moment, it is necessary to save the **attributeTable.js** file, that you can find in the plugin repository, in the _media/js/project_name_ folder. Saving this file in the proper folder, the valueMap_in_attributeTable.js also works with numerical fileds.
