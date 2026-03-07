# SpaceMouse Connection and Testing Guide

**Date:** 2026-03-07
**Issue:** Understanding what's working and what's not

---

## Connection Status

### Wired Connection (Direct USB Cable) ✅
- **Status:** WORKS for basic movement detection
- **Evidence:** Terminal shows up/down movement when SpaceMouse is moved
- **What this means:** Hardware is functional, drivers detect device
- **Problem:** Movement detected but NOT triggering window movements

### USB Dongle/Wireless ❌
- **Status:** DOES NOT WORK
- **Evidence:** No response when connected via USB dongle
- **What this means:** Dongle may need pairing, drivers, or is defective
- **Current action:** Use wired connection instead

---

## Critical Test: Is 3DxWare Sending ANY Keyboard Events?

Let's verify if 3DxWare is trying to send keyboard shortcuts at all.

### Test 1: Open Notepad and Push SpaceMouse

**Steps:**
1. Open Notepad (Start > type "notepad")
2. Click inside Notepad so it has focus
3. Push SpaceMouse LEFT
4. Push SpaceMouse RIGHT
5. Push SpaceMouse FORWARD
6. Push SpaceMouse BACK

**What to look for:**
- Do you see ANY characters appear in Notepad?
- Do you see arrow symbols (←→↑↓)?
- Do you see any other text/characters?
- Or absolutely nothing?

**What this tells us:**
- **If you see characters:** 3DxWare IS sending keyboard events (but maybe wrong keys)
- **If you see nothing:** 3DxWare is NOT sending keyboard events at all

---

### Test 2: Windows On-Screen Keyboard

**Steps:**
1. Press Windows key
2. Type "osk" and press Enter
3. On-Screen Keyboard will open
4. Push SpaceMouse LEFT/RIGHT/UP/DOWN
5. Watch the on-screen keyboard

**What to look for:**
- Do any keys light up when you push SpaceMouse?
- Specifically, do the arrow keys light up?
- Do the Windows key, Shift, Ctrl, or Alt light up?
- Or no keys light up at all?

**What this tells us:**
- **If arrow keys light up:** 3DxWare IS working! Problem is somewhere else
- **If no keys light up:** 3DxWare is NOT configured to send keyboard events

---

### Test 3: Browser Keyboard Test Page

**Steps:**
1. Open this webpage: https://keycode.info/
2. Click on the page to give it focus
3. Push SpaceMouse in all directions
4. Watch the page

**What to look for:**
- Does the page detect any key presses?
- What key codes does it show?
- Does it detect modifier keys (Windows, Shift)?

**Screenshot the results if anything appears**

---

## What We're Debugging

### The Problem Chain:

```
SpaceMouse Hardware
    ↓ (USB cable - WORKING ✅)
3DxWare Driver Detection
    ↓ (Detected - WORKING ✅)
3DxWare Configuration (Desktop.xml)
    ↓ (Deployed but UNKNOWN if loaded ❓)
Keyboard Event Generation
    ↓ (UNKNOWN if happening ❓)
Windows Receives Win+Arrow Shortcuts
    ↓ (NOT HAPPENING ❌)
PowerToys FancyZones
    ↓ (Works manually - WORKING ✅)
Window Movement
    ↓ (NOT HAPPENING ❌)
```

**The break is somewhere between steps 3-5**

---

## Possible Scenarios

### Scenario A: 3DxWare Is Sending Keys, But Wrong Keys
**Symptoms:**
- On-screen keyboard shows keys lighting up
- But they're not arrow keys
- Or no Windows modifier key

**Fix:**
- Check 3DxWare GUI to see what it's actually configured to send
- Reconfigure to send correct keys

---

### Scenario B: 3DxWare Is Not Sending Any Keys
**Symptoms:**
- On-screen keyboard shows nothing
- Notepad shows nothing
- keycode.info detects nothing

**Possible Causes:**
1. **Desktop.xml is being ignored**
   - 3DxWare GUI settings override it
   - XML syntax error
   - File not loaded

2. **3DxWare is in 3D Navigation mode**
   - Configured for CAD/3D apps instead of keyboard mode
   - Need to switch to "Keyboard" or "Desktop" profile

3. **3DxWare permissions issue**
   - May need to run as administrator
   - Check if 3DxWare service is running properly

---

### Scenario C: 3DxWare Sends Keys But Windows Doesn't Respond
**Symptoms:**
- On-screen keyboard shows arrow keys lighting up
- keycode.info detects arrow keys
- But windows don't move

**This would mean:**
- 3DxWare IS working correctly! ✅
- Problem is with Windows/PowerToys configuration
- Or focus/timing issue

**Fix:**
- Verify PowerToys FancyZones is running
- Check if you need to focus a specific window first
- Test with different applications

---

## Quick Diagnostic Commands

Check if 3DxWare processes are running:
```powershell
Get-Process | Where-Object {$_.Name -like '*3D*'}
```

Check 3DxWare service status:
```powershell
Get-Service | Where-Object {$_.DisplayName -like '*3D*'}
```

List all 3DxWare config files:
```powershell
Get-ChildItem 'C:\Users\Pexabo\AppData\Roaming\3Dconnexion\3DxWare\Cfg' -Recurse
```

---

## Next Steps Based on Test Results

### If Tests Show Keys ARE Being Sent:
1. Verify they're the correct keys (arrow keys with Windows modifier)
2. Check PowerToys FancyZones settings
3. Test in different applications
4. Success is very close!

### If Tests Show NO Keys Being Sent:
1. Open 3DxWare Properties/Settings GUI
2. Find axis/button configuration
3. Manually set axes to keyboard mode
4. Assign Win+Arrow shortcuts
5. OR consider Python script approach

### If Tests Are Inconclusive:
1. Check Windows Event Viewer for 3DxWare errors
2. Look for 3DxWare log files
3. Try reinstalling 3DxWare drivers
4. Contact 3Dconnexion support

---

## USB Dongle Troubleshooting (Future)

Once we get wired connection working, we can debug the dongle:

**Common issues:**
- Dongle needs pairing (button on dongle + button on device)
- Dongle firmware outdated
- Dongle on wrong USB port (needs USB 2.0, not 3.0)
- Dongle batteries dead (if wireless device has batteries)
- Dongle drivers not installed

**For now:** Ignore the dongle, use wired connection

---

## Summary

**Current Status:**
- Wired connection: Hardware working, but not controlling windows
- USB dongle: Not working at all (separate issue)

**Critical Question to Answer:**
- Is 3DxWare sending keyboard events? (Run the 3 tests above)

**Once we know that:**
- If YES → Configure the correct keys
- If NO → Configure 3DxWare via GUI or use Python script

---

**Please run Test 1 (Notepad test) right now and tell me what happens!**

Open Notepad, push the SpaceMouse left/right, and tell me:
- Do you see anything appear in Notepad?
- What exactly appears?

This single test will tell us if 3DxWare is sending keyboard events or not.
