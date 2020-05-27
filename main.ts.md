# File Summary
This file controls the rendering of the main program window and sets properties for its appearance. Additionally it provides a linkage to Electron's functionality.

The main.ts file's function is to start the main Electron application, open all of the required windows, and do housekeeping against edge cases such as OS X rendering.

***

## Variables
**mainWindow**: A variable that creates the main Electron window.

_Code Usage_

`let mainWindow: Electron.BrowserWindow | null;`

***

**loginWindow**: A variable that sets the loginWindow to be either a BrowserWindow, null, or if undefined then set to null. The loginWindow is set to a new BrowserWindow object which is a child of mainWindow. If loginWindow finishes loading then it defines a JavaScript injection as a string and then executes that JavaScript in the oauthWindow.

_Code Usage_

`let loginWindow: BrowserWindow | null | undefined = null;`

***

**rxEventHandler**: A variable that creates a new BehaviorSubject.

_Code Usage_

`const rxEventHandler = new BehaviorSubject({ name: 'start', data: {} });`

***

**oauthWindowStart**: If no mainWindow then returns void. However if loginWindows exist it attempts to close and set them to null and undefined while catching errors.

_Code Usage_

`const oauthWindowStart = (ifStreamer: boolean) => {`

***

## startWindows (function)
**startWindows**: The function that executes the main window. Returns void.

_Code Usage_

```
function startWindows():void {
  createWindow();
  //serveWindow();  
};
```

***

## serveWindow (function)
**serveWindow**: This function renders a window 600x800px with an icon.

_Code Usage_

<details>
<summary>Click to view serveWindow() function</summary>

```
function serveWindow(): void {
  // Create the browser window.
  mainWindow = new BrowserWindow({
    height: 600,
    width: 800,
    autoHideMenuBar: true,
    frame: false,
    webPreferences: {
      webSecurity: false,
      devTools: true
    },
    icon: path.join(__dirname, '.icon-ico/icon.ico')
  });

  // and load the index.html of the app.
  mainWindow.loadURL(
    url.format({
      pathname: path.join(__dirname, './index.html'),
      protocol: 'file:',
      slashes: true
    })
  );
  let loginWindow: BrowserWindow | null | undefined = null;

  const sendToWin = (name: string, data: { [id: string]: any }) => {
    if (!mainWindow) {
      return;
    }
    try {
      mainWindow.webContents.send('event', { name, data });
    } catch (err) {
      log.debug(err);
    }
  };

  ipcMain.on('event', (event: any, data: IEvent) => {
    rxEventHandler.next({ data: data.data, name: data.name });
  });

  const oauthWindowStart = (ifStreamer: boolean) => {
    if (!mainWindow) {
      return;
    }
    if (!!loginWindow) {
      try {
        loginWindow.close();
        loginWindow = null;
        loginWindow = undefined;
      } catch (err) {
        log.debug(err);
      }
    }

    loginWindow = new BrowserWindow({
      parent: mainWindow,
      frame: false
    });
    loginWindow.webContents.on('did-finish-load', () => {
      if (!loginWindow) {
        return;
      }
      const injectJs = `function addStyleString(str) {
        var node = document.createElement('style');
        node.innerHTML = str;
        document.body.appendChild(node);
    }
    addStyleString('.container{ max-height: 100vh !important; overflow-y: auto !important;height:min-content;display:block;}.login-card{width: 712px !important}.author-section{display:flex; flex-wrap: wrap;}.author-section > p.author-section-item {flex:1;min-width: 200px;}');
    let but = document.getElementsByClassName('login-form-button')[0];
    let first = true;
    but.addEventListener('click', (e)=>{
      if(first) {but.setAttribute('onclick', '()=>{}');return first = false; setTimeout(() => {first = true}, 7000)};
      e.stopPropagation();
    })`;
      loginWindow.webContents.executeJavaScript(injectJs).catch(err => null);
    });
    loginWindow.loadURL(
      `https://dlive.tv/o/authorize?client_id=2582484581&redirect_uri=https://creativebuilds.io/oauth/dlive&response_type=code&scope=identity%20chat:write%20chest:write%20comment:write%20email:read%20emote:read%20emote:write%20moderation:read%20moderation:write%20relationship:read%20relationship:write%20streamtemplate:read%20streamtemplate:write%20subscription:read%20subsetting:write%20&state=http://localhost:6942/oauth`
    );

    loginWindow.webContents.on(
      'did-fail-load',
      (mEvent, e, desc, nUrl, isMainFrame) => {
        try {
          if (!loginWindow || !mainWindow) {
            return;
          }
          if (nUrl.startsWith('http://localhost')) {
            const auth = nUrl.split('?auth=')[1];
            if (!auth) {
              loginWindow.close();
              oauthWindowStart(ifStreamer);
            } else {
              // We got auth string boiiiiss time to set it on the
              sendToWin(ifStreamer ? 'newAuthKeyStreamer' : 'newAuthKey', {
                key: auth
              });
              loginWindow.close();
            }
          }
        } catch (err) {
          log.debug(err);
        }
      }
    );

    loginWindow.webContents.on('will-navigate', (event, mUrl) => {
      if (!loginWindow || !mainWindow) {
        return;
      }
      if (mUrl.startsWith('http://localhost')) {
        const auth = mUrl.split('?auth=')[1];
        if (!auth) {
          loginWindow.close();
          oauthWindowStart(ifStreamer);
          loginWindow = undefined;
        } else {
          // We got auth string boiiiiss time to set it on the
          mainWindow.webContents.send('newAuthKey', auth);
          loginWindow.close();
          loginWindow = undefined;
        }
      }
    });
  };

  rxEventHandler
    .pipe(filter(x => x.name === 'openLogin'))
    .subscribe((event: IEvent) => {
      oauthWindowStart(false);
    });
  rxEventHandler
    .pipe(filter(x => x.name === 'openLoginStreamer'))
    .subscribe((event: IEvent) => {
      oauthWindowStart(true);
    });

  // Emitted when the window is closed.
  mainWindow.on('closed', () => {
    // Dereference the window object, usually you would store windows
    // in an array if your app supports multi windows, this is the time
    // when you should delete the corresponding element.
    mainWindow = null;
  });
  log.debug('Checking for downloads');
  setInterval(() => {
    autoUpdater.checkForUpdates().catch(err => {
      log.debug(err);
    });
  }, 1000 * 60 * 30);
  autoUpdater.checkForUpdates().catch(err => {
    log.debug(err);
  });
}
```
</details>

***

**autoHideMenuBar**: A boolean property of the serveWindow function that automatically hides the menu bar. Set to true by default.

_Code Usage_

`autoHideMenuBar: true,`

***

**frame**: A boolean property of the serveWindow function that shows or hides the window border. Set to false by default.

_Code Usage_

`frame: false,`

***

**height**: An integer value representing the height of the browser window in pixels. Set to 600 by default.

_Code Usage_

`height: 600,`

***

**icon**: A string path pointing to the taskbar icon for the program. File is set to .ico format by default.

_Code Usage_

`icon: path.join(__dirname, '.icon-ico/icon.ico')`

***

**pathname**: The string property used by mainWindow.loadURL's url.format function to point to the root document for the application.

_Code Usage_

```
{
    pathname: path.join(__dirname, './index.html'),
    protocol: 'file:',
    slashes: true
}
```

***

**protocol**: The string property used by mainWindow.loadURL's url.format function to specify how to access the root document. Set to 'file:' by default.

_Code Usage_

```
{
    pathname: path.join(__dirname, './index.html'),
    protocol: 'file:',
    slashes: true
}
```

***

**slashes**: The boolean property used by mainWindow.loadURL's url.format function to specify the URL delimiters. Set to true by default.

_Code Usage_

```
{
    pathname: path.join(__dirname, './index.html'),
    protocol: 'file:',
    slashes: true
}
```

***

**webPreferences**: A property to specify functional flags of the Electron window.

_Code Usage_

```
webPreferences: {
    webSecurity: false,
    devTools: true
}
```

***

**devTools**: A boolean property to specify functional devTools on/off in the Electron window.

_Code Usage_

```
webPreferences: {
    webSecurity: false,
    devTools: true
}
```

***

**webSecurity**: A boolean property to specify functional webSecurity on/off in the Electron window.

_Code Usage_

```
webPreferences: {
    webSecurity: false,
    devTools: true
}
```

***

**width**: An integer value representing the width of the browser window in pixels. Set to 800 by default.

_Code Usage_

`width: 800,`

***

## ipcMain.on (function)
If ipcRenderer.send sends an IEvent object on the event channel with a name of either openLogin or openLoginStreamer then it opens the oauthWindowStart. However it will feed it an argument of ifStreamer, which is a boolean.