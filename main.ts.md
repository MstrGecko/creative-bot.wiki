# File Summary
This file controls the rendering of the main program window and sets properties for its appearance. Additionally it provides a linkage to Electron's functionality.

The main.ts file's function is to start the main Electron application, open all of the required windows, and do housekeeping against edge cases such as OS X rendering.

***

## Variables
**mainWindow**: A variable that creates the main Electron window.

_Code Usage_

`let mainWindow: Electron.BrowserWindow | null;`

**loginWindow**: A variable that sets the loginWindow to be either a BrowserWindow, null, or if undefined then set to null. The loginWindow is set to a new BrowserWindow object which is a child of mainWindow. If loginWindow finishes loading then it defines a JavaScript injection as a string and then executes that JavaScript in the oauthWindow.

_JavaScript Injection Usage_

    > const injectJs = `function addStyleString(str) {
>             var node = document.createElement('style');
>             node.innerHTML = str;
>             document.body.appendChild(node);
>         }
>         addStyleString('.container{ max-height: 100vh !important; overflow-y: auto !important;height:min-content;display:block;}.login-card{width: 712px !important}.author-section{display:flex; flex-wrap: wrap;}.author-section > p.author-section-item {flex:1;min-width: 200px;}');
>         let but = document.getElementsByClassName('login-form-button')[0];
>         let first = true;
>         but.addEventListener('click', (e)=>{
>           if(first) {but.setAttribute('onclick', '()=>{}');return first = false; setTimeout(() => {first = true}, 7000)};
>       e.stopPropagation();
>         })`;

**rxEventHandler**: A variable that creates a new BehaviorSubject.

_Code Usage_

`const rxEventHandler = new BehaviorSubject({ name: 'start', data: {} });`

**oauthWindowStart**: If no mainWindow then returns void. However if loginWindows exist it attempts to close and set them to null and undefined while catching errors.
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
If ipcRenderer.send sends an IEvent object on the event channel with a name of either openLogin or openLoginStreamer then it opens the oauthWindowStart. However it will feed it an argument of ifStreamer, which is a boolean.