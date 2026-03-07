# SpaceMouse Wireless vs Wired Connection Issue

**Date:** 2026-03-07
**Device:** SpaceMouse (model unknown)
**Problem:** Wireless dongle not recognized, wired connection works partially

---

## Connection Comparison

### Wired Connection (USB Cable) ✅ Partial
**Status:** Connected and partially functional

**What Works:**
- Hardware detection ✅
- 3DxWare recognizes device ✅
- Terminal shows up/down movement ✅
- Notepad receives Up/Down arrow keys ✅
- Basic keyboard event generation ✅

**What Doesn't Work:**
- Desktop.xml configuration ignored ❌
- Windows modifier key not sent ❌
- Only plain arrow keys (Up/Down) sent ❌
- Left/Right movement not tested yet ❓
- Window movement not happening ❌

**Current Behavior:**
- Push SpaceMouse up → Up arrow key sent to Notepad
- Push SpaceMouse down → Down arrow key sent to Notepad
- Push SpaceMouse left/right → Not confirmed yet
- **Missing:** Windows modifier key for Win+Arrow shortcuts

---

### Wireless Connection (USB Dongle) ❌ Not Working
**Status:** Device not recognized

**What We Know:**
- JoyToKey shows wireless device ✅
- 3DxWare does NOT show wireless device ❌
- Terminal does NOT show movement ❌
- No response in Notepad ❌

**Possible Causes:**
1. **Pairing Issue**
   - Device not paired to dongle
   - Pairing button needs to be pressed

2. **Driver Issue**
   - Wired and wireless use different drivers
   - Wireless driver not installed
   - 3DxWare version doesn't support wireless

3. **Hardware Issue**
   - Dongle defective
   - Dongle on wrong USB port (needs USB 2.0 vs 3.0)
   - Batteries dead (if wireless device has batteries)

4. **Software Conflict**
   - JoyToKey detecting device but 3DxWare not
   - Different device enumeration methods
   - Windows HID driver conflict

---

## JoyToKey Detection

**Key Finding:** JoyToKey detects the wireless SpaceMouse but 3DxWare does not!

**What This Means:**
- Device IS sending HID input via wireless ✅
- JoyToKey can read the raw input ✅
- 3DxWare driver not recognizing it ❌

**Implication:**
We can use JoyToKey as a workaround! JoyToKey can:
- Read SpaceMouse wireless input
- Map axes to keyboard shortcuts
- Send Win+Arrow shortcuts
- Bypass 3DxWare entirely

---

## JoyToKey Solution (Wireless)

### Why JoyToKey May Be Better

**Advantages:**
- Already detects wireless SpaceMouse ✅
- Simpler configuration than 3DxWare ✅
- Direct axis-to-key mapping ✅
- No XML configuration needed ✅
- Works with wireless connection ✅

**Disadvantages:**
- Requires JoyToKey running ⚠️
- Third-party software dependency ⚠️
- May need license for full features ⚠️

---

## JoyToKey Configuration Guide

### Step 1: Install JoyToKey
- Download: https://joytokey.net/en/
- Install and run
- Should already detect SpaceMouse wireless

---

### Step 2: Create SpaceMouse Profile

1. Open JoyToKey
2. Click "Create" to make new profile
3. Name it: "SpaceMouse Window Mover"

---

### Step 3: Map Axes to Keyboard Shortcuts

**Find the SpaceMouse axes in JoyToKey:**
- Look for Axis 1, Axis 2, Axis 3, etc.
- Or X-axis, Y-axis, Z-axis
- Test by moving SpaceMouse and watching which axis lights up

**For X-Axis (Left/Right Push):**

1. Click on the axis in JoyToKey
2. Set negative direction (-100 to -30):
   - Key assignment: Left Arrow
   - Modifier: Windows (Win)
   - Result: Win+Left

3. Set positive direction (+30 to +100):
   - Key assignment: Right Arrow
   - Modifier: Windows (Win)
   - Result: Win+Right

**For Y-Axis (Forward/Back Push):**

1. Click on the axis
2. Set negative direction:
   - Key assignment: Up Arrow
   - Modifier: Windows (Win)
   - Result: Win+Up

3. Set positive direction:
   - Key assignment: Down Arrow
   - Modifier: Windows (Win)
   - Result: Win+Down

**For Rotation Axis (Tilt Left/Right - Multi-Monitor):**

1. Find rotation axis (Rx, Rz, or similar)
2. Set negative direction:
   - Key assignment: Left Arrow
   - Modifiers: Windows + Shift
   - Result: Win+Shift+Left

3. Set positive direction:
   - Key assignment: Right Arrow
   - Modifiers: Windows + Shift
   - Result: Win+Shift+Right

---

### Step 4: Set Deadzone and Sensitivity

**Deadzone:**
- Set to 10-20% to prevent drift
- Too low = accidental triggers
- Too high = hard to activate

**Sensitivity:**
- Adjust threshold for activation
- Start at 30-40% of axis range
- Fine-tune to taste

**Repeat Mode:**
- Set to "Press once" or "Auto-repeat"
- "Press once" = single trigger per push
- "Auto-repeat" = continuous while holding

---

### Step 5: Save and Test

1. Save the profile
2. Keep JoyToKey running (minimize to tray)
3. Open a window
4. Test each gesture:
   - Push left → Window moves left
   - Push right → Window moves right
   - Push forward → Window maximizes
   - Push back → Window restores

---

## Wired Connection Fix (3DxWare)

Since wired is sending plain arrows but not Win+Arrow:

### Option A: Configure 3DxWare GUI

1. Right-click 3Dconnexion system tray icon
2. Open Properties/Settings
3. Find axis configuration
4. Add Windows modifier to each axis
5. Change from "Arrow" to "Win+Arrow"

### Option B: Use JoyToKey for Wired Too

If 3DxWare won't cooperate:
1. Close 3DxWare
2. Use JoyToKey for wired connection
3. Same configuration as wireless
4. More control, easier to debug

---

## Why 3DxWare Isn't Working

**Root Cause Analysis:**

1. **Desktop.xml Ignored**
   - File deployed correctly ✅
   - File exists in config folder ✅
   - 3DxWare not loading it ❌
   - GUI settings override XML ❌

2. **Modifier Keys Not Supported in XML?**
   - `<Modifier>Windows</Modifier>` in XML
   - Only plain arrows sent
   - 3DxWare may require GUI for modifiers

3. **Profile Not Active**
   - Desktop profile not loaded
   - Using default/CAD profile instead
   - Need to switch profile in GUI

---

## Recommended Solution

### For Wireless Connection:
**Use JoyToKey** (since it already detects the device)

**Steps:**
1. Install JoyToKey
2. Configure axes to send Win+Arrow shortcuts
3. Save profile and minimize JoyToKey
4. Test window movements

**Estimated time:** 10-15 minutes

---

### For Wired Connection:
**Try 3DxWare GUI first, then JoyToKey**

**Steps:**
1. Open 3DxWare Properties
2. Look for axis configuration with modifier keys
3. If available: Configure Win+Arrow shortcuts
4. If not available: Use JoyToKey instead

**Estimated time:** 10-20 minutes

---

## Testing Checklist

After configuration (JoyToKey or 3DxWare):

**Connection Test:**
- [ ] Wireless SpaceMouse detected
- [ ] OR Wired SpaceMouse detected

**Input Test:**
- [ ] Push left → Win+Left sent
- [ ] Push right → Win+Right sent
- [ ] Push forward → Win+Up sent
- [ ] Push back → Win+Down sent
- [ ] Tilt left → Win+Shift+Left sent
- [ ] Tilt right → Win+Shift+Right sent

**Window Movement Test:**
- [ ] Window moves to left zone
- [ ] Window moves to right zone
- [ ] Window maximizes (or moves up)
- [ ] Window restores (or moves down)
- [ ] Window moves to left monitor (multi-monitor)
- [ ] Window moves to right monitor (multi-monitor)

---

## Troubleshooting

### JoyToKey Doesn't Detect SpaceMouse
- Check Device Manager → Human Interface Devices
- Look for "3Dconnexion" or "SpaceMouse" device
- Try different USB port
- Restart computer

### Wireless Dongle Not Working
- Press pairing button on dongle (if exists)
- Press pairing button on SpaceMouse (if exists)
- Check batteries (if wireless device has batteries)
- Try USB 2.0 port instead of USB 3.0
- Update dongle firmware

### Windows Modifier Not Triggering
- Verify PowerToys FancyZones is running
- Check FancyZones settings:
  - "Override Windows Snap" enabled
  - Zone layout created
- Test manually: Win+Left should work with keyboard

---

## Next Steps

1. **Try JoyToKey for wireless connection**
   - Should work immediately since it detects device
   - Configure axes to Win+Arrow
   - Test window movements

2. **Document which method works**
   - JoyToKey vs 3DxWare GUI
   - Wireless vs wired
   - Exact configuration steps

3. **Create final working solution**
   - Clean up XML files if not needed
   - Keep working configuration
   - Document for future reference

---

## Files in Repository

**Configuration Files:**
- `Desktop.xml` - 3DxWare config (not working)
- Deployed to: `C:\Users\Pexabo\AppData\Roaming\3Dconnexion\3DxWare\Cfg\Desktop.xml`

**Documentation:**
- `README.md` - Project overview
- `aforemula.md` - Initial implementation
- `deployment-report.md` - Desktop.xml deployment
- `status-report.md` - What works/doesn't work
- `troubleshooting.md` - Troubleshooting guide
- `3dxware-gui-setup.md` - GUI configuration guide
- `connection-test.md` - Testing procedures
- `wireless-vs-wired-issue.md` - This file

---

## Summary

**Current State:**
- Wired: Sends plain arrows, needs Windows modifier
- Wireless: Not detected by 3DxWare, but JoyToKey sees it
- Desktop.xml: Deployed but ignored by 3DxWare

**Solution:**
- Use JoyToKey for both wireless and wired
- Simpler, more reliable than 3DxWare XML config
- Direct axis-to-keyboard mapping

**Next Action:**
- Configure JoyToKey to send Win+Arrow shortcuts
- Test window movements
- Document working configuration

---

**Last Updated:** 2026-03-07
**Status:** Investigating JoyToKey as primary solution
**Connection:** Wireless preferred (JoyToKey detects it)
