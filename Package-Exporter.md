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

- **Quick Search**: Just start typing when the sidebar has focus, no need to click first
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
- Check if search filters are active, clear the search field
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
![Tools Details](https://github.com/user-attachments/assets/8325e88e-952e-4f88-ad9e-2cb025b599fb)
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
5. Be specific and helpful, users read this to understand your package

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
- **Description**: Write clearly this is what users see first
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

# Summary Section

## What is the Summary Section?

The Summary section shows you key information about your profile at a glance. It's a quick reference bar that displays important statistics without needing to expand any sections.

## Where to Find It

The summary bar appears directly below the Package Identity section. It's always visible and shows automatically when you select a profile.

![Summary Section](https://github.com/user-attachments/assets/601e7654-db09-4b32-9f89-626420b9ed83)

## What You'll See

The summary bar displays several statistics in a horizontal layout:

- **VER** - Your package version (e.g., "1.0.0")
- **BUNDLED** - Number of bundled profiles (only shown if you have bundled profiles)
- **DEPS** - Number of enabled dependencies (only shown if you have dependencies)
- **SIZE** - Total size of all included assets (e.g., "2.5 MB")
- **FOLDER** - Where packages will be exported (e.g., "Desktop")
- **LAST BUILD** - When the package was last exported, or "Never" if never exported

These are separated by vertical lines for easy reading.

## How to Use It

### Viewing Summary Information

1. Select a profile from the sidebar
2. The summary bar appears automatically below Package Identity
3. All relevant statistics display immediately
4. Statistics update automatically when you change profile settings

### Understanding the Statistics

- **Version**: Shows your current package version number
- **Bundled**: Shows how many profiles are combined in a composite profile
- **Dependencies**: Shows how many package dependencies are enabled
- **Size**: Shows the total size of all assets that will be included
- **Folder**: Shows where your exported packages will be saved
- **Last Build**: Shows when you last successfully exported this package

**Note**: Some statistics only appear when relevant. For example, "BUNDLED" only shows if you have bundled profiles configured.

## Tips

- **Quick Reference**: Use the summary bar to quickly check profile status
- **Size Estimation**: The size helps you estimate how long export will take
- **Last Build**: Check when you last exported to track your releases
- **Hidden Stats**: Some stats are hidden when not applicable to keep things clean

## Troubleshooting

### Size Shows Zero

**Problem**: Package size displays as 0 bytes.

**Solution**:
- Make sure you've scanned assets in the Export Inspector
- Check that assets are included (not excluded) in the Export Inspector
- Click the refresh button in Export Inspector to rescan

### Last Build Shows "Never"

**Problem**: The last build timestamp says "Never".

**Solution**:
- This is normal if you haven't exported the package yet
- Export the package once to update this timestamp
- It will then show the date and time of your last export

### Statistics Not Updating

**Problem**: Summary stats don't reflect recent changes.

**Solution**:
- Statistics update automatically, but if they seem stale:
- Try selecting the profile again
- Make sure the profile is saved
- Some changes require rescanning assets (like size)

# Validation Section

## What is the Validation Section?

The Validation section shows you whether your profile is ready to export. It displays errors (that block export), warnings (that don't block but might cause issues), and success messages. It helps you catch problems before exporting.

## Where to Find It

The Validation section appears below the Summary section in the profile details. It's always visible (can't be collapsed) so you can always see if there are any issues.

![Validation Section](https://github.com/user-attachments/assets/d6874ebb-1347-4d81-9c10-9d197d34bbd0)

## What You'll See

### Success Message

When everything is configured correctly, you'll see:
- A green success message: "Profile is valid and ready to export"
- This means you can export without any problems

### Error Message

If something is wrong, you'll see:
- A red error message explaining what's wrong
- Errors must be fixed before you can export
- The export button is disabled when there are errors

### Warning Messages

If there are potential issues (but not errors), you'll see:
- A yellow warning box
- Lists individual warnings with bullet points
- Warnings don't block export but may cause issues

## Common Validation Checks

The system checks for:

**Required Information:**
- Package name must be set
- Version must be set
- At least one export folder must be configured

**Data Validity:**
- Export folders must exist
- Dependencies must have valid package names
- Bundled profiles must exist and be valid

## Common Warnings

### Derived FBX Warnings

- **Missing Origin File**: A Derived FBX is missing its base FBX file
- **Origin Not Found**: The base FBX file doesn't exist at the specified path

### Dependency Warnings

- **Temp/Temporary Folders**: Dependencies containing "temp" or "temporary" (not recommended for distribution)
- **YUCP Dev Tools**: Dependencies containing "YUCP Dev tools" (not recommended for general distribution)

### Bundled Profile Warnings

- **Circular References**: Bundled profiles create circular dependencies
- **Missing Profiles**: Referenced bundled profiles don't exist

## How to Use It

### Checking Your Profile Status

1. Select a profile from the sidebar
2. Look at the Validation section below the Summary
3. Check the status:
   - **Green/Success**: Profile is valid, ready to export ✓
   - **Red/Error**: Profile has errors, must fix before export ✗
   - **Yellow/Warnings**: Profile is valid but has warnings ⚠

### Fixing Errors

1. Read the error message carefully
2. It tells you exactly what's wrong
3. Navigate to the relevant section using the top navigation tabs
4. Fix the issue
5. The validation updates automatically
6. When the error is fixed, you'll see the success message

### Addressing Warnings

1. Review the warnings listed
2. Decide if they need action:
   - Some warnings are just informational
   - Others indicate potential issues you should fix
3. Fix warnings if needed
4. Warnings don't block export, but fixing them prevents potential problems

## Tips

- **Auto-Validation**: Validation runs automatically when you change profile settings
- **Real-Time Updates**: Status updates immediately after you make changes
- **Error Details**: Error messages explain exactly what's wrong
- **Warning Context**: Warnings provide context about potential issues

## Troubleshooting

### Profile Shows as Invalid

**Problem**: Validation shows an error but your profile looks correct.

**Solution**:
- Read the error message carefully. It tells you what's wrong
- Check that all required fields are filled:
  - Package name
  - Version
  - At least one export folder
- Verify export folders exist
- Make sure version follows semantic versioning format (X.Y.Z)

### Warnings Keep Appearing

**Problem**: Warnings persist even after you think you've fixed them.

**Solution**:
- Some warnings are informational (like temp dependencies) and don't need fixing
- Check if the warning is actually a problem for your use case
- Warnings don't need to be fixed to export
- Review the warning context to understand if action is needed

### Validation Not Updating

**Problem**: Status doesn't change after you fix issues.

**Solution**:
- Validation updates automatically, but if it seems stuck:
- Try saving the profile explicitly
- Select the profile again to refresh
- Make sure your changes were actually saved

# Export Options

## What are Export Options?

Export Options control how your packages are exported. You can set where packages are saved, enable automatic versioning, include dependencies, and configure other export behavior.

## Where to Find It

The Export Options section appears in the profile details when you click the "Options" tab in the top navigation bar. It's collapsible to save space.

![Export Options Section](https://github.com/user-attachments/assets/0fb2976b-f39f-4c68-8dee-4a65f05f9332)

## What You'll See

### Include Dependencies

A checkbox that, when enabled, includes all dependency files directly in your exported package. This means users don't need to install dependencies separately.

### Recurse Folders

A checkbox that, when enabled, searches all subfolders when collecting assets. If disabled, only top-level assets are included.

### Generate package.json

A checkbox that creates a package.json file with dependency information. This is needed for VPM (VRChat Package Manager) compatibility.

### Auto-Increment Version

A checkbox that automatically increases your version number each time you export. When enabled, you can choose which number to increment.

### What to Bump (Increment Strategy)

A dropdown that appears when Auto-Increment Version is enabled. Choose which version number to increase:

- **Patch** - Increments the last number (1.0.0 → 1.0.1) - Use for bug fixes
- **Minor** - Increments the middle number (1.0.0 → 1.1.0) - Use for new features
- **Major** - Increments the first number (1.0.0 → 2.0.0) - Use for breaking changes

An explanation appears below showing what will happen with your current version.

### Custom Rule (Optional)

A field where you can assign a custom version rule if you need special version formatting. Leave empty to use standard semantic versioning.

### Output Path

A text field showing where exported packages will be saved. You can type a path or click "Browse" to select a folder.

## How to Use It

### Setting Where Packages Are Saved

1. Expand the Export Options section
2. Click the "Browse" button next to Output Path
3. Select the folder where you want packages saved
4. The path is saved and used for all exports
5. If left empty, packages save to your Desktop

### Enabling Automatic Versioning

1. Expand Export Options section
2. Check "Auto-Increment Version"
3. Select which number to increment from the dropdown:
   - **Patch** - For bug fixes (1.0.0 → 1.0.1)
   - **Minor** - For new features (1.0.0 → 1.1.0)
   - **Major** - For major changes (1.0.0 → 2.0.0)
4. Each time you export, the version increases automatically

### Including Dependencies in Package

1. Expand Export Options section
2. Check "Include Dependencies"
3. When you export, all dependency files are bundled into the package
4. Users don't need to install dependencies separately
5. This increases package size but simplifies installation

### Using Custom Version Rules

If you need special version formatting:

1. Create a Custom Version Rule asset (if you have one)
2. Expand Export Options section
3. Enable Auto-Increment Version
4. Assign your custom rule to the "Custom Rule" field
5. Your custom rule handles the version formatting

### Enabling Folder Recursion

1. Expand Export Options section
2. Check "Recurse Folders"
3. When collecting assets, all subfolders are searched
4. If unchecked, only top-level assets are included

### Generating package.json

1. Expand Export Options section
2. Check "Generate package.json"
3. A package.json file is created during export
4. This is required for VPM compatibility

## Tips

- **Version Strategy**: Use Patch for fixes, Minor for features, Major for breaking changes
- **Output Path**: Use relative paths for portability between different computers
- **Dependencies**: Including dependencies makes packages larger but easier to install
- **Recurse Folders**: Disable if you only want top-level assets from folders

## Troubleshooting

### Version Not Incrementing

**Problem**: Auto-increment is enabled but version doesn't change when exporting.

**Solution**:
- Make sure an increment strategy is selected (Patch, Minor, or Major)
- Verify your version format is valid (should be X.Y.Z like 1.0.0)
- Make sure the profile is saved before exporting

### Packages Export to Wrong Location

**Problem**: Packages save somewhere other than expected.

**Solution**:
- Check that the output path exists and you have write permissions
- Verify the path is correct (absolute or relative)
- If the path is invalid, packages default to your Desktop

### Dependencies Not Included

**Problem**: "Include Dependencies" is checked but dependencies aren't in the package.

**Solution**:
- Make sure dependencies are enabled in the Dependencies section
- Verify dependency files actually exist
- Try rescanning assets in the Export Inspector

# Custom Versioning

## What is Custom Versioning?

Custom versioning lets you control how version numbers are formatted and incremented when you export packages. By default, the exporter uses **semantic versioning** (e.g. 1.0.0 → 1.0.1). If your project uses a different format—such as Unity-style versions (2023.2.1f1), date-based versions (2024.11.04), or versions with a prefix (v1.0.0)—you can create a **Custom Version Rule** so the exporter bumps versions correctly.

## When to Use It

Use custom versioning when:

- Your version format is not standard major.minor.patch (e.g. 1.0.0).
- You use Unity-style versions (year.major.minor + letter, e.g. 2023.2.1f1).
- You use calendar or date-based versions.
- You use a prefix (e.g. v1.0.0) or suffixes (e.g. 1.0.0-rc1, 1.0.0-alpha.1).
- You use build numbers (e.g. BUILD0042) or other custom formats.

If you only use standard semantic versioning (1.0.0), you can leave the Custom Rule field empty.

## Where to Find It

- **In a profile**: Open a profile, go to the **Options** tab, expand **Export Options**, and use the **Custom Rule (Optional)** field. You need **Auto-Increment Version** enabled to use a custom rule.
- **In the Project**: Custom Version Rules are assets. Create them via **Assets → Create → YUCP → Custom Version Rule**, or from the **Create** button next to the Custom Rule field in Export Options.

## Creating a Custom Version Rule

### From the Package Exporter

1. Open your export profile and go to the **Options** tab.
2. Expand **Export Options** and enable **Auto-Increment Version**.
3. Click the **Create** button next to the Custom Rule field.
4. Choose a folder and name for the new rule asset.
5. The new rule is created and assigned to the profile. You can then configure it (see below).

### From the Project Window

1. In the Project window, right-click where you want the rule.
2. Choose **Create → YUCP → Custom Version Rule**.
3. Name the asset (e.g. MyVersionRule).
4. Assign it to a profile in Export Options if needed.

## Configuring a Custom Rule

Select the Custom Version Rule asset in the Project window to edit it in the Inspector.

### Basic Settings

- **Rule Name** – Internal identifier (lowercase, no spaces). Used when the exporter applies the rule.
- **Display Name** – Name shown in the UI.
- **Description** – What the rule does (e.g. “Unity-style version bump”).

### Pattern and Behavior

- **Regex Pattern** – A pattern that matches your version string. It must capture the parts that change (e.g. major, minor, patch). If you are not comfortable writing patterns, use or duplicate one of the built-in examples (see Examples folder in the package).
- **Rule Type** – How the version is incremented:
  - **Semver** – Standard major.minor.patch (e.g. 1.0.0 → 1.0.1).
  - **DottedTail** – Increment the last part of a dotted version (e.g. 1.2.9 → 1.2.10).
  - **WordNum** – Word plus number (e.g. BUILD042 → BUILD043).
  - **Build** – Four-part version: major.minor.patch.build.
  - **CalVer** – Date-based (year.month.day).
  - **Number** – Single number (e.g. 42 → 43, or 007 → 008 with padding).
  - **Custom** – For advanced, code-based rules (see Advanced below).
- **Supports Parts** – Whether the rule understands major/minor/patch (so Patch/Minor/Major buttons work).
- **Preserve Padding** – Keep leading zeros (e.g. 007 → 008).

### Testing

- **Example Input** – A sample version string (e.g. 2023.2.1f1).
- **Example Output** – What you expect after a bump (e.g. 2023.2.2f1).
- **Test Rule** – Runs the rule on the example input. Use this to verify before assigning to a profile.
- **Register Rule** – Registers the rule so the exporter can use it. Usually done automatically when you assign the rule to a profile.

## Built-in Rule Types (Plain Language)

| Type        | Use case                         | Example change        |
|------------|-----------------------------------|------------------------|
| **Semver** | Standard 1.0.0 style              | 1.0.0 → 1.0.1 (patch) |
| **DottedTail** | Last number in a dotted list   | 1.2.9 → 1.2.10        |
| **WordNum**   | Word + number                  | BUILD001 → BUILD002    |
| **Build**     | Four-part version              | 1.0.0.0 → 1.0.0.1     |
| **CalVer**    | Date-based (year.month.day)    | 2025.11.3 → 2025.11.4 |
| **Number**    | Single number                  | 42 → 43                |

Choosing the right type and pattern ensures the bump (patch/minor/major where supported) does what you expect.

## Example Use Cases (No Regex Required)

The Package Exporter includes example rule assets you can use or duplicate:

- **Unity-style** – Versions like 2023.2.1f1 (year.major.minor + letter).
- **Prefixed** – Versions like v1.0.0 (keeps the “v” when bumping).
- **Date-based** – Versions like 2024.11.04 (day increments).
- **Build number** – Versions like BUILD0042 (number with padding).
- **Release candidate** – Versions like 1.0.0-rc1 → 1.0.0-rc2.
- **Alpha** – Versions like 1.0.0-alpha.1 → 1.0.0-alpha.2.

To use an example: assign the example rule asset to **Custom Rule (Optional)** in Export Options. To adapt one: duplicate the asset, rename it, and adjust Rule Name, pattern, and Example Input/Output as needed.

## Using a Custom Rule in a Profile

1. Open the profile and go to the **Options** tab.
2. Expand **Export Options** and enable **Auto-Increment Version**.
3. In **Custom Rule (Optional)**, assign your Custom Version Rule asset (drag-and-drop or object picker).
4. Leave it empty to use standard semantic versioning.
5. Use the Patch / Minor / Major controls (when the rule supports them) to choose what to bump on export.

The summary under the version field shows how the next version will look with the current rule.

## Testing Your Rule

### In the Inspector

1. Select the Custom Version Rule asset.
2. Set **Example Input** to a real version string you use.
3. Set **Example Output** to what you expect after one bump.
4. Click **Test Rule**.
5. If the result matches your expectation, the rule is working for that example.

### In the Package Exporter

1. Assign the rule to a profile and enable Auto-Increment Version.
2. Use the Patch / Minor / Major buttons next to the Version field.
3. Check that the version in the profile updates as you expect.

## Bulk Editing

In the Bulk Editor you can set the **Custom Version Rule** for multiple profiles at once. Use it to apply the same rule to several profiles in one go.

## Tips

- Start from an example rule and change only what you need.
- Always set Example Input/Output and use **Test Rule** before relying on a new rule.
- Use a clear, unique **Rule Name** (lowercase, no spaces).
- If you use regex, test the pattern separately (e.g. on a regex tester) to ensure it matches your version strings.
- Custom rules are assets: you can share them with your team or reuse them across projects.

## Troubleshooting

### Rule not found or not applied

- Select the rule asset and click **Register Rule** in the Inspector.
- Ensure **Rule Name** has no spaces or special characters (use lowercase and underscores).
- Restart Unity if the rule still does not appear after registering.

### Wrong version after bump

- Check that **Regex Pattern** matches your version string and captures the right parts.
- Ensure **Rule Type** matches your format (e.g. Semver for 1.0.0, CalVer for dates).
- Verify **Example Input** and **Example Output** and run **Test Rule** again.

### Test Rule fails

- Compare the actual result with **Example Output**.
- If you use padding (e.g. 007), ensure **Preserve Padding** is set correctly.
- Confirm the rule type supports your version structure.

## Advanced: Code-Based Rules

For version logic that cannot be expressed with the built-in types and a pattern, you can use the **Custom** rule type and implement the behavior in code. That requires creating a script that extends the Custom Version Rule type. For details and examples, see the developer documentation (e.g. CUSTOM_VERSION_RULES.md in the package or your project’s docs).

# Folders Section

## What is the Folders Section?

The Folders section lets you choose which folders in your Unity project should be included when exporting the package. You can add multiple folders, and the exporter will collect all assets from those locations.

## Where to Find It

The Folders section appears in the profile details when you click the "Folders" tab in the top navigation bar. It's collapsible to save space.

![Folders Section](https://github.com/user-attachments/assets/9dc5ff06-81b6-4ca7-a187-0901aa942ff8)

## What You'll See

### Folder List

A list showing all folders you've added for export. Each folder shows:
- The full path to the folder
- A × button to remove it

### Add Folder Button

A "+ Add Folder" button that opens a folder picker.

### Warning Message

If no folders are added, you'll see a warning: "No folders added. Add folders to export."

## How to Use It

### Adding an Export Folder

1. Expand the Folders section
2. Click the "+ Add Folder" button
3. A folder browser opens
4. Navigate to the folder you want to include
5. Select the folder
6. It appears in the list
7. All assets from that folder will be included in the export

### Removing an Export Folder

1. Expand the Folders section
2. Find the folder you want to remove in the list
3. Click the × button on that folder
4. The folder is removed immediately
5. Assets from that folder won't be included in future exports

### Adding Multiple Folders

You can add as many folders as you need:

1. Click "+ Add Folder" to add the first folder
2. Click "+ Add Folder" again to add more
3. All folders' assets are combined in the export
4. Folders can be from different locations in your project

### Reordering Folders

You can change the order of folders:

1. Click and hold on a folder item
2. Drag it to a new position
3. Release to drop it
4. The new order is saved

## Folder Paths

### Supported Path Formats

- **Relative Paths**: `Assets/MyPackage/Scripts` - Recommended for portability
- **Absolute Paths**: Full system paths - Not recommended (breaks on other computers)
- **Package Paths**: `Packages/com.example.package` - For including package folders

### Path Validation

- Folders must exist in your project
- Paths are checked when you add them
- Invalid paths show error messages

## Tips

- **Multiple Folders**: Add multiple folders to combine assets from different locations
- **Nested Folders**: If "Recurse Folders" is enabled in Export Options, adding a parent folder includes all subfolders
- **Package Folders**: You can include folders from installed packages
- **Relative Paths**: Use relative paths so your profiles work on different computers

## Troubleshooting

### Folder Not Found Error

**Problem**: You get an error saying the folder doesn't exist.

**Solution**:
- Check that the folder path is correct
- Make sure the folder exists in your project
- Use Unity's folder picker (Browse button) to ensure you get the right path

### Assets Not Included

**Problem**: You added a folder but assets from it aren't in the export.

**Solution**:
- Check if "Recurse Folders" is enabled in Export Options (if using subfolders)
- Make sure assets aren't excluded in the Export Inspector
- Try rescanning assets after adding the folder

### Can't Remove Folder

**Problem**: The × button doesn't work to remove a folder.

**Solution**:
- Make sure the folder item is visible
- Try clicking directly on the × button
- Refresh the section if needed (collapse and expand)

# Bundled Profiles

## What are Bundled Profiles?

Bundled Profiles let you combine multiple export profiles into one package. You can either merge all assets into a single package, or export multiple packages at the same time. This is useful for creating composite packages or managing related packages together.

## Where to Find It

The Bundled Profiles section appears in the profile details when you have bundled profiles configured. It's accessible via the top navigation bar and is collapsible.

![Bundled Profiles Section](https://github.com/user-attachments/assets/4eef218a-2be5-4a14-9277-95546b5b0593)

## What You'll See

### Bundled Profiles List

A list showing all profiles you've bundled. Each profile shows:
- The profile name
- A × button to remove it

### Add Bundled Profile Button

A "+ Add Bundled Profile" button that opens a profile picker.

### Profile Picker

When you click "Add Bundled Profile", a picker appears showing:
- A search field to find profiles
- A list of all available profiles with checkboxes
- "Add" button to add selected profiles
- "Cancel" button to close without adding

### Export Mode Options

When you have bundled profiles, you can choose how to export them:
- **Bundle** - Combine all assets into one package
- **Side-by-Side** - Export each profile as a separate package simultaneously

## How to Use It

### Adding Bundled Profiles

1. Expand the Bundled Profiles section
2. Click "+ Add Bundled Profile"
3. A profile picker overlay appears
4. Optionally search for profiles using the search field
5. Check the profiles you want to bundle
6. Click "Add"
7. The profiles appear in your bundled profiles list
8. The picker closes

### Removing Bundled Profiles

1. Expand the Bundled Profiles section
2. Find the profile you want to remove
3. Click the × button on that profile card
4. The profile is removed from the bundle
5. Changes save automatically

### Choosing Export Mode

When you have bundled profiles, choose how to export them:

**Bundle Mode:**
- All assets from bundled profiles are merged into one package
- Use this when you want a single unified package
- Result: One package file containing everything

**Side-by-Side Mode:**
- Each bundled profile exports as a separate package
- All packages are created at the same time
- Use this when you want multiple related packages
- Result: Multiple package files, one per bundled profile

### Creating Composite Packages

Here's a common workflow:

1. Create a main profile for your complete package
2. Create separate profiles for different components (e.g., Scripts, Prefabs, Materials)
3. Add those component profiles as bundled profiles to your main profile
4. Configure the main profile's settings (name, version, etc.)
5. Export the main profile
6. All assets from bundled profiles are included in one package

## Bundle vs Side-by-Side

### Bundle Mode

**What it does**: Combines all assets from all bundled profiles into one package.

**When to use**: When you want a single unified package containing everything.

**Result**: One package file with all assets merged together.

### Side-by-Side Mode

**What it does**: Exports each bundled profile as its own separate package.

**When to use**: When you want to create multiple related packages at once.

**Result**: Multiple package files, one for each bundled profile.

## Tips

- **Organization**: Use bundled profiles to organize large packages into manageable pieces
- **Modularity**: Create reusable sub-profiles that you can combine in different ways
- **Efficiency**: Use side-by-side mode to export multiple packages at once
- **Dependencies**: Each bundled profile can have its own dependencies

## Troubleshooting

### Profile Not Available in Picker

**Problem**: A profile doesn't appear in the picker overlay.

**Solution**:
- Make sure the profile exists and is valid
- Check that the profile isn't already bundled
- The current profile is excluded from the picker (you can't bundle a profile with itself)

### Bundled Assets Not Included

**Problem**: Assets from bundled profiles aren't in the exported package.

**Solution**:
- Verify bundled profiles are properly added to the list
- Check that export mode is set correctly (Bundle vs Side-by-Side)
- Make sure bundled profiles have export folders configured
- Try rescanning assets in the Export Inspector

### Circular Reference Warning

**Problem**: You see a warning about circular bundled profile references.

**Solution**:
- Don't bundle profiles that bundle each other
- Check the dependencies between bundled profiles
- Resolve any circular references by reorganizing your profiles

# Export Inspector

## What is the Export Inspector?

The Export Inspector shows you all the assets that will be included in your package export. It's like a preview before you export - you can see every file and folder, decide what to include or exclude, and make sure you're exporting exactly what you want.

## Where to Find It

The Export Inspector appears in the profile details when you click the "Files" tab in the top navigation bar. It's collapsible and can be resized to give you more or less space to work with.

![Export Inspector Section](https://github.com/user-attachments/assets/47baece5-bff9-4f6b-8276-15d66e8f2bfd)

## What You'll See

### Section Header

- Shows "Export Inspector" with the number of assets found
- Click to expand or collapse the section
- A refresh button (⟳) lets you manually rescan assets

### Help Information

When you first open the Export Inspector, you'll see helpful text explaining:
- The Export Inspector shows all assets from your export folders
- You can scan to discover assets
- You can deselect unwanted items
- You can add folders to a permanent ignore list

### Asset Statistics

After scanning, you'll see a summary showing:
- Total number of files
- Total number of folders
- File size breakdown by type
- Distribution of different asset types

### Derived FBX Summary

If you have any Derived FBX assets configured, you'll see a message showing how many are marked for export.

### Filters Section

**Search Field**
- Type here to filter assets by name or path
- Results update as you type
- Case-insensitive search

**Clear Button**
- Click to clear your search filter

**Source Profile Filter** (for bundled profiles)
- If you're using bundled profiles, you can filter by which profile the assets came from
- Select "All" to see everything

**Filter Toggles**
- "Show Only Included" - Shows only assets that are checked (will be exported)
- "Show Only Excluded" - Shows only assets that are unchecked (won't be exported)
- "Show Only Derived" - Shows only Derived FBX assets

### Asset List

**List Header**
- Shows "Discovered Assets"
- "Include All" button - Checks all visible assets
- "Exclude All" button - Unchecks all visible assets

**Asset Tree**
Assets are shown in a tree structure, just like in Unity's Project window:

- **Folders** show with folder icons
  - Click the arrow (▸) to expand, (▾) to collapse
  - Shows how many assets are inside
  - Click the folder name to find it in Unity's Project window
  - "Edit" button appears if the folder has a .yucpignore file
  - "Ignore" button adds the folder to permanent ignore list

- **Files** show with file type icons
  - Checkbox to include/exclude from export
  - Click the file name to find it in Unity's Project window
  - Hover to see the full file path

### Permanent Ignore List

At the bottom, you'll see folders you've permanently ignored:
- These folders won't appear in future scans
- Click × to remove a folder from the ignore list
- "+ Add Folder to Ignore List" button lets you add more

## How to Use It

### Scanning for Assets

1. First, make sure you've added export folders in the Folders section
2. Click the "Files" tab to open the Export Inspector
3. The section expands and automatically scans for assets
4. Wait for the scan to complete
5. You'll see all discovered assets in a tree view

**To rescan manually:**
- Click the refresh button (⟳) in the section header
- This updates the asset list if you've added or removed files

### Filtering Assets

**By Name or Path:**
1. Type in the search field
2. The list filters as you type
3. Click "Clear" to remove the filter

**By Inclusion Status:**
- Check "Show Only Included" to see only assets that will be exported
- Check "Show Only Excluded" to see only assets that won't be exported
- Uncheck both to see everything

**By Type:**
- Check "Show Only Derived" to see only Derived FBX assets

**By Source Profile** (for bundled profiles):
- Use the dropdown to filter by which bundled profile the assets came from
- Select "All" to see everything

### Including or Excluding Assets

**Single Asset:**
1. Find the asset in the tree
2. Check the box to include it, or uncheck to exclude it
3. The change saves automatically

**Multiple Assets:**
1. Use filters to show only the assets you want to change
2. Click "Include All" to check all visible assets
3. Or click "Exclude All" to uncheck all visible assets
4. Only the currently visible/filtered assets are affected

### Navigating the Asset Tree

1. Click the arrow (▸) next to folders to expand them
2. Click the arrow (▾) to collapse folders
3. Click any folder or file name to find it in Unity's Project window
4. Scroll through the list if you have many assets

### Permanently Ignoring Folders

If there are folders you never want to export:

1. Find the folder in the asset tree
2. Click the "Ignore" button on that folder
3. The folder is added to the permanent ignore list
4. It and its contents won't appear in future scans

**To remove from ignore list:**
1. Find the folder in the "Permanent Ignore List" section
2. Click the × button
3. The folder will appear in scans again

### Editing .yucpignore Files

Some folders may have a .yucpignore file (like .gitignore):

1. Find the folder with the .yucpignore file
2. Click the "Edit" button on that folder
3. The file opens in your default text editor
4. Edit the ignore patterns
5. Save the file
6. Click the refresh button to rescan and apply changes

### Resizing the Inspector

You can make the asset list taller or shorter:

1. Expand the Export Inspector section
2. Move your mouse over the bottom edge of the asset list
3. The cursor changes to a resize icon
4. Click and drag up or down
5. Release to save the new height
6. The height is saved for each profile separately

## Tips

- **Auto-Scan**: The inspector automatically scans when you open it
- **Combine Filters**: Use multiple filters together for precise control
- **Bulk Changes**: Use filters + Include/Exclude All buttons for quick bulk changes
- **Ignore List**: Use the permanent ignore list for folders you never want to export
- **Tree Navigation**: Expand all to see everything, collapse to focus on specific areas

## Troubleshooting

### No Assets Appearing

**Problem**: The Export Inspector is empty with no assets showing.

**Solution**:
- Make sure you've added export folders in the Folders section
- Click the refresh button (⟳) to rescan
- Check if your filters are too restrictive - clear all filters
- Verify that your folders actually contain assets

### Scan Never Completes

**Problem**: The scan seems to hang and never finishes.

**Solution**:
- Check Unity's console for any error messages
- Make sure your folder paths are valid
- Try clicking the refresh button again
- Verify that Unity can access the folders

### Can't Resize the Inspector

**Problem**: You can't drag to resize the inspector height.

**Solution**:
- Make sure the Export Inspector section is expanded
- Hover directly over the bottom edge of the asset list
- Try clicking and dragging slowly
- Make sure the profile is saved

# Derived FBXs

Derived FBXs let you share **edits to a model** without shipping the original model file.

Instead of exporting and redistributing a full FBX, a Derived FBX package ships a **patch** (a “difference file”). When someone installs it, their computer combines:

* the **base FBX** they already have
* the **patch** from the package

…and locally rebuilds the edited result.

This is the same core idea behind **delta updates** and **data differencing**: store *changes* (“deltas”) rather than full copies. 

---

## For non-technical readers

Imagine you and a friend both own the **same LEGO set**.

You build a custom variant: different colors, a new wing, a small detail change.

### The “normal” way

You ship your friend your whole rebuilt LEGO model.

* Big box
* Lots of pieces they already own
* Expensive and slow

### The Derived FBX way

You ship your friend **only the build instructions for what changed**.

* “Remove these pieces here”
* “Swap these pieces here”
* “Add these pieces here”

Your friend uses **their own original set** plus your instructions to rebuild the custom version.

That’s what a Derived FBX is: **instructions + tiny new parts**, not the entire original set. 
### What you’re downloading

A Derived FBX download is **not** “the model”.

It’s closer to:

* a **set of edit instructions**
* plus **just the new bits** needed for your changes

It only becomes a full “edited FBX” when it’s applied to the base model that’s already on your computer.

### What you are *not* downloading

You are **not** downloading:

* the creator’s original base FBX
* a hidden copy of someone else’s asset
* a full duplicate of a paid model inside the package

### What happens when you install

When you install a Derived FBX package, the system:

* finds the base FBX in your project (the one you already own)
* checks it matches what the patch expects
* applies the patch to produce the edited result locally

This is exactly how binary patching tools are designed: they take an **old/base file** plus a **diff/patch file** to produce a **new file**.

### Why would you use this

**For users**

* Faster downloads
* Less duplicated storage
* Variants of the same base asset stay clean and organized

**For creators**

* Smaller packages
* Easier updates
* You can distribute edits without redistributing the base asset

If you don’t already have the base asset, a Derived FBX package **doesn’t magically give it to you**.

It’s instructions. Not the original.

---

## Key terms

**Base FBX**
The original model the user already has installed.

**Derived FBX patch**
A compact file that describes how to transform the base FBX into the edited version.

**Output FBX**
The rebuilt “edited model” that is created locally after patching.

**Metadata**
Info that helps the system locate the correct base asset and validate it before patching.

---

## What’s inside the package

A Derived FBX package typically contains:

* a **patch/delta file** (the “what changed” data)
* **metadata** that points to the expected base asset
* optional integrity data so mismatches fail loudly

A Derived FBX package does **not** contain:

* the full base FBX
* a raw, standalone copy of the edited FBX as a normal distributable model file

This aligns with how delta encoding is defined: differences (“deltas”) are stored instead of whole files when that’s more efficient.

---

## Why it’s safe

### “Can someone extract the original FBX from a Derived FBX package?”

No. It is impossible, because the package doesn’t include the base FBX in the first place.

A patch is designed to be applied like:

* **old/base file + patch file → new/edited file**

HDiffPatch (the patching system used here) explicitly models patching this way, and its tooling expects an **oldPath** plus a **diffFile** to produce an output.

You can’t “extract” a base model that simply isn’t inside the package.

### “Could the patch secretly contain the entire base model anyway?”

A delta patch can include **some literal data** (because changes need to be represented), but it’s not designed as “the base model hidden in a trench coat.”

More importantly: even if a patch contains a lot of *new* bytes, that’s still not the *base* asset. It reflects the edited result, not the original someone is trying to protect. Normally, *pieces of clothing and other assets made for the avatar contain more topological, skinning weight, and bone information than a Derived FBX.*

Delta systems are meant to avoid resending unchanged data; when differences are small, patches get very small. When differences are large, patches can get larger too—that’s normal.

### “If I already own the base, does this let me get the edited model?”

Yes. That’s the intended behavior.

Derived FBXs are not DRM. They’re a distribution method that avoids redistributing the base while still enabling legitimate owners to apply changes.

### Why “Reconstructing” the Original Is Impossible

1. **The package never contains the original**  
   By design, only the patch (and metadata) are exported. The base FBX stays in the author’s project and is not distributed.

2. **The patch alone is incomplete**  
   It only describes *deltas*. It’s like having a list of edits without the document. You can’t recover the original document from the edit list alone.

3. **The patch is one-way**  
   HDiff is built to go **base + patch → modified**. There is no supported “reverse” operation that goes **modified + patch → base**. Even if you had the modified FBX (which you don’t, in the package), the format doesn’t give you a way to undo the patch and get the original.

4. **You don’t even have the full modified FBX in the package**  
   The package stores the patch, not the complete derived model. So you neither have the base nor the full modified file to work from.

**Bottom line:** without the original (base) FBX, you cannot apply the patch, and you cannot reconstruct either the base or the full derived FBX from what’s in the package.

---

### Failsafes (How the System Enforces This)

The codebase adds several checks so that the base is required and that you can’t quietly use the wrong file:

#### 1. Base FBX is required

- **Export:** You must assign at least one base FBX. The UI shows an error if none is configured (`"REQUIRED: Add at least one base FBX"`).
- **Validation:** The exporter checks that the base exists before creating the patch (`PatchBuilder.CreateHdiffFile`).
- **Apply:** When applying the patch (e.g. in `DerivedFbxBuilder`), the base must be found via GUID. If the base is missing, patch application fails with clear errors.

So the workflow simply won’t run without a base.

#### 2. Base file hash (when using encrypted patches)

For the encrypted patch path, the system stores a **SHA256 hash** of the base FBX. When applying:

- It hashes the user’s base FBX.
- It compares that to the stored `baseHash`.
- If they don’t match, it **rejects** patch application (`DerivedFbxBuilder`: *"Base FBX hash mismatch"*).

So you can’t use a different file (e.g. another model) as “base” and still apply the patch. Only the exact same base file is accepted.

#### 3. Base file size (HDiff format)

The patch format stores **expected base size** (`oldSize`) and **resulting size** (`newSize`). The HDiff apply logic expects the base file to have that exact size. If the base is different (wrong file, different version, corrupted), the apply step can fail or produce invalid output. That’s another inherent check that the “right” base is used.

#### 4. Base must exist on disk

Before creating the patch and when applying it, the code checks that the base FBX file exists at the resolved path. If it’s missing (deleted, moved, not installed), the process stops with an error instead of silently continuing.

#### 5. No silent misuse

The apply step uses **HPatch** (from HDiffPatch). If the base is wrong or missing, you get explicit failures (e.g. file-not-found, hash mismatch, or apply errors) rather than silently creating a broken FBX. The failsafes are there to **prevent** applying patches without the correct original.

| Question | Answer |
|----------|--------|
| Can I get the original FBX from the derived FBX? | **No.** The “derived FBX” in the package is the patch, not a full model. |
| What *is* in the package? | The patch (`.hdiff` or encrypted variant) + metadata (base GUIDs, names, etc.). |
| Can I apply the patch without the base? | **No.** The patch is only a set of changes. You must have the base. |
| Can I “reverse” the patch to get the original? | **No.** The format is one-way (base + patch → modified). |
| What if I use a different FBX as base? | Hash check (when used) and size check prevent that; apply fails. |
| Does the package ever include the original? | **No.** By design, the original is never exported. |


---

## Technical deep dive (for people who want specifics)

### The core model: delta encoding + patching

Derived FBXs use the same fundamental mechanism as many update systems:

* compute a **diff** between old/base and new/modified
* distribute the diff
* **patch** reconstructs the new file from old + diff

This is standard “data differencing” / delta encoding: store differences instead of complete files.

### HDiffPatch: the patch engine

HDiffPatch is a diff/patch library and toolset for binary data.
Its patch workflow expects inputs in the form:

* **hpatchz … oldPath diffFile outNewPath**

That requirement is the important safety property: the patch is not a complete model file; it’s meant to be applied *to* a base file.

### What the patch contains (conceptually)

Most binary delta formats behave like a tiny “instruction language”:

* copy blocks from the old/base file
* insert literal bytes that are new or changed

This “copy from old + write literals” model is a common way delta systems achieve small patches. ([Wikipedia][1])

### What the patch does not contain

It does not contain the full old/base file unless someone deliberately and pointlessly made a “patch” that’s basically a full duplicate—which defeats the point of delta encoding.

---

## Extra safety in this implementation (encrypted patch payloads)

Beyond “base required for patching,” this system can also protect the patch payload itself using standard cryptographic building blocks:

* **AES** as the symmetric cipher standard
* **CBC mode** as a standardized block cipher mode of operation
* **HMAC** for integrity and authenticity checks
* **SHA-two family hashes** for secure digests used in validation

What this means in practice:

* the patch file can be **unreadable** without the correct key
* tampering can be **detectable** (authentication fails)

So there are two layers:

* **You can’t patch without the base** (by design of delta patching)
* **You can’t even decrypt/validate the patch payload without meeting the expected conditions** (implementation choice, using standard primitives)

---

## What Derived FBXs are not

To prevent misunderstandings:

* **Not a “compressed FBX”**
  It’s not a zip of the model. It’s a patch workflow.

* **Not an asset ripper**
  It doesn’t grant you a base asset you don’t already have.

* **Not DRM**
  It won’t stop a determined person from redistributing an output they already have access to (that’s a separate licensing problem).

---

## Practical expectations

### Patch size varies

If edits are small relative to the base, patches are usually tiny. If the model is heavily changed, the patch can grow, as delta encoding is most effective when differences are small.

### Base versions matter

If someone has a different version of the base asset than the patch expects, patching should fail or produce incorrect output, this is normal for all delta patch systems. 


## Accessing Derived FBX Settings

![Derived FBX Inspector](https://github.com/user-attachments/assets/4bf73361-05f0-4a9e-ae04-d8ca1e986359)

### Unity Inspector Integration

Derived FBX settings are configured in Unity's standard FBX Import Settings Inspector:

1. Select an FBX file in Project window
2. Inspector shows FBX import settings
3. Scroll to bottom to find **"YUCP Import Options"** section
4. Configure Derived FBX settings there


## FBX Inspector UI Elements

### YUCP Import Options Section

### Main Configuration Card

**Export as Derived FBX Toggle**
- **Purpose**: Enable/disable Derived FBX export for this asset
- **Behavior**: 
  - When enabled, shows configuration options
  - When disabled, asset exports normally

**Base FBX List**

Each base FBX is displayed with:

**Base FBX ObjectField**
- **Purpose**: Select base FBX asset
- **Behavior**: 
  - Drag and drop FBX asset
  - Or click to browse
  - Stores GUID reference

**Remove Button**
- **Purpose**: Remove base FBX from list

### Package Metadata Section

**Display Name Field**
- **Type**: TextField
- **Purpose**: User-friendly name for the patch
- **Default**: File name without extension
- **Help Text**: "The user-friendly name shown in the installer (e.g., 'Blue Shirt Variant')."

**Category Field**
- **Purpose**: Organize patches in installer
- **Help Text**: "Organizes patches in the installer (e.g., 'Clothes/Shirts')."

### Advanced Settings

**Reference Handling Section**

**Replace Original References Toggle**  
- **Type**: Toggle  
- **Purpose**: Automatically update references after patch generation  
- **Help Text**: “When enabled, Unity will update all scenes and prefabs to use THIS patch file instead of the Original FBX. Useful if you want to seamlessly swap the asset in your project.”  

<img width="833" height="57" alt="image" src="https://github.com/user-attachments/assets/d3483c19-429a-42e4-88f7-b844d93be427" />

---

**Restore Original FBX Section**

**Restore Original FBX (Guided) Button**  
- **Type**: Button  
- **Purpose**: Guided restore flow that lets you bring the original FBX back using a `.unitypackage`  
- **When to Use**: Use this only if you replaced the original FBX with the derived version and now want the original back in the project.  
- **What It Does (in order)**:  
  1) Fixes the derived FBX file ID (GUID)  
  2) Imports only the selected original FBX from the package  
  3) Sets the original FBX as the base  

<img width="944" height="74" alt="image" src="https://github.com/user-attachments/assets/4412a58a-587d-407d-9e1d-8996c733aefd" />

---

### Guided Restore Flow

**Step 1 — Choose the package**  
- Pick the `.unitypackage` that contains the original FBX you want to restore.  

<img width="427" height="582" alt="image" src="https://github.com/user-attachments/assets/28257e94-fea5-4013-b718-184b0a14fcc9" />

**Step 2 — Select the original FBX**  
- Choose the FBX inside the package that should become the base.  
- If the selected FBX would import over the derived FBX (same folder/name), the wizard warns you and you must pick a different FBX or move the derived FBX first.  

<img width="427" height="582" alt="image" src="https://github.com/user-attachments/assets/2d81c2c6-95bb-4149-a3a2-73a29ddb3cfe" />

**Step 3 — Confirm and restore**  
- The wizard shows exactly what will happen, then you click **Restore Original Now**.  
- Reminder: this changes asset IDs—make a backup first.  

<img width="427" height="582" alt="image" src="https://github.com/user-attachments/assets/8d12e762-aca9-4538-a764-d02d7c011206" />

## Export Inspector Integration

### Derived FBX Filter Toggle
![Derived FBX Filter Toggle](https://github.com/user-attachments/assets/d5d3c229-211a-49c2-bd56-08445886b0ed)
- **Type**: Toggle
- **Label**: "Show Only Derived"
- **Name**: `derived-fbx-section`
- **Location**: Export Inspector filters section
- **Purpose**: Filter asset list to show only Derived FBX assets

### Derived FBX Detection
![Export Inspector Integration](https://github.com/user-attachments/assets/dfecce32-d79f-48e9-b013-b2b3d527ac6b)
The system automatically detects Derived FBX assets by:
- Checking FBX import settings
- Reading configuration data
- Validating that base FBX exists

## User Workflows

### Setting Up a Derived FBX

1. **Prepare Base FBX**:
   - Ensure you have the original/base FBX file
   - Base FBX should be the unmodified version
   - Can be in your project or user's project

2. **Modify FBX**:
   - Make your modifications to the FBX
   - Save modified version
   - This becomes your Derived FBX

3. **Configure Derived FBX**:
   - Select modified FBX in Project window
   - Open Inspector
   - Scroll to "YUCP Import Options" section
   - Enable "Export as Derived FBX" toggle

4. **Add Base FBX**:
   - Click "Add Base FBX" button
   - Select base FBX asset in ObjectField
   - Can add multiple base FBXs (installer uses first compatible)
   - HEADS UP. **YOU NEED THE ORIGINAL FBX IN THE PROJECT.** If you replaced the original FBX with your edit, **USE THE FIX GUID BUTTON**

5. **Set Metadata**:
   - Optional: Enter Display Name (e.g., "Blue Shirt Variant")
   - Optional: Enter Category (e.g., "Clothes/Shirts")
   - Optional: Configure advanced settings

6. **Verify Configuration**:
   - Check Export Inspector shows Derived FBX
   - Verify base FBX is found
   - Test export to ensure it works

### Exporting Packages with Derived FBXs

1. Configure Derived FBX in Inspector (as above)
2. Add FBX to export profile's folders
6. Export profile as normal. Everything is automatic.

### Repairing File References

**When to Use**: After manually replacing the original FBX file.

1. Select Derived FBX in Project window
2. Open Inspector
3. Expand "Advanced Settings" foldout
4. Click "Repair File Identity (GUID)" button
5. Read confirmation dialog carefully
6. Click "Yes, Continue"
7. Wait for repair to complete
8. Follow next steps shown in completion dialog

**What Happens**:
- File gets new GUID
- All references updated to new GUID
- Original FBX can be reimported
- Materials and settings preserved

## Advanced Features

### Multiple Base FBXs (Kitbashing)

Multiple base FBXs let you use **several sources** for a single Derived FBX (a kitbashing setup). You add more than one “Base FBX” in the Inspector; the derived asset stays one modified model, but is tied to all of those bases.

**How it works**

- **One patch, one canonical base:** The binary diff is always built from a **single** base, aka. the **first** one you add (the “canonical” base). That same base is used when the patch is applied on install.
- **All bases required to install:** The patch is encrypted. The decryption key is split across **all** base FBXs. Each base contributes one “share” of the key. To install, the user must have **every** base you configured. If any base is missing, the key can’t be recovered, the patch can’t be decrypted, and installation fails.
- **Other bases = key holders:** Bases besides the canonical one are not used for the diff itself. They only participate in key splitting. So you’re not diffing against multiple bases; you’re **gating** the derived asset on ownership of multiple sources.

**Summary**

- **Purpose:** Kitbashing: multiple base assets as “sources” for one derived FBX.
- **Behavior:** Installer needs **all** configured bases (by GUID). It uses the first to resolve paths where needed; the canonical (first) base is used to apply the patch. All bases are required to decrypt the patch.
- **Use cases:** Require users to own several kits/bases before they can use the derived asset; distribute one kitbashed result that depends on multiple sources.

### Replace Original References

When enabled:

- **Behavior**: After patch generation, replaces the original FBX by updating all scene/prefab references
- **Use Case**: Seamlessly swap asset in your project
- **Warning**: Changes references permanently

## Advanced Details

### How Binary Patching Works (Technical)

Derived FBXs use binary patching technology:

1. **Base FBX**: The original, unmodified FBX file
2. **Derived FBX**: Your modified version of the FBX
3. **Binary Patch**: Computed differences between base and derived
4. **Package**: Contains only the patch file (small)
5. **Installation**: Patch applied to user's base asset to reconstruct derived version

The patching algorithm compares the two files byte-by-byte and stores only the differences, similar to how version control systems store file changes.

### Scanning and Detection

During asset scanning, the system:

1. **FBX Detection**: Identifies FBX files in your project
2. **Settings Check**: Reads Derived FBX configuration
3. **Validation**: Verifies Derived FBX is properly configured
4. **Base Validation**: Checks that base FBX exists
5. **Metadata Extraction**: Reads display name, category, and other metadata
6. **List Addition**: Adds to discovered assets list

### Base FBX Resolution

- **GUID Lookup**: Base FBX stored by GUID (unique identifier)
- **Path Resolution**: Converts GUID to actual file path
- **Existence Check**: Verifies base file exists in project
- **Fallback**: Shows warning if base not found

### Export Behavior

During export:

1. **Patch Calculation**: System computes differences between derived and base FBX
2. **Patch Creation**: Creates binary patch file containing only differences
3. **Metadata Inclusion**: Includes display name, category, and base GUIDs
4. **Package Structure**: Organizes patch file in package structure
5. **Installation Instructions**: Generates metadata for installer

### Package Structure

Exported packages contain:

- **Patch File**: Binary differences (the actual patch data)
- **Metadata**: Display name, category, base GUIDs
- **Installer Data**: Instructions for applying patch during installation

### Installation Behavior

When users install your package:

1. **Base Detection**: Installer searches for compatible base FBX in user's project
2. **Patch Application**: Applies binary patch to found base FBX
3. **Asset Creation**: Creates Derived FBX from patched base
4. **Reference Updates**: Updates scene/prefab references if configured
5. **Completion**: Derived FBX is ready to use

## Troubleshooting

### Base FBX Not Found

**Problem**: Warning "Derived FBX origin file not found"

**Solution**:
- Verify base FBX exists at specified path
- Check base FBX GUID is correct
- Ensure base FBX is in project
- Update base FBX reference if file moved

### Patch Generation Fails

**Problem**: Export fails when generating Derived FBX patch

**Solution**:
- Verify base FBX and derived FBX are compatible
- Check both files are valid FBX files
- Ensure base FBX exists and is accessible
- Check console for specific errors

### References Not Updating

**Problem**: "Replace Original References" enabled but references don't update

**Solution**:
- References update after patch generation
- Ensure patch generation completed successfully
- Check if scenes/prefabs are locked
- Try manually updating references

### GUID Repair Issues

**Problem**: GUID repair doesn't work or causes issues

**Solution**:
- Only use if you replaced file manually
- Ensure you have backups
- Follow completion dialog instructions
- Check console for errors during repair

# Exclusion Filters

## What are Exclusion Filters?

Exclusion Filters let you automatically exclude files and folders from export based on patterns. You can exclude files by name, path, or extension - useful for excluding temporary files, build artifacts, or other content you don't want in your package.

## Where to Find It

The Exclusion Filters section appears in the profile details. It's collapsible and can be accessed via the top navigation bar.

![Exclusion Filters Section](https://github.com/user-attachments/assets/70cc2615-d0b5-4a7e-8900-acac9764e254)

## What You'll See

### Pattern List

A list showing all your exclusion patterns. Each pattern shows:
- The pattern type (Name, Path, Extension, etc.)
- The pattern itself (what to match)
- A × button to remove it

### Add Pattern Button

A "+ Add Pattern" button to create new exclusion rules.

### Help Information

Explanatory text about how exclusion patterns work.

## How to Use It

### Adding an Exclusion Pattern

1. Expand the Exclusion Filters section
2. Click "+ Add Pattern"
3. A new pattern item appears
5. Enter the pattern in the input field (REGEX)
6. The pattern applies immediately
7. Matching files are excluded from export

### Removing an Exclusion Pattern

1. Expand the Exclusion Filters section
2. Find the pattern you want to remove
3. Click the × button on that pattern
4. The pattern is removed
5. Previously excluded files may now be included (if they pass other filters)

### Testing Patterns

1. Add an exclusion pattern
2. Expand the Export Inspector section
3. Check if matching files are excluded
4. Adjust the pattern if needed
5. Rescan assets to verify the changes

## Pattern Examples

Here are some common patterns you might use:

- **Extension**: `*.tmp` - Excludes all .tmp files
- **Name**: `*temp*` - Excludes files with "temp" in the name
- **Path**: `**/Build/**` - Excludes Build folders anywhere
- **Regex**: `.*\.(log|tmp)$` - Excludes .log and .tmp files (advanced)

## Pattern Tips

- **Wildcards**: Use * to match any characters, ? to match a single character
- **Path Patterns**: Use ** to match folders recursively
- **Test First**: Test patterns in Export Inspector before exporting
- **Common Patterns**: Consider excluding .meta files, .tmp files, Build folders

## Tips

- **Wildcards**: Use * for any characters, ? for single character
- **Path Patterns**: Use ** for recursive matching
- **Test First**: Test patterns in Export Inspector before export
- **Common Patterns**: Exclude .meta, .tmp, Build folders

## Troubleshooting

### Pattern Not Working

**Problem**: Your exclusion pattern doesn't exclude files.

**Solution**:
- Check that the pattern syntax is correct
- Make sure the pattern type matches what you're trying to do
- Rescan assets after adding the pattern
- Test the pattern in Export Inspector to see if it matches

### Too Many Exclusions

**Problem**: Your pattern excludes more files than you intended.

**Solution**:
- Make the pattern more specific
- Use path-based patterns instead of name-based ones
- Test the pattern before applying it
- Remove overly broad patterns

# Dependencies

## What are Dependencies?

Dependencies are **other Unity packages** your export needs (e.g. `com.vrchat.base`, `com.yucp.components`). You add them in the Dependencies tab and choose how to ship them:

- **Bundle**: Package files are included **inside** your exported .unitypackage. Users get them when they import—no extra install.
- **Dependency**: Package files are **not** included. The package is listed in generated `package.json`. When users import your .unitypackage, an **installer** runs and offers to install those **VPM** dependencies. If they click **Install**, they get installed automatically.

## Where to Find It

The Dependencies section is in the profile details when you open the **Dependencies** tab in the top navigation bar. The section is collapsible.

![Dependencies Section](https://github.com/user-attachments/assets/331dcb56-680e-4909-a48b-8055b1a5b2d5)

## What You'll See

### Help Information

Short explanations of the two modes:
- **Bundle**: Include the dependency’s files directly in your exported package
- **Dependency**: Add to package.json so the installer can install it when users import your package

### Important Warning

A blue info box says something like: *"Everything you select here will be asked for the user to install when importing the package, and will be installed automatically if they click 'Install'."*

That applies to **Dependency**-mode packages. For the installer to run, **Generate package.json** must be enabled in [Export Options](https://github.com/Yeusepe/YUCP-Dev-Tools/wiki/Package-Exporter#export-options).

### Search and Filters

- **Search**: Filter by package or display name
- **Clear**: Reset search
- **Enabled Only**: Show only enabled dependencies
- **VPM Only**: Show only VPM (VRChat Package Manager) dependencies

### Dependency List

Each dependency is a card with:
- **Enable** toggle
- **Package name** (and [VPM] if it’s a VPM package)
- **×** to remove it
- **Configuration** when enabled (version, export mode, VPM settings, etc.)

### Action Buttons

- **Select All**: Enable all
- **Deselect All**: Disable all
- **Add dependency manually**: Add a new entry
- **Auto-Detect Used**: Scan export folders (prefabs, scenes) and add packages you use

## Dependency Modes

### Bundle Mode

**What it does**: Puts the dependency’s files (from `Packages/<packageName>/`) into your .unitypackage. They are extracted into the user’s `Packages/` folder when they import.

**When to use**:
- You can redistribute the dependency
- It’s small enough that your package size is OK
- You need it to always be present

**Result**: Users get the dependency with your package. No extra install step.

### Dependency Mode

**What it does**: Does **not** include the dependency’s files. Adds it to the generated `package.json` (`dependencies` or `vpmDependencies`). The Exporter injects an **installer** into the .unitypackage. When users import, the installer runs and, for **VPM** dependencies, shows a dialog: *"This package requires… Would you like to install them now?"* **Install** → installs via VPM; **Cancel** → skips.

**When to use**:
- Large packages, or you can’t redistribute
- Package is available via VPM (or Unity registry)

**Result**: Users are **prompted** to install when they import. If they click **Install**, dependencies are installed automatically.

### How automatic installation works (Dependency mode)

1. You enable **Generate package.json** in Export Options and add **Dependency**-mode packages (e.g. VPM) in the Dependencies tab.
2. On export, the Exporter generates `package.json` (with those dependencies) and injects it plus an **installer** script into the .unitypackage.
3. User imports the .unitypackage → Unity extracts everything (your assets, installer, etc.).
4. On next Editor load, the **installer** runs, finds the embedded package.json, and checks which **VPM** dependencies are missing.
5. If any are missing, it shows **one** dialog listing them and **Install** / **Cancel**.
6. **Install** → installer adds them via VPM, then cleans up. **Cancel** → no install, cleanup only.

Without **Generate package.json**, no package.json or installer payload is added, so there is **no** automatic installation of Dependency-mode packages. Bundle-mode packages are still included as before.

## How to Use It

### Adding a Dependency Manually

1. Open the Dependencies tab and expand the section.
2. Click **Add dependency manually**.
3. Fill in:
   - **Package Name** (required), e.g. `com.example.package`
   - **Version** (required), e.g. `1.0.0`
   - **Display Name** (optional)
   - **Export Mode**: Bundle or Dependency
4. Enable the dependency (toggle on).
5. Changes are saved with the profile.

### Auto-Detecting Dependencies

1. Add **export folders** first.
2. Open Dependencies and click **Auto-Detect Used**.
3. The tool scans prefabs/scenes in those folders for used packages.
4. Discovered packages are added automatically; review and set export mode, version, etc.

### Configuring VPM Dependencies

1. Add or select the dependency.
2. Enable **VPM Package**.
3. The tool tries to resolve a VPM repository URL.
4. If needed, set a **Custom VPM Index URL**.
5. Ensure the resolved URL looks correct (no “VPM Missing URL” warning).

### Enabling or Disabling Dependencies

- **Single**: Use the Enable toggle on the dependency card.
- **All**: **Select All** or **Deselect All**. Filters (e.g. Enabled Only, VPM Only) apply.

### Removing Dependencies

Click the **×** on the dependency card. It’s removed from the list; the profile saves automatically.

## Understanding Warnings

**Temp/Temporary** (yellow):
- Shown for names containing “temp” or “temporary”.
- Usually project-specific; often better not to distribute.

**YUCP Dev Tools** (yellow):
- Shown for YUCP Dev Tools packages.
- Aimed at creators; often not for end-user distribution.

**VPM Missing URL** (red):
- No VPM download URL could be resolved.
- The dependency is **skipped** when generating package.json.
- Fix package name or set a **Custom VPM Index URL**.

## Tips

- Use **Auto-Detect Used** first, then adjust.
- Pay attention to warnings; they often indicate broken or unintended config.
- For VPM packages, confirm the resolved URL is correct.
- **Bundle** for small / redistributable deps; **Dependency** for large or non-redistributable ones.
- Use **Generate package.json** when you use Dependency mode and want the installer to offer automatic install.

## Troubleshooting

### Auto-Detect Not Finding Dependencies

**Problem**: Auto-Detect adds nothing.

**Solution**:
- Add **export folders** first.
- Ensure those assets (prefabs/scenes) actually use the packages.
- Confirm the packages exist under `Packages/` in your project.
- If needed, add dependencies manually.

### VPM Dependency Not Resolving

**Problem**: “No download URL found” or red VPM warning.

**Solution**:
- Check the package exists in VPM repos you use.
- Verify **Package Name** (e.g. `com.vrchat.base`).
- Try a **Custom VPM Index URL** if it’s in a custom repo.
- Ensure the package is available (e.g. public or you have access).

### Dependency Not In Export

**Problem**: A dependency doesn’t appear in the exported package.

**Solution**:
- Ensure it’s **enabled** (toggle on).
- **Bundle** mode: files are included in the .unitypackage; the package must exist under `Packages/<packageName>/` in your project.
- **Dependency** mode: it’s written to package.json. Enable **Generate package.json** in [Export Options](08-Export-Options.md); otherwise the installer has nothing to use and there’s no automatic install.
- Ensure the dependency isn’t filtered out (e.g. by search or VPM/Enabled filters).

### Warning About Temp Dependencies

**Problem**: Yellow warning for temp/temporary packages.

**Solution**:
- It’s informational, not a hard error.
- Consider whether they should be distributed; temp packages often shouldn’t.
- Remove them from the list if not needed.

# Obfuscation

## What is Obfuscation?

Obfuscation protects your code by making it harder to read and reverse-engineer. It scrambles names, rearranges code structure, and adds confusion but your code still works exactly the same way. Think of it like putting your code through a blender: it still functions, but it's much harder to understand. This works for bundled profiles too.

## Where to Find It

The Obfuscation section appears in the profile details, accessible via the top navigation bar. It's collapsible to save space.

![Obfuscation Section](https://github.com/user-attachments/assets/b9226360-88d3-4da0-86af-2df36541353e)

## What You'll See

### Enable Obfuscation Toggle

A checkbox to turn obfuscation on or off for this profile.

### Protection Level Dropdown

Choose how much protection you want:
- **Light** - Basic protection, fast processing
- **Medium** - Balanced protection and performance (recommended for most)
- **Aggressive** - Maximum protection, slower processing
- **Custom** - Manual configuration (advanced)

### Strip Debug Symbols

A checkbox to remove debugging information from your code. This makes packages smaller and harder to debug, but also harder for others to understand your code.

### Scan Assemblies Button

A button that automatically finds all code assemblies (.dll files) in your export folders.

### Assembly List

A list showing all assemblies that can be obfuscated. Each assembly has a checkbox to include or exclude it from obfuscation.

### Assembly Count

Shows how many assemblies were found and how many are selected for obfuscation.

## How to Use It

### Enabling Obfuscation

1. Expand the Obfuscation section
2. Check "Enable Obfuscation"
3. Select a protection level from the dropdown
4. Choose which assemblies to obfuscate
5. Obfuscation happens automatically when you export

### Finding Assemblies to Obfuscate

1. Make sure you've added export folders first
2. Click "Scan Assemblies"
3. The system finds all .dll files in your export folders
4. They appear in the assembly list
5. Check the boxes for assemblies you want to obfuscate

### Adding Assemblies Manually

1. Click "+ Add Assembly"
2. The default assembly (Assembly-CSharp) is added
3. Check the box to enable obfuscation for it
4. Uncheck to exclude it

### Choosing a Protection Level

**Light Preset:**
- Basic name scrambling
- Fast processing
- Minimal performance impact
- Good for simple protection needs

**Medium Preset:**
- Balanced protection
- Moderate processing time
- Slight performance impact (1-3%)
- Recommended for most packages

**Aggressive Preset:**
- Maximum protection
- Slower processing
- More performance impact (3-10%)
- Use when protection is top priority

**Custom Preset:**
- Manual configuration
- Fine-tune every setting
- For advanced users with specific needs

## Understanding Obfuscation

### What Happens to Your Code

**Names Get Scrambled:**
- Method names become meaningless (like `a1()`, `b2()`)
- Class names are changed
- Variable names are replaced
- Makes code unreadable but it still works

**Code Structure Changes:**
- Logic flow is rearranged
- Fake branches are added
- Makes it harder to follow the code
- Functionality stays exactly the same

**Strings May Be Encrypted:**
- Text in your code is encrypted
- Decrypted when needed at runtime
- Prevents easy searching through code
- Strings still work normally

**Debug Info Removed (if enabled):**
- Variable names stripped
- Line numbers removed
- Makes debugging harder
- Reduces file size

### What Stays the Same

- **Your code works exactly the same** - All features function identically
- **Performance is mostly unchanged** - Usually less than 5% impact
- **Public APIs can be preserved** - If configured correctly
- **Unity callbacks still work** - Unity integration is maintained

## When to Use Obfuscation

### Good Reasons to Obfuscate

- **Protecting Intellectual Property** - Keep your algorithms secret
- **Commercial Products** - Protect your investment
- **Sensitive Code** - Algorithms you don't want copied
- **Deterring Casual Users** - Most people won't bother trying to understand obfuscated code

### When NOT to Obfuscate

- **Open Source Projects** - Defeats the purpose of open source
- **Code Using Reflection** - May break reflection-based features
- **Serialization-Heavy Code** - Can break serialized data
- **Development/Testing** - Makes debugging much harder

## Protection Levels Explained

### Light Preset

**What it does:**
- Renames methods, classes, and variables to simple names
- No other changes

**Protection:** Basic - Deters casual inspection

**Performance:** Almost no impact

**Best for:** Simple protection needs, quick obfuscation

### Medium Preset

**What it does:**
- Renames symbols (more aggressively)
- Rearranges code structure
- Encrypts some strings
- Removes some debug info

**Protection:** Good - Requires effort to reverse

**Performance:** Slight impact (1-3%)

**Best for:** Most packages - good balance

### Aggressive Preset

**What it does:**
- Maximum renaming
- Heavy code restructuring
- All strings encrypted
- All debug info stripped
- Adds fake code that never runs

**Protection:** Strong - Very difficult to reverse

**Performance:** Noticeable impact (3-10%)

**Best for:** Maximum protection when security is priority

## Debug Symbols Stripping

### What Are Debug Symbols?

Debug symbols contain information that helps debuggers:
- Original variable names
- Source file locations
- Line numbers
- Helpful for debugging but reveals code structure

### What Happens When Stripped

- Debug information is removed
- Stack traces show obfuscated names
- Error messages are less helpful
- Package size is smaller
- Code is harder to understand

### When to Strip Debug Symbols

**Strip them when:**
- Creating final release packages
- Distributing to users
- You don't need debugging capability
- Size optimization matters

**Don't strip when:**
- Still in development
- Need to debug issues
- User support requires detailed errors
- Error reporting is important

## Important Limitations

### What Obfuscation CAN'T Do

- **Make code impossible to reverse** - Determined attackers can still reverse engineer
- **Protect against skilled attackers** - Takes time but is possible
- **Hide everything** - Runtime analysis is still possible
- **Prevent all reverse engineering** - Not a perfect solution

### What Obfuscation CAN Do

- **Deter casual users** - Most people won't bother
- **Protect intellectual property** - Makes copying harder
- **Make analysis time-consuming** - Significantly increases effort required
- **Obscure implementation details** - Hides how things work

## Best Practices

### Before Obfuscating

1. **Test your code thoroughly** - Make sure everything works perfectly first
2. **Document your public APIs** - Help users understand what they can use
3. **Consider legal implications** - Check licenses and compliance
4. **Plan for updates** - Think about future versioning

### When Obfuscating

1. **Start with Light preset** - Test with minimal obfuscation first
2. **Test after obfuscation** - Verify everything still works
3. **Check performance** - Make sure impact is acceptable
4. **Obfuscate incrementally** - One assembly at a time if possible

### After Obfuscating

1. **Test extensively** - Test all features and use cases
2. **Monitor for issues** - Watch for user reports
3. **Keep unobfuscated backup** - Store originals for debugging
4. **Document settings** - Record what preset you used

## Troubleshooting

### Code Breaks After Obfuscation

**Problem**: Features stop working after obfuscation.

**Solution**:
- Try a lighter preset (Light instead of Medium/Aggressive)
- Exclude problematic assemblies from obfuscation
- Check if you're using reflection - it may break
- Test with Light preset first, then increase if needed

### Reflection Doesn't Work

**Problem**: Code that uses reflection breaks.

**Solution**:
- Exclude assemblies that use reflection
- Use Light preset instead of Medium/Aggressive
- Reflection relies on names, which obfuscation changes
- Test reflection code after obfuscation

### Serialization Issues

**Problem**: Serialized data breaks after obfuscation.

**Solution**:
- Exclude serialization-related code
- Use attributes to preserve serialized fields
- Test serialization thoroughly
- Consider using Light preset

### Performance Problems

**Problem**: Code runs slower after obfuscation.

**Solution**:
- Use a lighter preset
- Reduce number of obfuscated assemblies
- Some performance impact is normal (usually < 5%)
- Test performance before and after

### Package Size Increased

**Problem**: Package is larger than expected.

**Solution**:
- Enable "Strip Debug Symbols" to reduce size
- Aggressive preset adds fake code, increasing size
- Consider using Medium preset instead
- Review which assemblies really need obfuscation

### Obfuscation Not Working

**Problem**: Assemblies aren't obfuscated during export.

**Solution**:
- Make sure "Enable Obfuscation" is checked
- Verify assemblies are in the list and enabled
- Check that assemblies exist and are valid
- Look in Unity's console for error messages

### Export Fails

**Problem**: Export fails when obfuscation is enabled.

**Solution**:
- Try a lighter preset
- Check if assemblies are valid
- Verify obfuscation tool is properly installed
- Check Unity's console for specific errors

### Export Takes Too Long

**Problem**: Export is very slow with obfuscation.

**Solution**:
- Obfuscation adds processing time - this is normal
- Use a lighter preset for faster processing
- Reduce number of assemblies to obfuscate
- Only obfuscate assemblies that really need protection

## Tips

- **Start Light**: Begin with Light preset, only increase if needed
- **Selective Protection**: Only obfuscate assemblies that need protection
- **Test First**: Always test obfuscated packages before distributing
- **Keep Backups**: Store unobfuscated versions for debugging
- **Document Settings**: Keep track of what preset you used
- **Performance**: More aggressive = slower export and more performance impact
- **Compatibility**: Some obfuscation may affect reflection-based code

# Package Exporter CLI & GitHub Actions

The Package Exporter can run **headlessly** via Unity’s batch mode and `-executeMethod`. That lets you export from the command line, scripts, or CI (e.g. GitHub Actions) without opening the editor.

---

## CLI interface

### Entry point

The CLI is implemented in **`PackageExporterBatch`** (`Bridge/PackageExporterBatch.cs`). It exports a single profile and exits.

- **Method**: `YUCP.DevTools.Editor.PackageExporter.Bridge.PackageExporterBatch.Export`
- **Invocation**: Run Unity with `-batchmode -quit -projectPath <path> -executeMethod <method>` and the environment variables below.

### Environment variables

| Variable | Required | Description |
|----------|----------|-------------|
| **`YUCP_EXPORT_PROFILE_PATH`** | **Yes** | Unity asset path to an **Export Profile** asset (e.g. `Assets/ExportProfiles/MyProfile.asset`). The profile must exist in the project. |
| **`YUCP_EXPORT_OUTPUT_FILE`** | No | File path where the **full path of the exported .unitypackage** is written on success (one line). Useful in CI to know the exact output path. |

### Unity command

```bash
Unity -batchmode -quit -projectPath <PROJECT_PATH> -executeMethod YUCP.DevTools.Editor.PackageExporter.Bridge.PackageExporterBatch.Export
```

Replace `<PROJECT_PATH>` with the root of your Unity project (the folder containing `Assets`, `Packages`, `ProjectSettings`).

- **Windows**: Use the Unity Editor executable (e.g. from Unity Hub). Example:  
  `"C:\Program Files\Unity\Hub\Editor\2022.3.x\Editor\Unity.exe"`  
- **macOS**:  
  `/Applications/Unity/Hub/Editor/2022.3.x/Unity.app/Contents/MacOS/Unity`  
- **Linux**:  
  `/opt/Unity/Editor/Unity` (or your installation path).

Use the **same Unity version** your project targets (e.g. 2022.3).

### Exit codes

- **0** — Export succeeded.
- **1** — Export failed (missing profile, load error, or `PackageBuilder.ExportPackage` reported failure).

### Console output

Progress is printed to stdout as:

```
[YUCP-Export] 0.00% - Collecting assets...
[YUCP-Export] 50.00% - Building package...
...
```

On failure, an error message is printed (e.g. `[YUCP-Export] Error: ...`).

### Output .unitypackage

The **output path** is defined by the **Export Profile**:

- **File name**: `{packageName}_{version}.unitypackage` (from the profile’s Package Name and Version).
- **Directory**: The profile’s **Export Path** (Export Options). If empty, the user’s **Desktop** is used.

So the CLI does **not** take an output path as an argument; it uses the profile. Configure **Export Path** in the profile (e.g. `dist`, `build`, or an absolute path) so the .unitypackage is written where you expect (e.g. inside the project for CI).

If you set **`YUCP_EXPORT_OUTPUT_FILE`**, the CLI writes the **full path** of that .unitypackage into the given file on success. You can read it from scripts or CI to upload the artifact, attach it to a release, etc.

---

## Prerequisites

1. **Unity project** with **YUCP Dev Tools** (Package Exporter) installed.
2. An **Export Profile** asset:
   - Create and configure it in the editor (**Tools → YUCP → Package Exporter**, then create/edit a profile).
   - Save it under `Assets/` (or similar) so it has an asset path like `Assets/ExportProfiles/MyProfile.asset`.
3. **Export Path** set in the profile if you want a specific output directory (recommended for CI).

---

## Local usage

### 1. Set environment variables

**Windows (PowerShell):**

```powershell
$env:YUCP_EXPORT_PROFILE_PATH = "Assets/ExportProfiles/MyProfile.asset"
$env:YUCP_EXPORT_OUTPUT_FILE = "dist/exported-path.txt"  # optional
```

**macOS / Linux (bash):**

```bash
export YUCP_EXPORT_PROFILE_PATH="Assets/ExportProfiles/MyProfile.asset"
export YUCP_EXPORT_OUTPUT_FILE="dist/exported-path.txt"  # optional
```

### 2. Run Unity

**Windows (PowerShell):**

```powershell
& "C:\Program Files\Unity\Hub\Editor\2022.3.0f1\Editor\Unity.exe" `
  -batchmode -quit `
  -projectPath "C:\path\to\your\UnityProject" `
  -executeMethod YUCP.DevTools.Editor.PackageExporter.Bridge.PackageExporterBatch.Export
```

**macOS / Linux:**

```bash
/Applications/Unity/Hub/Editor/2022.3.0f1/Unity.app/Contents/MacOS/Unity \
  -batchmode -quit \
  -projectPath /path/to/your/UnityProject \
  -executeMethod YUCP.DevTools.Editor.PackageExporter.Bridge.PackageExporterBatch.Export
```

Adjust the Unity version and project path to your setup.

### 3. Use the output (optional)

If you set `YUCP_EXPORT_OUTPUT_FILE`, read the path from that file after a successful run (e.g. to copy the .unitypackage elsewhere or run a post-export script).

---

## GitHub Actions

You run Unity in batch mode on a runner, set the same env vars, and invoke `PackageExporterBatch.Export` via `-executeMethod`. Two practical options:

1. **game-ci/unity-builder** — uses a Unity Docker image, supports a **custom build method** (`buildMethod`). You point it at `PackageExporterBatch.Export` and pass the env vars.
2. **Install Unity on the runner** (e.g. Unity Hub, or a custom action) and run the Unity executable yourself with `-batchmode -quit -projectPath ... -executeMethod ...`.

Below is an example using **game-ci/unity-builder**.

### Example workflow (game-ci/unity-builder)

This workflow:

1. Checks out the repo.
2. Runs Unity via **game-ci/unity-builder** with **buildMethod** = `PackageExporterBatch.Export`.
3. Sets **`YUCP_EXPORT_PROFILE_PATH`** (and optionally **`YUCP_EXPORT_OUTPUT_FILE`**).
4. Uses the profile’s **Export Path** so the .unitypackage is written under the project (e.g. `dist/`).
5. Uploads the produced .unitypackage as an artifact.

```yaml
name: Export Package (YUCP Package Exporter)

on:
  workflow_dispatch:
  push:
    branches: [main]

jobs:
  export:
    runs-on: ubuntu-latest
    steps:
      - name: Checkout
        uses: actions/checkout@v4

      - name: Export .unitypackage
        uses: game-ci/unity-builder@v4
        env:
          UNITY_LICENSE: ${{ secrets.UNITY_LICENSE }}
          YUCP_EXPORT_PROFILE_PATH: "Assets/ExportProfiles/MyProfile.asset"
          YUCP_EXPORT_OUTPUT_FILE: "${{ github.workspace }}/dist/exported-path.txt"
        with:
          targetPlatform: StandaloneLinux64
          unityVersion: 2022.3.0f1
          projectPath: .
          buildMethod: YUCP.DevTools.Editor.PackageExporter.Bridge.PackageExporterBatch.Export
          buildName: PackageExport
          buildsPath: dist

      - name: Upload .unitypackage artifact
        uses: actions/upload-artifact@v4
        with:
          name: unitypackage
          path: dist/
```

**Important:**

- **`UNITY_LICENSE`** must be set (e.g. from a repo secret). See [GameCI activation](https://game.ci/docs/github/activation).
- **`YUCP_EXPORT_PROFILE_PATH`** must match an Export Profile in your project (e.g. under `Assets/ExportProfiles/`).
- **`buildMethod`** is the CLI entry point. The builder runs Unity with `-executeMethod` set to this.
- **`targetPlatform`** is required by unity-builder. For “editor-only” export, `StandaloneLinux64` on Linux runners is a common choice. Use `StandaloneWindows64` if you use Windows runners.
- **`buildsPath`** (e.g. `dist`) is where the builder expects output. Align your profile’s **Export Path** with this (e.g. `dist` or `dist/package`) so the .unitypackage ends up under `dist/` and the upload-artifact step can publish it.
- **`YUCP_EXPORT_OUTPUT_FILE`** is optional. If set, the exporter writes the full .unitypackage path into that file. You can use it in later steps (e.g. to upload only that file).

### Alternative: run Unity yourself

If you prefer not to use unity-builder, you can:

1. Install Unity on the runner (e.g. via Unity Hub or a Docker image that includes Unity).
2. Set `YUCP_EXPORT_PROFILE_PATH` and, if you want, `YUCP_EXPORT_OUTPUT_FILE`.
3. Run the Unity executable with:

   ```bash
   Unity -batchmode -quit -projectPath ${{ github.workspace }} \
     -executeMethod YUCP.DevTools.Editor.PackageExporter.Bridge.PackageExporterBatch.Export
   ```

4. Use the profile’s Export Path (or `YUCP_EXPORT_OUTPUT_FILE`) to locate the .unitypackage and add a step to **upload-artifact** or **upload-release-asset** as needed.

### Attaching to a GitHub Release

To attach the exported .unitypackage to a **GitHub Release**:

1. Build the .unitypackage as above (either with unity-builder or your own Unity run).
2. Use **`softprops/action-gh-release`** (or similar) and add the .unitypackage to `files`. The path comes from your **Export Path** or from `YUCP_EXPORT_OUTPUT_FILE` if you read it in a prior step.

---

## Troubleshooting

| Issue | What to check |
|-------|----------------|
| **`YUCP_EXPORT_PROFILE_PATH` is not set** | Define the env var before running Unity. |
| **Could not load ExportProfile at '...'** | The asset path must be valid (e.g. `Assets/ExportProfiles/MyProfile.asset`). Ensure the profile exists and the path is correct. |
| **Export failed (`result.success` false)** | Inspect the console output for `[YUCP-Export] Error: ...`. Fix profile config (folders, validation, dependencies, etc.) and try again. |
| **.unitypackage not where you expect** | The path is decided by the **Export Path** in the profile (and `packageName` / `version`). Set Export Path explicitly for CI. |
| **game-ci: license / activation errors** | Follow [GameCI activation](https://game.ci/docs/github/activation) and ensure `UNITY_LICENSE` is valid. |
| **game-ci: buildMethod not run** | Confirm `buildMethod` is exactly `YUCP.DevTools.Editor.PackageExporter.Bridge.PackageExporterBatch.Export` and that the project contains the Package Exporter. |
