# 🖱️ SpaceMouse Window Mover

## 🏗️ The Architecture
**SpaceMouse puck moved** 🎮 → **3DxWare emits Win+Arrow keys** ⌨️ → **FancyZones moves the window** 🪟

With "Override Windows Snap" enabled in FancyZones, Win+Arrow keys snap the active window to the next zone, and Win+Shift+Arrow moves it to an adjacent monitor. [Microsoft Learn](https://learn.microsoft.com/en-us/windows/powertoys/fancyzones) So the SpaceMouse just needs to fire those key combos — no AutoHotkey needed at all for this use case! ✨

## 📋 Step 1 — Enable FancyZones Override

In **PowerToys** → **FancyZones** settings:

✅ Override Windows Snap shortcut (Win + Arrow) to move windows between zones
✅ Set "Move windows based on" → **Zone index** (most predictable with joystick)

Now `Win+Left/Right/Up/Down` cycles the focused window through your zones! 🔄

## ⚙️ Step 2 — Create a Desktop.xml that maps puck axes to Win+Arrow

This is the key file! 🔑 The SpaceMouse sends axis values, 3DxWare translates them to key combos with modifiers. You can specify keyboard characters as output in the XML config, using `KB_Keystroke` with `PressAndHold` repeat style and axis direction ranges split into positive and negative halves. [3Dconnexion](https://3dconnexion.com)

💾 Save this as `%APPDATA%\3Dconnexion\3DxWare\Cfg\Desktop.xml`:

```xml
<?xml version="1.0" encoding="UTF-8"?>
<AppCfg Default="false" xmlns="" CfgFormatVersion="1.2" ThisFileVersion="1.8">
  <AppInfo>
    <n>STR_DESKTOP</n>
    <ExecutableName>*.*</ExecutableName>
    <Transport>KMJ</Transport>
  </AppInfo>

  <!-- Hard grab = stays active regardless of which app is in focus -->
  <CfgProperties>
    <Grab>Hard</Grab>
  </CfgProperties>

  <Axes>

    <!-- PUSH LEFT → Win+Left (move window to left zone) -->
    <Axis>
      <Enabled>true</Enabled>
      <Input>
        <ActionID>HIDMultiAxis_X</ActionID>
        <Min>-512</Min>
        <Max>-80</Max>
        <Deadband>60</Deadband>
      </Input>
      <Output>
        <ActionID>KB_Keystroke</ActionID>
        <RepeatStyle>PressAndHold</RepeatStyle>
        <Modifiers>
          <Modifier>Windows</Modifier>
        </Modifiers>
        <KeyStroke>
          <Key>50</Key>  <!-- Left Arrow HID keycode -->
        </KeyStroke>
      </Output>
    </Axis>

    <!-- PUSH RIGHT → Win+Right (move window to right zone) -->
    <Axis>
      <Enabled>true</Enabled>
      <Input>
        <ActionID>HIDMultiAxis_X</ActionID>
        <Min>80</Min>
        <Max>511</Max>
        <Deadband>60</Deadband>
      </Input>
      <Output>
        <ActionID>KB_Keystroke</ActionID>
        <RepeatStyle>PressAndHold</RepeatStyle>
        <Modifiers>
          <Modifier>Windows</Modifier>
        </Modifiers>
        <KeyStroke>
          <Key>4F</Key>  <!-- Right Arrow HID keycode -->
        </KeyStroke>
      </Output>
    </Axis>

    <!-- PUSH FORWARD → Win+Up (move window to zone above) -->
    <Axis>
      <Enabled>true</Enabled>
      <Input>
        <ActionID>HIDMultiAxis_Y</ActionID>
        <Min>-512</Min>
        <Max>-80</Max>
        <Deadband>60</Deadband>
      </Input>
      <Output>
        <ActionID>KB_Keystroke</ActionID>
        <RepeatStyle>PressAndHold</RepeatStyle>
        <Modifiers>
          <Modifier>Windows</Modifier>
        </Modifiers>
        <KeyStroke>
          <Key>52</Key>  <!-- Up Arrow HID keycode -->
        </KeyStroke>
      </Output>
    </Axis>

    <!-- PUSH BACK → Win+Down (move window to zone below) -->
    <Axis>
      <Enabled>true</Enabled>
      <Input>
        <ActionID>HIDMultiAxis_Y</ActionID>
        <Min>80</Min>
        <Max>511</Max>
        <Deadband>60</Deadband>
      </Input>
      <Output>
        <ActionID>KB_Keystroke</ActionID>
        <RepeatStyle>PressAndHold</RepeatStyle>
        <Modifiers>
          <Modifier>Windows</Modifier>
        </Modifiers>
        <KeyStroke>
          <Key>51</Key>  <!-- Down Arrow HID keycode -->
        </KeyStroke>
      </Output>
    </Axis>

    <!-- MOVE TO ADJACENT MONITOR → Win+Shift+Arrow (left/right only) -->
    <!-- Assign these to tilt (Rx) instead of push if you want separate gestures -->
    <!-- Example: tilt puck left = Win+Shift+Left = move window to left monitor -->
    <Axis>
      <Enabled>true</Enabled>
      <Input>
        <ActionID>HIDMultiAxis_Rx</ActionID>
        <Min>-512</Min>
        <Max>-80</Max>
        <Deadband>60</Deadband>
      </Input>
      <Output>
        <ActionID>KB_Keystroke</ActionID>
        <RepeatStyle>PressAndHold</RepeatStyle>
        <Modifiers>
          <Modifier>Windows</Modifier>
          <Modifier>Shift</Modifier>
        </Modifiers>
        <KeyStroke>
          <Key>50</Key>  <!-- Win+Shift+Left = move to left monitor -->
        </KeyStroke>
      </Output>
    </Axis>

    <Axis>
      <Enabled>true</Enabled>
      <Input>
        <ActionID>HIDMultiAxis_Rx</ActionID>
        <Min>80</Min>
        <Max>511</Max>
        <Deadband>60</Deadband>
      </Input>
      <Output>
        <ActionID>KB_Keystroke</ActionID>
        <RepeatStyle>PressAndHold</RepeatStyle>
        <Modifiers>
          <Modifier>Windows</Modifier>
          <Modifier>Shift</Modifier>
        </Modifiers>
        <KeyStroke>
          <Key>4F</Key>  <!-- Win+Shift+Right = move to right monitor -->
        </KeyStroke>
      </Output>
    </Axis>

  </Axes>

</AppCfg>
```

## 🎚️ Step 3 — Assign a Toggle Button in Global.xml

As covered in the previous message, add `Driver_Desktop_ToggleGrab` to a button in `Global.xml` so you can switch between zone-moving mode (this Desktop.xml) and normal behaviour. 🔀

## 📖 The Full Gesture Map

| 🎮 Puck gesture | ⌨️ Shortcut fired | 📝 What happens |
|----------------|-------------------|----------------|
| Push left/right | `Win+Left/Right` | Window cycles through FancyZones on current monitor |
| Push forward/back | `Win+Up/Down` | Window moves to zone above/below |
| Tilt left/right | `Win+Shift+Left/Right` | Window jumps to adjacent monitor 🖥️↔️🖥️ |
| Toggle button | — | Switches in/out of zone-move mode 🔄 |

## 🔧 Tuning

### 🏃 Moves too fast, skipping multiple zones
Increase `<Deadband>` from 60 to 100–150, so you have to push harder before a keystroke fires.

### 🔄 Y axis feels backwards
Swap the `Min/Max` values on the Y axes (-512/-80 ↔ 80/511).

### 🎨 Want tilt instead of push for up/down
Swap `HIDMultiAxis_Y` for `HIDMultiAxis_Ry` on those two axes.

### ⚡ PressAndHold fires too many times
Change `RepeatStyle` to `Once` so each push of the puck triggers exactly one zone step, no matter how long you hold it. This is often better for window snapping! 🎯
