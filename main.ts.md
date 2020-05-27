# File Summary
This file controls the rendering of the main program window and sets properties for its appearance. Additionally it provides a linkage to Electron's functionality.

***

## Variables
**mainWindow**: A variable that creates the main Electron window.

**loginWindow**: A variable that sets the loginWindow to be either a BrowserWindow, null, or if undefined then set to null.

**rxEventHandler**: A variable that creates a new BehaviorSubject.

**oauthWindowStart**: 
## startWindows (function)
**startWindows**: The function that executes the main window. Returns void.
## serveWindow (function)
**serveWindow**: This function renders a window 600x800px with an icon.

**autoHideMenuBar**: A boolean property of the serveWindow function that automatically hides the menu bar. Set to true by default.

**frame**: A boolean property of the serveWindow function that shows or hides the window border. Set to false by default.

**height**: An integer value representing the height of the browser window in pixels. Set to 600 by default.

**icon**: A string path pointing to the taskbar icon for the program. File is set to .ico format by default.

**pathname**: The string property used by mainWindow.loadURL's url.format function to point to the root document for the application.

**protocol**: The string property used by mainWindow.loadURL's url.format function to specify how to access the root document. Set to 'file:' by default.

**slashes**: The boolean property used by mainWindow.loadURL's url.format function to specify the URL delimiters. Set to true by default.

**webPreferences**: A property to specify functional flags of the Electron window.

**devTools**: A boolean property to specify functional devTools on/off in the Electron window.

**webSecurity**: A boolean property to specify functional webSecurity on/off in the Electron window.

**width**: An integer value representing the width of the browser window in pixels. Set to 800 by default.

## ipcMain.on (function)
ipcMain has settable channels that can be named in the application. The event channel is the Electron callback system. When a properly formatted event is received the function evokes the BehaviorSubject named rxEventHandler.  See: https://www.electronjs.org/docs/api/ipc-main#ipcmainonchannel-listener