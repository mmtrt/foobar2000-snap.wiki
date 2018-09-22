## foobar2000 Snap

## Install

_Note: After installing this snap it is mandatory to connect plugs without connecting these snap will not work_

**stable**

`sudo snap install foobar2000`

**beta**

`sudo snap install foobar2000 --beta`

**Mandatory Plug**

`sudo snap connect foobar2000:process-control`

**Optional Plugs**

`sudo snap connect foobar2000:hardware-observe`

`sudo snap connect foobar2000:removable-media`

`sudo snap connect foobar2000:cups-control`

## Fixes

**KDE Plasma has issues for wine apps pinned on taskmanager.**

1. Edit file with your fav editor with root access.
 `/etc/xdg/taskmanagerrulesrc`

1. Change
 `ManualOnly=Wine`

1. To
 `#ManualOnly=Wine`

1. Save
 logout then login

**KDE Plasma default font rendering on wine not so good.**

1. Open plasma settings

1. Open fonts 

1. Change use anti-aliasing to `enabled` from `default`

1. Open configure

1. Change Sub-pixel rendering type to `RGB` from `System default`

1. Change Hinting style to `Slight` from `System default`

1. Apply then run the snap app


## Issues

foobar2000 known issues on Wine.

* Audio breaking occur sometimes (known issue under wine). ( make sure to switch the playback output device to pulseaudio in foobar2000's preferences )
* ~~Volume control does not work on app (known issue).~~ **_fixed on snap #46 update_**
* ~~Album art does not work (needs GDI plus on wineprefix).~~ **_fixed on snap #46 update_**
* ~~Columns UI component needs at least xp sp3 to work.~~ **_fixed on snap #47 update_**
* ~~Ui glitch breaks foobar2000 not work (This snap has workaround for it).~~ _**workaround removed** [82e832c](https://github.com/mmtrt/foobar2000/commit/29194d9419c8736a537202602e13ffa193485c90)_
* ~~Above ui fix cause that you can't resize app window as it resets back on every run though you can resize inside controls like playlist columns, above controls then lock it at your liking.~~


