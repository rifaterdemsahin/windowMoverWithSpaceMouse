# 3DxWare GUI Setup Guide - SpaceMouse Window Mover

**Date:** 2026-03-07
**Status:** XML configuration failed - using GUI method instead

---

## Why This Guide Exists

**What We Tried:**
- Created Desktop.xml with HID keycodes (50, 4F, 52, 51)
- Updated to Virtual Key codes (25, 27, 26, 28)
- Deployed to: `C:\Users\Pexabo\AppData\Roaming\3Dconnexion\3DxWare\Cfg\Desktop.xml`
- Restarted 3DxWare multiple times
- System reboot

**Result:** SpaceMouse works in terminal but does NOT trigger window movements

**Root Cause:** 3DxWare GUI settings override XML configuration files, or the XML format is incorrect for this 3DxWare version (17.9.11.2912)

**Solution:** Configure SpaceMouse directly through 3DxWare GUI

---

## Manual 3DxWare GUI Configuration

### Step 1: Open 3DxWare Properties

**Method A - System Tray:**
1. Look for 3Dconnexion icon in system tray (bottom-right corner)
2. Right-click the icon
3. Select "Properties" or "3Dconnexion Properties" or "Settings"

**Method B - Start Menu:**
1. Press Windows key
2. Type "3Dconnexion" or "3DxWare"
3. Open "3Dconnexion Home" or "3Dconnexion Properties"

**Method C - Direct Path:**
```
Start > Programs > 3Dconnexion > 3Dconnexion Properties
```

---

### Step 2: Create New Application Profile for Desktop/Windows

1. In 3DxWare Properties window, look for "Applications" or "Application Profiles"
2. Click "Add" or "New Application"
3. Name it: "Desktop" or "Windows Shell" or "Window Manager"
4. For executable, try one of these:
   - `*.*` (wildcard for all apps)
   - `explorer.exe` (Windows Explorer)
   - Leave blank if there's a "Desktop" or "Global" option

---

### Step 3: Configure Axes for Keyboard Shortcuts

**For Translation X Axis (Left/Right Push):**

1. Find "Translation X" or "X Axis" in the axis list
2. Click to configure it
3. Set mode to: "Keyboard" or "Keystroke" or "Button"
4. Configure TWO directions:

**Negative X (Push Left):**
- Action: Keyboard shortcut
- Modifiers: Check "Windows" or "Win"
- Key: "Left Arrow" or select Left from dropdown
- Result: Win+Left

**Positive X (Push Right):**
- Action: Keyboard shortcut
- Modifiers: Check "Windows" or "Win"
- Key: "Right Arrow" or select Right from dropdown
- Result: Win+Right

---

**For Translation Y Axis (Forward/Back Push):**

1. Find "Translation Y" or "Y Axis"
2. Set mode to: "Keyboard" or "Keystroke"

**Negative Y (Push Forward):**
- Action: Keyboard shortcut
- Modifiers: Check "Windows" or "Win"
- Key: "Up Arrow"
- Result: Win+Up

**Positive Y (Push Back):**
- Action: Keyboard shortcut
- Modifiers: Check "Windows" or "Win"
- Key: "Down Arrow"
- Result: Win+Down

---

**For Rotation X Axis (Tilt Left/Right) - Multi-Monitor:**

1. Find "Rotation X" or "Rx Axis"
2. Set mode to: "Keyboard" or "Keystroke"

**Negative Rx (Tilt Left):**
- Action: Keyboard shortcut
- Modifiers: Check "Windows" AND "Shift"
- Key: "Left Arrow"
- Result: Win+Shift+Left (move to left monitor)

**Positive Rx (Tilt Right):**
- Action: Keyboard shortcut
- Modifiers: Check "Windows" AND "Shift"
- Key: "Right Arrow"
- Result: Win+Shift+Right (move to right monitor)

---

### Step 4: Set Axis Parameters

For each axis you configured:

**Sensitivity/Speed:**
- Set to medium or high for responsive window switching
- Adjust to taste

**Deadzone:**
- Set to 10-20% to prevent accidental activation
- Too high = hard to trigger
- Too low = triggers accidentally

**Mode:**
- "Digital" or "Button" mode (not analog)
- Triggers once when threshold is crossed
- OR "Continuous" for repeated triggers while holding

---

### Step 5: Disable CAD Mode

If there's a CAD Mode or 3D Navigation mode:
1. Make sure it's DISABLED for the Desktop profile
2. We want pure keyboard mode, not 3D camera control

---

### Step 6: Save and Apply

1. Click "Apply" or "OK"
2. Close the 3DxWare Properties window
3. The settings should take effect immediately

---

### Step 7: Test Each Gesture

With a window open (File Explorer, browser):

**Test 1: Push Left**
- Action: Push SpaceMouse to the left
- Expected: Window moves to left half/zone
- Actual: _______________

**Test 2: Push Right**
- Action: Push SpaceMouse to the right
- Expected: Window moves to right half/zone
- Actual: _______________

**Test 3: Push Forward**
- Action: Push SpaceMouse forward (away from you)
- Expected: Window maximizes or moves to top zone
- Actual: _______________

**Test 4: Push Back**
- Action: Pull SpaceMouse back (toward you)
- Expected: Window restores or moves to bottom zone
- Actual: _______________

**Test 5: Tilt Left** (multi-monitor only)
- Action: Tilt/rotate SpaceMouse counter-clockwise
- Expected: Window moves to left monitor
- Actual: _______________

**Test 6: Tilt Right** (multi-monitor only)
- Action: Tilt/rotate SpaceMouse clockwise
- Expected: Window moves to right monitor
- Actual: _______________

---

## Troubleshooting GUI Configuration

### Issue: Can't Find Axis Settings

Some 3DxWare versions have different UI:

**Try looking for:**
- "Button Assignments"
- "Advanced Settings"
- "Customize Buttons and Axes"
- "Actions"
- "Axis Mapping"

**Alternative:** Look for a "Buttons" tab and see if axes can be configured there

---

### Issue: Keyboard Option Not Available

If keyboard/keystroke mode isn't available:

**Check 3DxWare version:**
- Help > About in 3DxWare Properties
- You need version 10.5+ for keyboard emulation
- Current version: 17.9.11.2912 (should support it)

**Try updating:**
- Download latest from: https://3dconnexion.com/us/drivers/
- Install and restart

---

### Issue: Axes Only Show "3D Mode" or "CAD Mode"

If axes are locked to 3D/CAD mode:

1. Look for a "Profile Type" or "Mode" setting
2. Change from "3D Navigation" to "Keyboard" or "Custom"
3. Or create a NEW profile with "Keyboard" type

---

### Issue: Shortcuts Trigger But Windows Don't Move

This means:
- 3DxWare IS working correctly
- PowerToys FancyZones is NOT configured

**Fix:**
1. Install PowerToys if not installed
2. Open PowerToys Settings
3. Go to FancyZones
4. Enable "Override Windows Snap shortcut (Win + Arrow)"
5. Set "Move windows based on: Zone index"
6. Create zone layout with FancyZones editor (Win+Shift+`)

---

## Alternative: Check What 3DxWare is Actually Sending

### Method 1: Keyboard Test Tool
1. Open Notepad or any text editor
2. Push SpaceMouse left/right
3. Do you see any output? Arrow keys? Other keys?
4. This tells us if 3DxWare is sending keyboard events at all

### Method 2: Windows On-Screen Keyboard
1. Open On-Screen Keyboard (type "osk" in Start menu)
2. Push SpaceMouse
3. Do any keys light up on the on-screen keyboard?

### Method 3: Key Event Monitor
Use a tool like:
- AutoHotkey's KeyHistory
- Keyboard test website: https://keycode.info/
- Open the site and push SpaceMouse - does it register any keys?

---

## If GUI Configuration Also Fails

### Approach A: Use 3DxWare Macro Feature

Some 3DxWare versions support macros:
1. Look for "Macros" or "Advanced" in 3DxWare Properties
2. Record a macro that presses Win+Left
3. Assign that macro to SpaceMouse axis
4. Repeat for all 6 directions

---

### Approach B: Use AutoHotkey Script

If 3DxWare cannot send keyboard shortcuts, use AutoHotkey:

**Install AutoHotkey:**
```
Download from: https://www.autohotkey.com/
```

**Create script:**
```ahk
; SpaceMouse Window Mover Script
; This script reads SpaceMouse input and sends Win+Arrow shortcuts

#SingleInstance Force
SetWorkingDir %A_ScriptDir%

; Monitor SpaceMouse device
; You'll need to identify your SpaceMouse's device ID
; Use AutoHotkey's RawInput or COM port monitoring

; Example framework:
Loop
{
    ; Read SpaceMouse axis values
    ; If X axis < -threshold: Send #{Left}
    ; If X axis > threshold: Send #{Right}
    ; If Y axis < -threshold: Send #{Up}
    ; If Y axis > threshold: Send #{Down}
    Sleep 50
}
```

**This requires:**
- Identifying SpaceMouse HID device
- Reading raw axis values
- More complex but gives full control

---

### Approach C: Python Script with pyspacemouse

**More powerful and easier to debug:**

```python
# install: pip install pyspacemouse pynput

import pyspacemouse
from pynput.keyboard import Key, Controller

keyboard = Controller()

def move_window(direction):
    """Send Win+Arrow shortcut"""
    keyboard.press(Key.cmd)  # Windows key
    keyboard.press(direction)
    keyboard.release(direction)
    keyboard.release(Key.cmd)

# Open SpaceMouse connection
success = pyspacemouse.open()
if success:
    print("SpaceMouse connected!")

    while True:
        state = pyspacemouse.read()

        # Check X axis (left/right)
        if state.x < -80:
            move_window(Key.left)
        elif state.x > 80:
            move_window(Key.right)

        # Check Y axis (forward/back)
        if state.y < -80:
            move_window(Key.up)
        elif state.y > 80:
            move_window(Key.down)

        # Check Rx axis (tilt)
        if state.roll < -80:
            keyboard.press(Key.cmd)
            keyboard.press(Key.shift)
            keyboard.press(Key.left)
            keyboard.release(Key.left)
            keyboard.release(Key.shift)
            keyboard.release(Key.cmd)
        elif state.roll > 80:
            keyboard.press(Key.cmd)
            keyboard.press(Key.shift)
            keyboard.press(Key.right)
            keyboard.release(Key.right)
            keyboard.release(Key.shift)
            keyboard.release(Key.cmd)
```

**Advantages:**
- Full control over behavior
- Easy to debug
- Can add debouncing, acceleration, etc.
- Cross-platform

**Disadvantages:**
- Requires Python installed
- Separate script running
- More complexity

---

## Expected Behavior After Successful Configuration

Once working (via GUI or script):

**Gesture → Result:**
- Push Left → Window snaps to left half/zone
- Push Right → Window snaps to right half/zone
- Push Forward → Window maximizes or moves to top zone
- Push Back → Window restores or moves to bottom zone
- Tilt Left → Window moves to left monitor (multi-monitor)
- Tilt Right → Window moves to right monitor (multi-monitor)

**Physical feel:**
- Immediate response when threshold crossed
- No need to hold - quick push triggers action
- Can adjust deadzone for sensitivity
- Smooth, intuitive window control

---

## Next Steps

**Right Now:**
1. Open 3DxWare Properties (system tray icon)
2. Find Axis/Button configuration
3. Set Translation X axis negative → Win+Left
4. Set Translation X axis positive → Win+Right
5. Test with a window

**If that works:**
- Configure remaining axes (Y, Rx)
- Fine-tune sensitivity
- Document your exact GUI settings with screenshots

**If that doesn't work:**
- Take screenshots of 3DxWare Properties window
- Check if keyboard mode is available
- Consider Python script approach

---

## Documentation Needed

Please document:
1. Exact menu path to axis configuration in your 3DxWare version
2. What options are available (screenshot if possible)
3. Which method finally works
4. Any quirks or special settings needed

This will help create a definitive guide for others.

---

**Current Status:** XML configuration method has failed
**Next Attempt:** Manual GUI configuration through 3DxWare Properties
**Fallback:** Python script with pyspacemouse library

---

**Last Updated:** 2026-03-07
**3DxWare Version:** 17.9.11.2912
**Connection Type:** Wired (not USB dongle)
