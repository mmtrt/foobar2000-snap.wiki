## Install
**stable**

`sudo snap install foobar2000`

**beta**

`sudo snap install foobar2000 --beta`

***After installing this snap it is mandatory to run these commands without connecting these snap will not work***

`sudo snap connect foobar2000:hardware-observe`

`sudo snap connect foobar2000:process-control`

`sudo snap connect foobar2000:cups-control`

## Fixes

KDE Plasma has issues for wine apps pinned on taskmanager.

1. Edit file with your fav editor with root access.
 `/etc/xdg/taskmanagerrulesrc`

1. Change
 `ManualOnly=Wine`

1. To
 `#ManualOnly=Wine`

1. Save
 logout then login

## Issues

foobar2000 known issues on Wine.

* Audio breaking occur sometimes (known issue under wine).
* ~~Volume control does not work on app (known issue).~~ **_fixed on snap #46 update_**
* ~~Album art does not work (needs GDI plus on wineprefix).~~ **_fixed on snap #46 update_**
* ~~Columns UI component needs at least xp sp3 to work.~~ **_fixed on snap #47 update_**
* Ui glitch breaks foobar2000 not work (This snap has workaround for it).
* Above ui fix cause that you can't resize app window as it resets back on every run though you can resize inside controls like playlist columns, above controls then lock it at your liking.


