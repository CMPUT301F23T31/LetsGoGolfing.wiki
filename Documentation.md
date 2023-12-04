## User Interface Mock-ups
- Tools Used: https://figma.com/

### Main Page
![UI or sth(16)](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/103848228/7e240dd5-9c26-467a-94c7-55f43d5a6152)
- The username button takes you to your user page where you can see info related to your account
- The search bar lets you search for any specific item
- The sort button will let a user sort the page by date, description, make, or estimated value by ascending or descending order. This button will also let the user the filter the the items by date, description or make.
- Each item on the page displays could display its image, estimated value, description, tags, and more.
- Short pressing on an item takes you to the page's Item Details page
- Long pressing on an item selects that item and lets you add tags or delete those selected items.
- Pressing on the "Edit/Pencil" icon of any item takes you to that item's Add/Edit item page (with the entries pre-filled).
- The total estimated value of all items is displayed at the bottom.
- Pressing on the "+" icon takes you to the Add/Edit item page (with the entries all empty.)
- Pressing on "Scan Item" opens that camera for the user the user to take a photo and be led to the Scan Item page.

### Scan Page
![UI or sth(17)](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/103848228/8c9fb15b-1d5b-4266-a6c2-1851852bd6ef)
- Retake Photo Button: Goes back to the camera screen to retake photo.
- Confirm Button: Takes user to Add/Edit item screen, with the description and serial number autofilled.
- Back Button: Takes user to the previous screen, in this case the main page screen with displays the list of items.

### View Item Details Page
![UI or sth(24)](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/103848228/5f1fdb8d-dc3e-47a9-9442-60d32060ab61)
- The Name, Description, Date, Model, Make, Value, Comment, Serial and Tags fields are not editable.
- View Photo button transitions to View Photo Page
- Edit Info button transitions to Add/Edit Item Page with corresponding Name, Description, Date, Model, Make, Value, Comment, Serial and Tags fields filled.
- Back button takes you to the previous page

### Add/Edit Item Page
![UI or sth(25)](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/103848228/466dfa6d-b076-4e38-a4d2-7cfa927ee95e)
- Back button transitions to previous page
- Add Photo button prompts user to open camera or photo gallery then transitions to Upload Photo from Camera Page or Upload Photo from Gallery Page respectively
- Confirm button saves changes made to all fields as well as photos added then transitions to Main Page
- Name, Description, Date, Model, Make, Value, Comment, Serial, Tags fields are editable
- Name, Description, Model, Make, Comment, Serial, Tags fields accept alphanumeric characters
- Value field accepts numbers
- Date field accepts dates from date picker

### Upload Photo from Camera Page 
![UI or sth(19)](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/103848228/d3e54b92-4052-434e-a34e-0f6a25afbb9f)

- Back Arrow: Brings user back to previous screen

- Retake Photo: Brings user back to camera to retake a photo for whatever reason they feel it necessary

- Add Another Photo: Allows user to add multiple photos to an item

- Confirm: Brings user to the View Photo Page

### Upload Photo from Gallery Page
![UI or sth(20)](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/103848228/257d61be-ce27-4acb-adb6-4cdb65c98812)

- Back Arrow: Brings user back to previous screen

- Photo Grid: Allows the user to scroll and select photos from their gallery that they would like to add to an item

- Confirm: Brings user to the View Photo Page

### View Photo Page
![UI or sth(21)](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/103848228/f9cddf0d-699e-45d9-9f51-c3aad009b5d8)
- Change Photo Button (middle left): User is given prompt to either take a photo through the camera app or select a photo from their gallery, depending on their selection, the next screen will be either a camera or their photo gallery.
- Delete Photo Button (middle right): Photo is removed from the item, and the user is taken back to the Item Detail page, where the item is under edit still, this time without that photo.
- Back Button (top left): Brings user back to the previous page, in this case the Item Detail page.

### Login Page
![UI or sth(22)](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/103848228/7b6ab253-00eb-4256-b01e-dee80bf78f86)
- Login Button (middle): Takes you to the Main Page, which displays the list of your items, along with all the Main Page elements (search, scan, edit, etc...).

### Profile Page
![UI or sth(23)](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/103848228/5d042b80-53c9-429e-ad4c-0ebfe59965b2) 
- Back Button (top left): brings user back to the previous screen (main page).

## Storyboard Sequences
- Tools Used: https://app.diagrams.net/
![LetsGoGolfing - Storyboard Sequence Diagram drawio(2)](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/103848228/e2cf139e-2c49-48c7-970b-42bd38105e4e)

## CRC Cards
- Tools Used: https://lucid.app/lucidchart/
![CMPUT 301 CRC Cards - LetsGoGolfing](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/121320853/0d83aa71-4a52-4991-93fb-7de488f7e487)



## Revised UI Mock Up before half-way point
- Tools used: Android Studio built in .xml layout editor

### Main Page
![Main](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/ba1f4898-7ed2-4fe9-956d-efdea68fb101)
- The top left button with the human icon takes you to the user profile page where you can see information about your profile
- The search bar at the top does nothing for now. (item search not implemented)
- The sort button at the top right does nothing for now. (category sort not implemented)
- Each item on the page displays could display its image, description and tags. (images are not attachable yet so only the placeholder will be visible)
- Selecting an item by clicking on it takes you to the Item Details page.
- The total estimated value of all items is displayed at the bottom.
- Pressing on the "+" icon takes you to the Add/Edit item page (with the entries all empty).
- Pressing on the camera icon does nothing for now.

### Item Details Page
![ItemDetail](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/ee2c2726-40ee-4abe-8b3c-fc9cb9cb524d)
- The Name, Description, Date, Model, Make, Value, Comment, Serial and Tags fields are not editable. The entries are prefilled with the corresponding item's fields.
- View photo button does nothing for now.
- Edit info button takes the user to Add/Edit item page (with the entries all prefilled with item info).
- The home button at the top left takes the user back to the main page

### Add/Edit Item Page
![ItemEdit](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/d5a62850-4709-4c0d-b5a0-31f7e7fbbfcd)
- If taken to this page from the add item option in main page, the fields are empty
- If taken to this page from the edit item option in a specific item's info view page, the fields are filled with that item's corresponding information
- Add photo button does nothing for now.
- Confirm button would add a brand-new item if done from add item option or save the changes to an item's info if done from edit item option. The user will then be navigated back to previous page accordingly
- The fields are editable, and any data sanitization would be done after confirmation.

### User Profile Page
![UserProfile](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/1cbf1b05-e90a-4dc8-af92-2c8a30c90a30)
- Home Button (top left): brings user back to the previous screen (main page).

### Login Page
![Login](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/83ea53ea-04c1-4aed-94ad-b8370ab855c7)
- Login Button (middle): Takes you to the Main Page, which displays the list of your items, along with all the Main Page elements.

## Revised Storyboard Sequences (Half-way point)
- Tools Used: https://app.diagrams.net/
![Fixed_StoryBoard_Halfway drawio](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/f8114c10-92db-48c0-aca2-7494c927945b)

## UML Class Diagram
- Tools Used: https://app.diagrams.net/
![ClassDiagramWithBG drawio](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/ded01ea5-f51c-460b-b1b4-a6cd0e026fa3)



### REVISED UI Mock Up for the final delivery of the project
- Tools used: Android Studio built in .xml layout editor

### Main Page
![main_page](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/3f4a05d3-3b09-4f92-bf24-48fe26e8d8db)
- The top left button with the human icon takes you to the user profile page where you can see information about your profile.
- The search bar at the top applies the selected filtering mode to the item list using the input keyword.
- The sort button next to the search bar allows you to select from a list of possible sorting categories (date, description, make, value, name and tags). The user can choose to whether sort in ascending or descending order. By default, when the main activity page is launched for the first time it sorts items by name in ascending order.
- The filter button at the top right allows the user to select from a list of possible filtering categories (name, description, tag, make, date). 
- Each item on the page displays could display its image, description and tags. If the item has no attached images, a placeholder image is displayed instead.
- Selecting an item by clicking on it takes the user to the Item Details page.
- The total estimated value of all items is displayed at the bottom.
- Pressing on the "+" icon takes the user to the Add Item page (with the entries all empty).
- Pressing on the camera icon turns on barcode scanning mode where it takes the user to the camera. After a photo is taken, it either takes the user to the Add Item page with details of the item prefilled in suitable fields using the information returned by a barcode lookup API, or it takes the user back to the Main Page if no barcodes are detected in the photo. 

### Login Page
![login_page](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/bd1e7617-e962-4cd0-aaed-008af8241591)
- Login Button (bottom right): If the username exists in the database, it takes the user to the Main page, which displays the list of your items, along with all the Main Page elements. If no such username exists, it displays a prompt asking the user to sign up first
- Sign Up (bottom left): If the username exists in the database, it displays a prompt asking the user to login since their profile has already been created before. If no such username exists, it creates a new user with the given username in the database and takes the user to the Main page of that newly created profile.

### User Profile Page
![profile_page](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/e2d404a6-15c8-481f-842f-77fe6b3e1ac8)
- The current user's total item count and estimated total value is displayed.
- Home Button (top left): brings user back to the previous screen (main page).

### Item Details Page
![item_details_page](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/fb78de49-223a-429c-a0e0-b3a3c3ddec9d)
- The Name, Description, Date, Model, Make, Value, Comment, Serial and Tags fields are not editable. The entries are prefilled with the selected item's fields.
- View photo button takes the user to Item Photos page where it displays the photos attached to the current item.
- Edit info button takes the user to Edit Item page (with the entries all prefilled with item info).
- The home button at the top left takes the user back to the main page

### Item Photos Page
![item_photos_page](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/7e076449-7994-495a-9242-5b67b8aae5b4)
- The photos attached to the corresponding item is displayed in a scrollable view.
- The Back Button at the top left takes you back to the View Details page for the same item.
- At the top right of each displayed photo is a small Delete Button. Selecting it would immediately remove the image from the item in the database and refresh the view to remove the deleted photo. 

### Add Item Page
![add_item_page](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/d905ea69-272e-414f-ad2e-177f7a61e7d2)
- If it was launched from the "+" button in Main Page, the fields are empty. If it was launched via barcode scanning mode, the fields are prefilled with the appropriate details collected from barcode lookup API.
- Add Tags Button would display a dialog where the user can either tag the item with existing tags in the database or add brand new tags.
- Add Photo Button will ask the user if they'd like to use photos taken from the camera or from the existing gallery. If camera mode is selected, it takes the user to the camera, and after a photo is taken, it is added to the current item and the user is taken back to the Add Item page. If gallery mode is selected, it takes the user to the device's local gallery, and after a photo is selected, it is added to the current item and the user is taken back to the Add Item page. 
- Cancel Button would discard the current item pending to be added and takes the user back to the Main Page
- Confirm Button would upload the current pending item and all its attached photos and tags to the database and takes the user back to the Main Page.

### Edit Item Page
![edit_items_page](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/b97484fa-7546-41cf-8a0c-84389fbc8354)
- All the fields are prefilled with the corresponding item's details.
- Add Tags Button would display a dialog where the user can either tag the item with existing tags in the database or add brand new tags.
- Add Photo Button will ask the user if they'd like to use photos taken from the camera or from the existing gallery. If camera mode is selected, it takes the user to the camera, and after a photo is taken, it is added to the current item and the user is taken back to the Add Item page. If gallery mode is selected, it takes the user to the device's local gallery, and after a photo is selected, it is added to the current item and the user is taken back to the Add Item page. 
- Cancel Button would discard the changes and takes the user back to the Main Page
- Confirm Button would update the item's details and all its newly attached photos and tags to the database and takes the user back to the Main Page.

## Revised Storyboard Sequences (Final)
- Tools Used: https://app.diagrams.net/
![FinalStoryboardSequenceDiagram drawio](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/818ea6fa-102a-4fa2-bb5f-a00d0f8a0dce)


## Updated UML Class Diagram
https://drive.google.com/file/d/1c7kn41_nWGT6HXv4dAK1hQgMxK2DBSq-/view?usp=sharing
![Updated ClassDiagram drawio](https://github.com/CMPUT301F23T31/LetsGoGolfing/assets/90399268/6e44e24b-6e81-4f2e-8331-c5e4a0e2cbbb)
