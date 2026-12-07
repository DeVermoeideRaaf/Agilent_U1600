# Agilent_U1600
TLDR;
command set for Agilent U1600 series and some ideas for replacing the NiMH battery pack with LFP type battery pack

# Preface
I'm own and use an Agilent U1604A handheld scope. The NiMH battery pack does not have a long life because of its chemistry and my usage patterns ;-)
Sometimes it is handy to have a remote control option and the option to save a screenshot directly. Saving to a USB thumb drive seems sometimes a bit buggy.

# Battery chemistry change
Replacing the 7.5V NiMH battery pack with a 12V LFP battery pack.
See [Battery replacement](https://github.com/DeVermoeideRaaf/Agilent_U1600/blob/main/Battery_replacement.md)

# Remote command set
This oscilloscope can be remote controlled via virtual com port (VCP, based on FTDI FT232BL).
For Microsoft Windows-based operating systems Agilent provides the software "PC Link 2.51". This software still works under Windows 11 (2026-12-07). As an Linux user I found "PC Link 2.51" starting even under WINE,
but "PC Link 2.51" does not get a connection. So the idea is to reverse engineer the command set.
Still work in progress...
See [command_set](https://github.com/DeVermoeideRaaf/Agilent_U1600/blob/main/command_set.md)

# Links

* [Agilent U1602A handheld scope - teardown - EEVblog Forum](https://www.eevblog.com/forum/reviews/agilent-u1602a-handheld-scope-teardown/)
* [Agilent U1604A 40MHz Handheld Dual Channel Digital Oscilloscope - EEVblog Forum](https://www.eevblog.com/forum/repair/agilent-u1604a-40mhz-handheld-dual-channel-digital-oscilloscope/)
* [Power plug for Agilent Handheld oscilloscope - EEVblog Forum](https://www.eevblog.com/forum/repair/power-plug-for-agilent-handheld-oscilloscope/)
* [Markdown cheatsheet](https://github.com/adam-p/markdown-here/wiki/markdown-cheatsheet)
