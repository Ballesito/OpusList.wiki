## Reviewing Alejo Benjamin code ‘OpusList’.

*Functionality: Test Cases (12-12) **10*-10


|Test Case #1|Clone|
|--------|-----------|
|Description|Build the project. Build the project. Clone the github repository to a local folder. Open the project in NetBeans.|
|Expected output|No problems.|
|Actual output|No problems.|
|Pass|*YES*/NO|

|Test Case #2|Read|
|--------|-----------|
|Description|Load the data from obres.json and show them in the UI. The JList is a JList<Obra>|
|Expected output|The data of every obra is shown in a line of the JList|
|Actual output|The data of every obra is shown in a line of the JList.|
|Pass|*YES*/NO|

|Test Case #3|Insert with image.|
|--------|-----------|
|Description|Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. Include an image for the user profile loaded from your local drive. Save the data to the obras.json.|
|Expected output|A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.|
|Actual output|A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.|
|Pass|*YES*/NO|

|Test Case #4|Insert without image.|
|--------|-----------|
|Description|Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. DO NOT Include an image for the user profile loaded from your local drive: Use the default image. Save the data to the obras.json.|
|Expected output|A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.|
|Actual output|A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.|
|Pass|*Yes*/No|

|Test Case #5|Launch Update dialog with double click.|
|--------|-----------|
|Description|In the main view, double click an item.|
|Expected output|The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.|
|Actual output|The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.|
|Pass|*Yes*/No|

|Test Case #6|Launch Update dialog from menu and search an item.|
|--------|-----------|
|Description|Launch Update dialog. Insert a valid registre number in the search TextField.|
|Expected output|The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.|
|Actual output|The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.|
|Pass|*Yes*/No|

|Test Case #7|Launch Update dialog from menu and search an item.|
|--------|-----------|
|Description|Launch Update dialog. Insert an invalid or non-existing registre number in the search TextField.|
|Expected output|An info message appears.|
|Actual output|Don’t shown info message, but the camps aren’t allowed to edit. When you put a valid registre, the camps shown the data of corresponding obra.|
|Pass|*Yes*/No|

|Test Case #8|Test Update.|
|--------|-----------|
|Description|From the Update dialog with valid data, modify any info. Click Update. Click Save.|
|Expected output|The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.|
|Actual output|The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.|
|Pass|*Yes*/No|

|Test Case #9|Test Delete.|
|--------|-----------|
|Description|Open the delete dialog. Select an Obra from the ComboBox. |
|Expected output|A ComboBox<Obra> shows all the obras.|
|Actual output|A ComboBox<Obra> shows all the obras.|
|Pass|*Yes*/No|

|Test Case #10|Test Delete button.|
|--------|-----------|
|Description|With a selected Obra, press Delete. Press Save.|
|Expected output|When delete is pressed the Delete dialog closes and returns to the main view. The JList in the main view updates and the deleted obra is not shown. The Obra is not present in the obras.json. If the obra has an associated profile image, the .jpg file is deleted.|
|Actual output|When delete is pressed the Delete dialog closes and returns to the main view. The JList in the main view updates and the deleted obra is not shown. The Obra is not present in the obras.json. If the obra has an associated profile image, the .jpg file is deleted.|
|Pass|*Yes*/No|

|Test Case #11|Make a few tests.|
|--------|-----------|
|Description|Make 2 insert, 2 update and don’t save.|
|Expected output|When makes the 2 insert and 2 updates, shown their corresponding data and images in main and exit without saving. When open program don’t have to show the 2 obras make it before.|
|Actual output|When makes the 2 insert and 2 updates, shown their corresponding data and images in main and exit without saving. When open program don’t have to show the 2 obras make it before|
|Pass|*Yes*/No|

|Test Case #12|Insert with a repeat register number.|
|--------|-----------|
|Description|Make an insert with a repeat register number.|
|Expected output|When add an obra with a repeat register number, an dialog error appears saying Register number must be unique or something like that.|
|Actual output|When add an obra with a repeat register number, an dialog error appears saying Register number must be unique or something like that.|
|Pass|*Yes*/No|

*Naming:8.5*-10

All perfect, but in MainForm.java, the button in jMenu1 “Open data folder” doesn't have a name like “btnOpenData” or something, it has the default name “jMenuItem1”.

*Don’t Repeat Yourself (DRY):6*-10

In MainFrame.java one method called “errorDialog” isn't used.

In InsertDialog.java, DeleteDialog.java and UpdateDialog.java are using practically the same code for images, if you create one .java with all the methods and later call this methods are better than now.


## Reviewing Joan Andreu code ‘OpusList’.

*Functionality: Test Cases (3-12) **2.5*-10

|Test Case #1|Clone and Build|
|--------|-----------|
|Description|Build the project. Clone the github repository to a local folder. Open the project in NetBeans. Clean and Build.|
|Expected output|BUILD SUCCESSFUL|
|Actual output|BUILD SUCCESSFUL|
|Pass|*YES*/NO|

|Test Case #2|Read|
|--------|-----------|
|Description|Load the data from obres.json and show them in the UI. The JList is a JList<Obra>|
|Expected output|The data of every obra is shown in a line of the JList.|
|Actual output|Throws InaccessibleObjectException and doesn't show the list of obras.|
|Pass|YES/*NO*|

|Test Case #3|Insert with image.|
|--------|-----------|
|Description|Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. Include an image for the user profile loaded from your local drive. Save the data to the obras.json.|
|Expected output|A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.|
|Actual output|Button Insert don't make anything and can't choose and image, so don't adds the new obra to the list and no updates the list.|
|Pass|YES/*NO*|

|Test Case #4|Insert without image.|
|--------|-----------|
|Description|Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. DO NOT Include an image for the user profile loaded from your local drive: Use the default image. Save the data to the obras.json.|
|Expected output|A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.|
|Actual output|Button Insert don't make anything and can't choose and image, so don't adds the new obra to the list and no updates the list.|
|Pass|Yes/*No*|

|Test Case #5|Launch Update dialog with double click.|
|--------|-----------|
|Description|In the main view, double click an item.|
|Expected output|The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre|
|Actual output|As it doesn't load the list of obras, can't do double click on any obra. But anyway, doesn't have double click implementation so it wouldn't go.|
|Pass|Yes/*No*|

|Test Case #6|Launch Update dialog from menu and search an item.|
|--------|-----------|
|Description|Launch Update dialog. Insert a valid registre number in the search TextField.|
|Expected output|The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.|
|Actual output|As it doesn't load the list of works, don't know what obras search, but anyway if you know any works and you want to search it, Update Dialog isn't finished.|
|Pass|*Yes*/No|

|Test Case #7|Launch Update dialog from menu and search an item.|
|--------|-----------|
|Description|Launch Update dialog. Insert an invalid or non-existing registre number in the search TextField.|
|Expected output|An info message appears.|
|Actual output|As it doesn't load the list of works, don't know what obras search, but anyway if you know any works and you want to search it, Update Dialog isn't finished.|
|Pass|Yes/*No*|

|Test Case #8|Test Update.|
|--------|-----------|
|Description|From the Update dialog with valid data, modify any info. Click Update. Click Save.|
|Expected output|The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.|
|Actual output|As it doesn't load the list of works, don't know what obras search, but anyway if you know any works and you want to search it, Update Dialog isn't finished.|
|Pass|Yes/*No*|

|Test Case #9|Test Delete.|
|--------|-----------|
|Description|Open the delete dialog. Select an Obra from the ComboBox. |
|Expected output|A ComboBox<Obra> shows all the obras.|
|Actual output|When wants delete an obra and put the button Delete for DeleteDialog appears, show an DeleteDialog isn't finished, so you can't delete any obra.|
|Pass|Yes/*No*|

|Test Case #10|Test Load Image .jpg.|
|--------|-----------|
|Description|Choose one image and load the image.|
|Expected output|The image appers in one label.|
|Actual output|The image appers in one label.|
|Pass|*Yes*/No|

|Test Case #11|Test Load Image with one image don't have .jpg.|
|--------|-----------|
|Description|Choose one image don't have .jpg and load the image.|
|Expected output|The image appers in one label.|
|Actual output|The image appers in one label.|
|Pass|*Yes*/No|

|Test Case #12|Test Save Button.|
|--------|-----------|
|Description|Save obras.|
|Expected output|The file saves with the obras you have.|
|Actual output|The save button doesn't nothing so can't save the file.|
|Pass|Yes/*No*|

*Naming:4*-10

Has a many variables with default names.

*Don’t Repeat Yourself (DRY):8*-10

Don't has too much code, but in MainForm.java has one method called "isImageInArrayList" don't used.