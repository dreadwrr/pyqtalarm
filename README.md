see also qt [pycalculator](https://github.com/dreadwrr/pycalculator/)

# pyalarmclock
12/19/2026<br>
added local install path appdata_local which is used for default beep file <br><br>
Tested on windows and linux<br>

pyside6 alarm clock in 24 hour plus seconds and 12 hour with blink. 

- Has chrono and timer
- Alarm blinks and plays .wav, .mp3, .ogg or beeps.
- Custom logic and formatting redblack, red, blue or black.

clicking on the display hides the controls. I put in some logic and didnt need to do too many themes since it wouldnt do much to enhance it. Enjoy! let me know what you think.

## Instructions:
in designer place a Widget where the clock should be it uses a bit of space. promote class to AlarmClock. or manually replace placerholder widget.

if no sound file will beep differently depending on platform <br>
alarm_time load saved alarm time in 24hr format <br>
theme can be "redblack", "red", "blue" or "black" or "" to reset <br><br>

if not promoted in designer use a widget and later
```python

    old_widget = self.ui.widget
    layout = self.ui.gridLayout
    index = layout.indexOf(old_widget)
    position = layout.getItemPosition(index)
    layout.removeWidget(old_widget)
    old_widget.deleteLater()

    sound_path = os.path.join(self.resources, sound_file) if sound_file else None
    sound_set_path = os.path.join(self.resources, sound_set_file) if sound_set_file else None
    appdata_local = os.path.dirname(self.resources)
    if self.alarmCOLOR == "":
        self.alarmCOLOR = None
    self.ui.widget = AlarmClock(appdata_local=appdata_local, theme="red", _24hformat=False, alarm_time="23:49", sound_file=sound_path, sound_set_file=sound_set_path, parent=self)

    # self.ui.widget.setMinimumSize(QSize(50, 50))
    # self.ui.widget.setLayoutDirection(Qt.LayoutDirection.LeftToRight)
    layout.addWidget(self.ui.widget, *position)
    self.ui.widget.setMinimumSize(QSize(539, 128))
    self.ui.widget.setLayoutDirection(Qt.LayoutDirection.LeftToRight)
```

also functions for returning alarm time as string to save and to change from 24 or 12 clock or clock color <br><br>

![Alt text](https://i.imgur.com/ZSf7fZI.png) ![Alt text](https://i.imgur.com/EqF2tvP.png) <br>

12/19/2026<br>
added appdata_local for proper path of default beep file ect which is needed for different installations pyinstall ect. <br>
10/14/2026<br>
fixed inconsistent position when buttons are shown <br>
07/24/2026<br>
Added green on black background for windows and no background linux<br>
07/11/2025<br>
changed set_format to restore proper default color if changing back from a set theme<br>
