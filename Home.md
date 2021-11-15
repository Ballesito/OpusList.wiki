## Reviewing Alejo Benjamin code ‘OpusList’.

*Functionality: Test Cases **10*-10


|Test Case #1|Clone|
|--------|-----------|
|Description|Build the project. Build the project. Clone the github repository to a local folder. Open the project in NetBeans.|
|Expected output|No problems.|
|Actual output|No problems.|
|Pass|*YES*/NO|

|Test Case #2|Read|
|--------|-----------|
|Description|Load the data from obres.json and show them in the UI. The JList is a JList<Obra>|
|Expected output|The data of every obra is shown in a line of the JList.|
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


## Reviewing Jorge Collado’s code ‘OpusList’.

*Functionality: Test Cases **8.5*-10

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
|Actual output|The data of every obra is readen and loaded into a JList. This process is done automatically when opening the main form.|
|Pass|*YES*/NO|

|Test Case #3|Insert with image.|
|--------|-----------|
|Description|Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. Include an image for the user profile loaded from your local drive. Save the data to the obras.json.|
|Expected output|A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.|
|Actual output|A new record is added to de JList of obras and added to the obras.json. The image is also created in AppData\Local\OpusList\images.|
|Pass|*YES*/NO|

|Test Case #4|Insert without image.|
|--------|-----------|
|Description|Insert a new record into the obres.json using the UI. Show the Insert Obra dialog. Introduce the required data. Insert the data in the internal memory structure. DO NOT Include an image for the user profile loaded from your local drive: Use the default image. Save the data to the obras.json.|
|Expected output|A new record is added to the obras.json. The new image file is created in the AppData\Local\OpusList\images folder.|
|Actual output|The new record is added to the JList of obras and in the obras.json file. The program detects if the user inserted a new image for the obra and if it’s not the case it sets a default image for the obra. The new image file is created in the AppData\Local\OpusList\images folder.|
|Pass|*Yes*/No|

|Test Case #5|Launch Update dialog with double click.|
|--------|-----------|
|Description|In the main view, double click an item.|
|Expected output|The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre|
|Actual output|The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.|
|Pass|*Yes*/No|

|Test Case #6|Launch Update dialog from menu and search an item.|
|--------|-----------|
|Description|Launch Update dialog. Insert a valid registre number in the search TextField.|
|Expected output|The Update dialog will show with the data of the corresponding obra. It will permit to edit everything but the registre.|
|Actual output|The update dialog appears and shows every field that can be modified or updated. It also shows an image from the obra to be modified.|
|Pass|*Yes*/No|

|Test Case #7|Launch Update dialog from menu and search an item.|
|--------|-----------|
|Description|Launch Update dialog. Insert an invalid or non-existing registre number in the search TextField.|
|Expected output|An info message appears.|
|Actual output|An info message appears.|
|Pass|*Yes*/No|

|Test Case #8|Test Update.|
|--------|-----------|
|Description|From the Update dialog with valid data, modify any info. Click Update. Click Save.|
|Expected output|The corresponding entry in the json file has been modified with the new data. If the image has been modified the corresponding image file must have been overwritten or deleted.|
|Actual output|The corresponding entry in the json file has been modified with the new data. If the image is not modified, the image keeps the original. If we modify the image, the image is not saved into de JSon, and doesn’t appears into the OpusList|
|Pass|Yes/*No*|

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
|Actual output|When delete is pressed the Delete dialog does not close. The JList in the main view updates and the deleted obra is not shown. The Obra is not present in the obras.json. The .jpg file is *not* deleted.|
|Pass|*Yes*/No|

|Test Case #11|Test updating and deleting an inserted obra.|
|--------|-----------|
|Description|Tried to see if by editing an inserted obra, an error shows up.|
|Expected output|When I update an obra inserted via insert menu, it’s expected to work properly, also when I delete it, the image is expected to be removed from appdata/local/OpusList/images.|
|Actual output|When we update an obra inserted via insert menu, it works properly, also works when I delete it. The image is not removed from appdata/local/OpusList/images.|
|Pass|*Yes*/No|

|Test Case #12|Insert new obras without any data|
|--------|-----------|
|Description|Tried to insert new obras without any data field inserted into the JSon file|
|Expected output|If at least you insert an id (registre) it should cause no problems when reading the json file again.|
|Actual output|Thanks to the fact that the registre field is auto-generated, you can insert a new obra without writing anything else. This does not endanger the json file reading process|
|Pass|*Yes*/No|

*Naming:8*-10

The developer chooses clear names for variables, classes, methods, etc.
Naming conventions of visual components.

*Don’t Repeat Yourself (DRY):10*-10