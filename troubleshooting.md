# SpaceMouse Window Mover - Troubleshooting Guide

**Date:** 2026-03-07
**Issue:** SpaceMouse not moving windows after restart

---

## Current Situation

### What We Know
- Desktop.xml is deployed: ✅ `C:\Users\Pexabo\AppData\Roaming\3Dconnexion\3DxWare\Cfg\Desktop.xml`
- File size is correct: ✅ 4,036 bytes
- File has not been modified: ✅ Last write: 07/03/2026 22:12:08
- System was restarted: ✅ User confirmed shutdown and restart
- Global.xml was updated: ✅ 07/03/2026 23:06:21 (after restart)
- SpaceMouse hardware works: ✅ Responds in terminal

### What's NOT Working
- SpaceMouse does not trigger window movements
- Windows shortcuts (Win+Arrow) are not being sent by SpaceMouse

---

## Critical Test #1: Do Windows Shortcuts Work Manually?

**PLEASE TEST THIS FIRST:**

1. Open any window (File Explorer, browser, etc.)
2. Press `Win+Left` on your keyboard
   - **Expected:** Window should move to the left half of screen
   - **What happened?** _______________

3. Press `Win+Right` on your keyboard
   - **Expected:** Window should move to the right half of screen
   - **What happened?** _______________

**This test tells us:**
- If keyboard shortcuts DON'T work → Problem is with Windows/PowerToys, not SpaceMouse
- If keyboard shortcuts DO work → Problem is with 3DxWare configuration

---

## Possible Issues & Solutions

### Issue #1: PowerToys FancyZones Not Configured

**Symptoms:**
- Manual Win+Arrow shortcuts don't move windows to zones
- Windows just snap to left/right half of screen

**Check:**
1. Is PowerToys installed? (Check Start Menu)
2. Is PowerToys running? (Check system tray)
3. Is FancyZones enabled in PowerToys settings?

**Solution:**
```
1. Open PowerToys Settings
2. Go to FancyZones
3. Enable "Override Windows Snap shortcut (Win + Arrow)"
4. Set "Move windows based on: Zone index"
5. Create zone layout with FancyZones editor (Win+Shift+`)
```

---

### Issue #2: Desktop.xml Not Being Loaded

**Symptoms:**
- Manual shortcuts work fine
- SpaceMouse doesn't trigger shortcuts

**Possible Causes:**

#### A. Desktop.xml Has Wrong Application Match
Our current config uses:
```xml
<ExecutableName>*.*</ExecutableName>
```

This should match all applications, but 3DxWare might be looking for specific apps.

**Check:** Open 3DxWare Properties (right-click system tray icon) and see what application profile is active.

#### B. Transport Mode Not Supported
Our config uses:
```xml
<Transport>KMJ</Transport>
```

Some 3DxWare versions might not support KMJ (Keyboard, Mouse, Joystick) mode.

**Solution:** Try changing to `Keyboard` only in Desktop.xml

#### C. Configuration Hierarchy Override
3DxWare might be using a different configuration file that overrides Desktop.xml.

**Check Possible Locations:**
- Application-specific configs in same directory
- User preferences in 3DxWare GUI override XML files

---

### Issue #3: 3DxWare GUI Settings Override XML

**Symptoms:**
- Desktop.xml exists and is correct
- 3DxWare doesn't respect the XML configuration

**Root Cause:**
The 3DxWare GUI application settings might override the XML files.

**Solution:**
1. Right-click 3Dconnexion icon in system tray
2. Open "3Dconnexion Properties" or "Settings"
3. Look for:
   - Button assignments
   - Axis settings
   - Application-specific settings
4. Manually configure SpaceMouse axes to send keyboard shortcuts

**Manual Configuration Steps:**
```
For each axis (X, Y, Rx, etc.):
1. Select the axis in 3DxWare GUI
2. Set to "Keystroke" or "Keyboard"
3. Assign the shortcut (e.g., Win+Left)
4. Set modifiers (Windows key)
5. Save configuration
```

---

### Issue #4: HID Keycodes vs Virtual Key Codes

**Symptoms:**
- Configuration looks correct
- Shortcuts still don't work

**Possible Cause:**
We're using HID keycodes (0x50 for Left Arrow), but 3DxWare might expect:
- Virtual Key Codes (VK_LEFT = 0x25)
- Scan codes
- String representations ("Left")

**Our Current Configuration:**
```xml
<Key>50</Key>  <!-- HID keycode for Left Arrow -->
```

**Alternative Formats to Try:**
```xml
<!-- Virtual Key Code -->
<Key>25</Key>  <!-- VK_LEFT = 0x25 -->

<!-- Or String Format -->
<Key>Left</Key>

<!-- Or Full Name -->
<Key>VK_LEFT</Key>
```

---

### Issue #5: Hard Grab Mode Not Working

**Symptoms:**
- Desktop.xml not being applied
- Other applications have their own 3DxWare profiles

**Current Setting:**
```xml
<Grab>Hard</Grab>
```

**Possible Issue:**
Hard grab might require administrator privileges or might be disabled in 3DxWare settings.

**Solution:**
1. Check if 3DxWare is running as administrator
2. Check 3DxWare settings for "Application-specific settings" toggle
3. Try changing `<Grab>Hard</Grab>` to `<Grab>Soft</Grab>`

---

## Diagnostic Steps

### Step 1: Test Manual Shortcuts
```
Test Win+Left, Win+Right, Win+Up, Win+Down manually
Result: _______________
```

### Step 2: Check 3DxWare GUI
```
1. Right-click 3Dconnexion system tray icon
2. Open Properties/Settings
3. What application profile is active? _______________
4. Are axes assigned to keyboard shortcuts? _______________
5. Screenshot the settings if possible
```

### Step 3: Check 3DxWare Version
```
1. Open 3DxWare Properties
2. Check Help → About
3. Version: _______________
```

Based on Global.xml, we know:
- Driver Version: 17.9.11.2912
- This is a recent version and should support keyboard emulation

### Step 4: Enable 3DxWare Logging
```
Possible log locations:
- C:\Users\Pexabo\AppData\Roaming\3Dconnexion\3DxWare\Logs\
- C:\ProgramData\3Dconnexion\3DxWare\Logs\
- C:\Users\Pexabo\AppData\Local\3Dconnexion\3DxWare\Logs\
```

Check these directories for log files that might show:
- Is Desktop.xml being loaded?
- Are there XML parsing errors?
- Is the configuration being rejected?

---

## Alternative Approaches

### Approach #1: Use 3DxWare GUI Instead of XML

**Advantage:** More reliable, respects GUI settings
**Disadvantage:** Manual configuration required

**Steps:**
1. Open 3Dconnexion Properties
2. Create new "Desktop" or "Windows" profile
3. Manually assign each axis to keyboard shortcuts
4. Save and test

### Approach #2: Use AutoHotkey Script

**If 3DxWare doesn't support keyboard emulation:**

Create an AutoHotkey script that:
1. Reads SpaceMouse axis values via HID library
2. Detects when axis exceeds threshold
3. Sends Win+Arrow shortcuts using SendInput

**Advantage:** Full control over behavior
**Disadvantage:** Requires separate application running

### Approach #3: Use Python + pynput

Create a Python script that:
1. Reads SpaceMouse input via `pyspacemouse` library
2. Detects gestures (push left/right, etc.)
3. Sends keyboard shortcuts via `pynput`

This gives us complete control and is easier to debug.

---

## Quick Verification Checklist

Before diving deeper, verify:

- [ ] PowerToys is installed and running
- [ ] FancyZones is enabled in PowerToys
- [ ] Zone layout has been created
- [ ] Manual Win+Arrow shortcuts work with keyboard
- [ ] SpaceMouse is connected and recognized
- [ ] 3DxWare is running (check system tray)
- [ ] Desktop.xml file exists and is not corrupted
- [ ] No error messages in Windows Event Viewer

---

## Next Steps Based on Manual Test Results

### If Win+Arrow Works Manually:
**Problem is with 3DxWare configuration**

1. Check 3DxWare GUI settings
2. Try configuring axes manually in GUI
3. Check 3DxWare logs for errors
4. Try alternative keycode formats in Desktop.xml

### If Win+Arrow Doesn't Work Manually:
**Problem is with Windows/PowerToys**

1. Install PowerToys if not installed
2. Enable FancyZones
3. Create zone layout
4. Enable "Override Windows Snap shortcut"
5. Test again

---

## Configuration Files Reference

### Current Desktop.xml Location
```
C:\Users\Pexabo\AppData\Roaming\3Dconnexion\3DxWare\Cfg\Desktop.xml
```

### Current Desktop.xml Key Settings
```
Transport: KMJ
Grab: Hard
Deadband: 60
Keycodes:
  - 50 (0x50) = Left Arrow
  - 4F (0x4F) = Right Arrow
  - 52 (0x52) = Up Arrow
  - 51 (0x51) = Down Arrow
```

### Alternative Keycode Mappings to Try

**Virtual Key Codes (Windows):**
```
VK_LEFT   = 0x25 (37 decimal)
VK_RIGHT  = 0x27 (39 decimal)
VK_UP     = 0x26 (38 decimal)
VK_DOWN   = 0x28 (40 decimal)
```

**HID Keycodes (USB):**
```
HID_LEFT  = 0x50 (80 decimal) ← Current
HID_RIGHT = 0x4F (79 decimal) ← Current
HID_UP    = 0x52 (82 decimal) ← Current
HID_DOWN  = 0x51 (81 decimal) ← Current
```

---

## Expected Behavior After Fix

Once working, you should experience:

1. **Push SpaceMouse left** → Active window immediately moves to left zone
2. **Push SpaceMouse right** → Active window moves to right zone
3. **Push forward** → Window moves to zone above
4. **Push back** → Window moves to zone below
5. **Tilt left** → Window moves to left monitor (if multi-monitor)
6. **Tilt right** → Window moves to right monitor (if multi-monitor)

**No keyboard input needed** - just physical SpaceMouse gestures!

---

## Contact & Support

If none of these solutions work:

1. **3Dconnexion Support:** https://3dconnexion.com/us/support/
2. **3DxWare Forums:** Check if others have configured keyboard shortcuts
3. **PowerToys GitHub:** https://github.com/microsoft/PowerToys

---

**Last Updated:** 2026-03-07
**Status:** Awaiting manual shortcut test results
**Next Step:** User needs to test if Win+Arrow works with keyboard
