# DedoMouse - Wiki
Welcome to the DedoMouse wiki!

## Installation
Download the latest version from [here](https://github.com/achimmihca/DedoMouse/releases/latest).

### Installation - Windows
Unzip the archive and start DedoMouse.exe &mdash; no further installation needed.

### Installation - Linux
The following has been tested with Ubuntu 20.04.

- There is a [known issue](https://stackoverflow.com/questions/65751536/importerror-libopengl-so-0-cannot-open-shared-object-file-no-such-file-or-dir) with the used UI library. To fix it run: `sudo apt install freeglut3 freeglut3-dev`
- Unzip the archive and start DedoMouse with root privileges: `./DedoMouse`
    - Note that the used [mouse library](https://github.com/asweigart/pyautogui) has been created for the (X Window System (X11))[http://www.opengroup.org/tech/desktop/x-window-system/]. Thus, a desktop environment that uses Wayland might not work.

### Installation - MacOS
There is no ready-to-use executable of DedoMouse for MacOS yet.

However, one can download the repository and create an executable manually.
The steps to do this are described [here](https://github.com/achimmihca/DedoMouse#development).

## Gestures and Mouse Actions
<i>Tip: You can test these gestures in the app without performing mouse actions. The status bar shows the last performed gesture.</i>

<table>
    <tr><th>
        Mouse Action
    </th>
    <th>
        Description
    </th>
    <th>
        Image
    </th>
    </tr><tr>
        <td width="20%">
            Left click
        </td>
        <td width="40%">
            Move index finger near thumb.
        </td>
        <td width="40%">
            <img src="./images/left-click.jpg" alt="left-click image"
                 style="max-width:100%; max-height: 100%; width: 150px;">
        </td>
    </tr>
    <tr>
        <td width="20%">
            Right click
        </td>
        <td width="40%">
            Move middle and ring finger near thumb.
        </td>
        <td width="40%">
            <img src="./images/right-click.jpg" alt="right-click image"
                 style="max-width:100%; max-height: 100%; width: 150px;">
        </td>
    </tr>
    <tr>
        <td width="20%">
            Middle click
        </td>
        <td width="40%">
            Move ring finger and pinky near thumb.
        </td>
        <td width="40%">
            <img src="./images/middle-click.jpg" alt="middle-click image"
                 style="max-width:100%; max-height: 100%; width: 150px;">
        </td>
    </tr>
    <tr>
        <td width="20%">
            Scroll up
        </td>
        <td width="40%">
            Thumb up gesture.
        </td>
        <td width="40%">
            <img src="./images/scroll-up.jpg" alt="scroll-up image"
                 style="max-width:100%; max-height: 100%; width: 150px;">
        </td>
    </tr>
    <tr>
        <td width="20%">
            Scroll down
        </td>
        <td width="40%">
            Thumb down gesture.
        </td>
        <td width="40%">
            <img src="./images/scroll-down.jpg" alt="scroll-down image"
                 style="max-width:100%; max-height: 100%; width: 150px;">
        </td>
    </tr>
    <tr>
        <td width="20%">
            Drag and Drop
        </td>
        <td width="40%">
            Hold left click gesture for some time to start a mouse-drag.<br>
            Release the gesture to end the mouse-drag.
        </td>
        <td width="40%">
            <img src="./images/left-click.jpg" alt="left-click image"
                 style="max-width:100%; max-height: 100%; width: 150px;">
        </td>
    </tr>
</table>
