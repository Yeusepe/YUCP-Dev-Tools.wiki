# Main Window Layout

## What is the Package Exporter Window?

The Package Exporter window is where you create and manage Unity package export profiles. It's your main workspace for configuring packages before exporting them.

## Window Overview

The window is divided into three main areas:

1. **Left Sidebar** - Shows all your export profiles. Use it to search, organize, and select profiles.
2. **Main Content Area** - Displays the selected profile's details and settings. This is where you configure your package.
3. **Bottom Bar** - Contains the Export button and shows export progress.

![alt](https://github.com/user-attachments/assets/a409f169-64a9-4b8b-8e9c-1a7c052c26cc)

## Opening the Window

To open the Package Exporter:

1. In Unity, go to **Tools > YUCP > Package Exporter**
2. The window opens and shows your profiles

## Window Layout

### Wide Window Mode

When the window is wide enough (default):
- The sidebar stays visible on the left
- The main content area fills the rest of the space
- Both areas are side-by-side for easy navigation

### Narrow Window Mode

When the window is narrow:
- The sidebar becomes a slide-out panel
- A toggle button (|||) appears in the top navigation
- Click the toggle or the dimmed area to open/close the sidebar

### Resizing the Sidebar

You can adjust how wide the sidebar is:

1. Move your mouse over the vertical divider between the sidebar and main area
2. The cursor changes to a resize icon
3. Click and drag left or right to make the sidebar wider or narrower
4. Your preferred width is saved automatically

**Tip**: Double-click the divider to reset to the default width.

### Resizing the Export Inspector

The Export Inspector section (in the Files tab) can be resized vertically:

1. Expand the Export Inspector section
2. Move your mouse over the bottom edge of the asset list
3. The cursor changes to a resize icon
4. Click and drag up or down to adjust the height
5. The height is saved for each profile

## Window Behavior

### Window Size

The window has a minimum size to ensure everything is usable:
- Minimum width: 800 pixels
- Minimum height: 700 pixels

### What Gets Remembered

The window remembers your preferences:
- Where you positioned the window
- The window size
- How wide you made the sidebar
- The height of the Export Inspector for each profile

These settings are saved automatically and restored when you reopen the window.

## Tips

- **Resize Quickly**: Double-click the divider between panes to reset sidebar width
- **Keyboard Navigation**: Press Tab to move between different UI elements
- **Docking**: You can dock this window with other Unity windows if you prefer
- **Multiple Windows**: You can open multiple Package Exporter windows if needed

## Troubleshooting

### Sidebar Won't Resize

**Problem**: The divider between sidebar and main area doesn't respond when you try to resize.

**Solution**:
- Make sure the window has focus (click on it)
- Try closing and reopening the window
- Ensure you're hovering directly over the divider line

### Sidebar Overlay Won't Close

**Problem**: In narrow mode, the sidebar overlay stays open and won't close.

**Solution**:
- Click the dimmed area behind the sidebar
- Click the sidebar toggle button (|||) in the top navigation
- Press Escape (if supported)

### Window Layout Resets

**Problem**: Your window position and size reset after restarting Unity.

**Solution**:
- This usually means Unity doesn't have permission to save settings
- Check that Unity can write to its settings folder
- Window position and size should save automatically
- Sidebar width is saved separately and should persist

# Sidebar

## What is the Sidebar?

The sidebar is the left panel of the Package Exporter window. It shows all your export profiles and helps you find, organize, and select the profile you want to work with.

## Where to Find It

The sidebar appears on the left side of the Package Exporter window. If the window is narrow, it becomes a slide-out panel that you can open and close.

![Sidebar Overview](https://github.com/user-attachments/assets/8cf5f5ed-3442-44e7-a135-700820376545)

## What You'll See

### Top Section: Search and Sort

**Sort Button**
- Located at the top-left
- Shows how profiles are currently sorted (Name, Version, Modified, etc.)
- Click it to change the sort order

**Sort Options:**
- Name (A-Z) - Alphabetical order
- Version - By package version number
- Modified Date - Most recently changed first
- Created Date - Oldest or newest first
- Custom Order - Drag profiles to arrange them yourself

**Search Field**
- Located at the top-right
- Type here to search for profiles by name
- Results update as you type
- You can also filter by tags or folders

**Search Features:**
- Type a profile name to find it quickly
- Add tags as filters to show only profiles with those tags
- Filter by folder organization
- Use Backspace to remove the last tag filter
- Press Escape to close the autocomplete dropdown

### Profile List

Each profile appears as a card showing:

- **Icon** - The package icon (or placeholder if none set)
- **Name** - The profile name
- **Tags** - Up to 2 tags shown, with "+N" if there are more
- **Version** - The package version number

**Selecting Profiles:**
- Click a profile to select it and see its details
- Hold Ctrl (Windows/Linux) or Cmd (Mac) and click to select multiple profiles
- Selected profiles are highlighted

### Bottom Section: Actions

**+ New Profile** - Creates a new export profile

**Clone** - Makes a copy of the selected profile(s)

**Delete** - Removes the selected profile(s) (asks for confirmation)

## How to Use It

### Finding a Profile

1. Click in the search field at the top
2. Type the profile name
3. The list filters as you type
4. Click the × button to clear the search

### Filtering by Tag

1. Type a tag name in the search field
2. Select it from the dropdown that appears
3. The tag appears as a colored chip
4. The profile list shows only profiles with that tag
5. Click × on the tag chip to remove the filter

### Filtering by Folder

1. Type "Folder: " followed by the folder name
2. Select it from the autocomplete
3. The list filters to show only profiles in that folder
4. Remove the filter by clicking × on the tag chip

### Sorting Profiles

1. Click the Sort button (⇅ icon) at the top-left
2. Choose how you want profiles sorted:
   - Name (A-Z)
   - Version
   - Modified Date
   - Created Date
   - Custom Order
3. The list updates immediately

### Creating a New Profile

1. Click the "+ New Profile" button at the bottom
2. Enter a name for your profile
3. The profile is created and selected automatically
4. Configure it in the main content area

### Cloning a Profile

1. Select the profile(s) you want to copy
2. Click the "Clone" button
3. New profile(s) are created with "- Copy" added to the name
4. The clone is automatically selected

### Deleting a Profile

1. Select the profile(s) you want to delete
2. Click the "Delete" button
3. Confirm the deletion in the dialog
4. The profile(s) are removed

### Marking a Profile as Favorite

1. Click the star icon on a profile
2. The star fills in to show it's favorited
3. Click again to unfavorite it
4. You can sort and filter by favorites

### Reordering Profiles

1. Click and hold on a profile
2. Drag it to a new position
3. Release to drop it
4. The new order is saved automatically

## Window Behavior

### Wide Window

When the window is wide:
- Sidebar is always visible
- Full width available for profiles
- All buttons and labels are visible

### Narrow Window

When the window is narrow:
- Sidebar becomes a slide-out panel
- Opens from the left when you click the toggle
- The main area dims when sidebar is open
- Click the dimmed area or toggle button to close it

## Tips

- **Quick Search**: Just start typing when the sidebar has focus - no need to click first
- **Tag Shortcuts**: Right-click tag chips to change colors or delete tags
- **Bulk Operations**: Select multiple profiles to perform actions on all of them at once
- **Keyboard Navigation**: Use arrow keys to move through the profile list
- **Organization**: Use folders to group related profiles together

## Troubleshooting

### Search Not Working

**Problem**: Typing in the search field doesn't filter profiles.

**Solution**:
- Make sure the sidebar has focus (click on it)
- Check if your filters are too restrictive
- Clear all tag filters and try searching again

### No Profiles Showing

**Problem**: The sidebar appears empty with no profiles.

**Solution**:
- Check if search filters are active - clear the search field
- Make sure you have profiles in your project
- Try closing and reopening the window

### Can't Select Multiple Profiles

**Problem**: Ctrl/Cmd+Click doesn't work to select multiple profiles.

**Solution**:
- Make sure you're holding Ctrl (Windows) or Cmd (Mac) before clicking
- Click directly on the profile card, not on tags or icons
- Ensure the window has focus

# Top Navigation Bar

## What is the Top Navigation Bar?

The Top Navigation Bar provides quick access to different sections of the profile details. It organizes features into logical groups and helps you navigate quickly to what you need.

## Where to Find It

The navigation bar appears at the top of the right pane (content area), above the profile details sections.

## Navigation Groups

The navigation bar is organized into three main groups:

### Setup Group

Contains basic configuration:
- **General** - Package identity and metadata
- **Options** - Export settings and versioning

### Content Group

Contains content-related sections:
- **Folders** - Export folder configuration
- **Files** - Export Inspector (asset discovery)
- **Dependencies** - Package dependencies

### System Group

Contains system-level features:
- **Security** - Package signing
- **Actions** - Quick actions (duplicate, delete, export)

![Top Navigation Bar](https://github.com/user-attachments/assets/57b40449-eb4e-4f20-9920-f585e7a6f339)

## What You'll See

### Navigation Tabs

Clickable tabs for each section:
- Click a tab to navigate to that section
- The active tab is highlighted
- The section scrolls into view when clicked

### Tools Button

A button with three dots (⋮) that opens a tools and options menu.

![Tools Button](https://github.com/user-attachments/assets/a26c3f2c-d86f-4242-9ef4-9e2f4af18194)
### Sidebar Toggle (Narrow Mode)

In narrow windows, a button with three lines (|||) appears to open/close the sidebar overlay.

![Narrow Top Bar](https://github.com/user-attachments/assets/1f45670b-09b5-4cc7-b9d9-93d3f2de3bc1)
## Window Behavior

### Wide Window

When the window is wide:
- All tabs are visible
- Groups expand horizontally
- No special behavior needed

### Narrow Window

When the window is narrow:
- Groups collapse to labels (e.g., "Setup", "Content", "System")
- Hover over a group to expand it and see tabs
- Only one group expands at a time
- The active tab's group stays expanded

## How to Use It

### Navigating to a Section

1. Click the desired tab in the navigation bar
2. The right pane scrolls to that section
3. The tab is highlighted to show it's active

### Using the Tools Menu

1. Click the Tools button (⋮ icon)
2. A menu opens with available options
3. Select an option from the menu

### Opening Sidebar (Narrow Mode)

1. Click the sidebar toggle button (|||)
2. The sidebar overlay slides in from the left
3. A backdrop appears behind it
4. Click the backdrop or toggle again to close

## Tips

- **Keyboard Navigation**: Press Tab to cycle through navigation tabs
- **Quick Access**: Most-used sections are in the Content group
- **Visual Feedback**: The active tab is clearly highlighted
- **Hover Preview**: In narrow mode, hover shows available tabs before clicking

## Troubleshooting

### Tabs Not Responding

**Problem**: Clicking tabs doesn't navigate to sections.

**Solution**:
- Make sure a profile is selected
- Try scrolling manually to the section
- Refresh the window if needed

### Navigation Bar Missing

**Problem**: The top navigation bar doesn't appear.

**Solution**:
- Check if the window is too narrow
- Make sure the right pane is visible
- Try resizing the window

# Banner Section

## What is the Banner?

The banner is a large image displayed at the top of your profile details. It gives your package a visual identity and makes it stand out. This, in the future, will be shown and included when the user imports a package.

## Where to Find It

The banner appears at the very top of the profile details, spanning the full width. It's the first thing you see when viewing a profile.

![Banner Section](https://github.com/user-attachments/assets/ab713fbf-b9bc-445e-abd6-0e0a08f6f647)

## What You'll See

- A large image area showing your banner (or a placeholder if you haven't set one)
- When you hover over the banner, a "Change" button appears
- The banner has a smooth parallax scrolling effect as you scroll down

## How to Use It

### Setting a Banner Image

1. Hover your mouse over the banner area
2. A "Change" button appears
3. Click the "Change" button
4. A file browser opens
5. Select an image file (PNG, JPG, or GIF)
6. The banner updates immediately

### Removing a Banner

1. Hover over the banner
2. Click "Change"
3. In the file browser, either cancel or select a placeholder image
4. The banner reverts to the default placeholder

## Image Recommendations

**Supported Formats:**
- PNG - Best for static images with transparency
- JPG - Good for photos

**Recommended Size:**
- Use images around 1200x400 pixels
- This aspect ratio works well for the banner area
- Larger images will be scaled down

**File Size:**
- Keep banner images under 2MB for best performance
- Animated GIFs can be larger but may impact performance

## Tips

- **Optimal Size**: 1200x400 pixels gives the best quality
- **File Size**: Keep images under 2MB for good performance
- **Animated GIFs**: Use sparingly - they can slow things down
- **Placeholder**: A default placeholder appears if no banner is set

## Troubleshooting

### Banner Not Showing

**Problem**: The banner area is blank or shows a placeholder.

**Solution**:
- Make sure you've assigned a banner image to the profile
- Check that the image file exists and is valid
- Try setting the banner again

### Banner Doesn't Fit Properly

**Problem**: Banner image looks stretched or doesn't fit well.

**Solution**:
- Use the recommended size (1200x400 pixels)
- Make sure your image has an appropriate aspect ratio
- The banner scales to fit the width automatically

### Change Button Not Appearing

**Problem**: Hovering doesn't show the "Change" button.

**Solution**:
- Hover directly over the banner image area
- Make sure your mouse is in the banner region
- The button appears after a short hover delay
- Try resizing the window

# Package Identity

## What is Package Identity?

The Package Identity section is where you define your package's basic information: name, version, description, author, tags, and links. This information appears in Unity's Package Manager when users install your package, so it's important to fill it out accurately.

## Where to Find It

The Package Identity section appears at the top of the profile details, right below the banner image. It's always visible and can't be collapsed because it contains essential information.

![Package Identity Section](https://github.com/user-attachments/assets/4d0ed438-52da-48b6-a2f9-f833839ee634)

## What You'll See

### Package Icon

- Shows your package icon (or a placeholder if you haven't set one)
- Hover over it to see a "Change" button
- Click to select a new icon image

### Package Name

- A text field for your package identifier

### Version

- A text field for your package version number
- Use semantic versioning format: `1.0.0` (major.minor.patch)
- This appears in Package Manager and helps users know which version they have

### Description

- A larger text area for describing your package
- Supports multiple lines
- This description appears in Unity's Package Manager
- Write clearly what your package does

### Author

- A text field for the package author(s)
- You can list multiple authors separated by commas
- This shows who created the package

### Tags

- An input field where you can add tags
- Tags help organize and filter your profiles
- Shows existing tags as you type
- Tags appear as colored chips
- Right-click tags to change colors or delete them

**Tag Features:**
- Preset tags like Production, Beta, Archived
- Create your own custom tags
- Each tag can have a custom color
- Tags can be used to filter profiles in the sidebar

### Product Links

- A section for adding links to your package
- Add links to your website, documentation, repository, etc.
- Each link has a type (Website, Documentation, Repository, etc.) and a URL
- In the future, this will be shown when the user imports

## How to Use It

### Setting Your Package Icon

1. Click on the icon area (or hover and click "Change")
2. A file browser opens
3. Select an image file (PNG recommended, 64x64 pixels or larger)
4. The icon updates immediately
5. Your icon appears in the sidebar and in Package Manager

### Setting Your Package Name

1. Click in the Package Name field
2. Enter your package identifier
3. The field updates automatically
4. Your profile name updates to match
5. This identifier is used in the package.json file

### Setting Your Version

1. Click in the Version field
2. Enter your version number (e.g., "1.0.0")
3. Follow semantic versioning:
   - First number = major version (big changes)
   - Second number = minor version (new features)
   - Third number = patch version (bug fixes)
4. The version appears in the summary bar and Package Manager

### Writing Your Description

1. Click in the Description field
2. Write a clear description of what your package does
3. You can use multiple lines
4. This description appears in Unity's Package Manager
5. Be specific and helpful - users read this to understand your package

### Adding Your Author Name

1. Click in the Author field
2. Enter your name or organization
3. For multiple authors, separate them with commas
4. Example: "John Doe, Jane Smith"

### Adding Tags

1. Click in the Tags field
2. Start typing a tag name
3. Select from the dropdown that appears, or create a new tag
4. The tag appears as a colored chip
5. Add more tags by typing and selecting
6. Use tags to organize and filter profiles in the sidebar

### Changing Tag Colors

1. Right-click on a tag chip
2. A menu appears with color options
3. Select a preset color, or click "+" for a custom color
4. Use the color picker to choose your custom color
5. The color is saved and used for that tag everywhere

### Adding Product Links

1. Click the "+ Add Link" button
2. A new link card appears
3. Select the link type from the dropdown (Website, Documentation, Repository, etc.)
4. Enter the URL in the URL field
5. Make sure to include http:// or https://
6. The link is saved and appears in your package metadata

### Removing Product Links

1. Find the link you want to remove
2. Click the × button on that link card
3. The link is removed from the list
4. Changes save automatically

## Tips

- **Package Name**: Use reverse domain notation to ensure uniqueness
- **Version**: Follow semantic versioning (major.minor.patch) for consistency
- **Description**: Write clearly - this is what users see first
- **Tags**: Use tags to organize profiles and make them easier to find
- **Tag Colors**: Color-code tags for visual organization
- **Product Links**: Add links to help users find documentation and support

## Troubleshooting

### Icon Not Showing

**Problem**: Your icon doesn't appear or shows a placeholder.

**Solution**:
- Make sure the image file exists
- Check that it's a supported format (PNG or JPG)
- Try reimporting the image in Unity
- Ensure the image file isn't corrupted

### Tags Not Saving

**Problem**: Tags disappear after you add them.

**Solution**:
- Make sure the profile is saved
- Check if the tag was created successfully
- Try clicking away from the tag field after adding a tag
- Verify you're not accidentally deleting them

### Links Not Working

**Problem**: Product links don't open correctly.

**Solution**:
- Make sure the URL format is correct
- Include the protocol (http:// or https://)
- Test the URL in a browser to make sure it works
- Check for typos in the URL
