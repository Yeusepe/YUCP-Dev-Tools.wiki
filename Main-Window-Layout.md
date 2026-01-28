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