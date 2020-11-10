This plugin Creates a non-spatial table layer, which is used by the **valueMap_in_attributeTable.js** file javascript. This file allows displaying descriptions instead of labels for columns with ValueMap widget in the Attribute Table tool of Lizmap Web Client. By default, the Di default Attribute Table tool shows the label instead of the ValuMap and not the related description.
The table is automatically created and filled by the Plugin with all labels and descriptions from all columns with ValueMap widget. Moreover, the table is automatically named _**valuemap**_ and loaded in the QGIS Project. The valuemap table is made of three columns:
_fieldname_ --> stores the name of the field with ValueMap widget
_cod_ --> stores the label of the ValueMap
_description_ --> stores the description of the ValueMap

The _**valuemap**_ table is saved in the related QGIS project _**media**_. If this folder does not exist, it is automatically created.

The _**valuemap**_ table must be added as **layer WFS** in Lizmap Web Client (it is not necessary to show the table in the layer tree).

The plugin also compiles the **valueMap_in_attributeTable.js** file adding the list of layers names with ValueMap columns. The javascript file must be saved in the proper folder (media/js/nome_progetto). If it does not already exist, the file is automatically saved in the proper folder. If the folder does not exist, it is automatically created by the plugin.
