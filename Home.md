Welcome to the AndroidCampground wiki!

# PROJECT OUTLINE

## Project Description:
The project's goal is to develop an Android app that allows users to create, manage and visualize saved campgrounds. Users can add information about the campground such as pictures, name, location, price, and description. The app will store this information locally on the user's device, and users will be able to select images for campgrounds from their device's photo gallery. The main view of the app will show a list of all the campgrounds that the user has created and allow users to expand the information and view the details of each campground.

## Problem Addressing:
Solve the need for campers’ lovers to organize and manage information about campgrounds they have visited or plan to visit.
Campers’ enthusiasts do not have an app where they can store campgrounds they want to visit or that they have already visited and want to recommend. This application provides a platform for creating, storing, and visualizing these campgrounds to improve their experience.

## Platform:
- Android Studio for app development.
- Local storage management for data persistence.
- Communication with the device's image gallery for image selection.

## Front-end Support:
- User interface (UI) development for creating campgrounds, visualizing campgrounds, and expanding information about them.
- Navigation components for switching between different screens and views.
- Implement UI elements for user input and image selection.
- Design layouts for the main campground list and detailed campground view.

## Back-end Support:
- Database management for storing campground data.
- Implementation of create and show operations for campgrounds.
- Integration with the device image manager for image selection and storage within the app.

## Functionality:
1. Campground Creation: Allow users to create a new campground with the following information:
   - Name
   - Location
   - Price
   - Description
   - Images (selected from the device gallery)

2. Campground Listing: Display a list of all campgrounds that the user has created.
   - Provide a thumbnail image, name, and location for each campground in the list.

3. Campground Details: When a campground in the list is selected, display detailed information about that campground, including all entered details and associated images.

Image Selection:
1. Implement a feature for users to select images for campgrounds from their device's image gallery.
2. Support image uploading and management.

## Design (Wireframes):
The app user interface will include the following screens:
1. Main screen with a list of campgrounds.
2. Campground creation screen with input fields for name, location, price, description, and image selection.
3. Campground detail screen with all campground information.

# Module 5 Advances:

The project has already been started and is still in progress, I have created three main activities based on the 3 wireframes I stated in the outlines, each activity has its own XML file which is for the UI of the activity.

The main screen lists all the campgrounds, for this, since I have not implemented campground creation yet, I created a hardcoded array in the code with objects of type campground which have a name, price, location, image, and description. This array for now has 4 campgrounds and are the ones displayed when the screen is accessed by the user for now which means this part of the project is working perfectly. Of course, this will change when the implementation for creating a campground is done then the array will be created and updated every time a new campground is created so the list is updated, and they are all displayed on the main screen. This main screen displays all the campgrounds and also their main information which is a picture of the campground, the price, and name to ease the process of campground identification by the user.

The second screen is the detail screen, this screen also has its own XML and activity class, the way this activity works is that every time the listener in the activity of the main screen detects a click in any of the list items (any campground) it will trigger this activity to show up, the screen replaces the main screen and the user is able to see the details of the campground along with the picture.

The third screen is the one I am working on right now, I created the XML, and it works totally fine, I need to add the functionality to the save button so that when it is clicked a verification of the data happens and the campground can be stored in the array of campgrounds of the application.

It is also important to mention that I managed to use the gallery of the device to allow the user to select the picture for the campground from the device and it works perfectly.

What is left? I need to finish the create campground screen and then work with the storage of the array of campgrounds in the device, and the app should be good to go.

You can find the project in my GitHub repository with all the commits I have done for the project.
