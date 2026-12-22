# UI Addon Pack Enhanced plugin for FM-DX Webserver

A collection of visual enhancements for FM-DX Webserver. Features may be added/removed in future. By default, all options are disabled.

> [!TIP]
> When logged in as Admin, you can lock any setting as Admin-only, and saving settings will save them globally, for all visitors. Users changing settings will be saved for their browser only.
>
> To include setting descriptions in search results, set `UIAPE_SEARCH_INCLUDE_DESCRIPTIONS` to `true` (located in `UIAddonPackEnhanced.js`).

* [Download the latest zip file](https://github.com/AmateurAudioDude/FM-DX-Webserver-Plugin-UI-Addon-Pack-Enhanced/archive/refs/heads/main.zip)
* Transfer `UIAddonPackEnhanced` folder, and `-UIAddonPackEnhanced.js` to FM-DX-Webserver `plugins` folder
* Restart FM-DX Webserver if required
* Login to Adminstrator Panel and enable plugin
* Restart **FM-DX Webserver** again if required

###### Includes code and assistance from Highpoint2000 & MCelliotG.

v1.4.0
------
* Added page layouts: Console, Minimal, Glass, Rack, Unified, Receiver, Receiver Frameless
* Added RDS level bars icon `RDSLEVEL` and RDS level bars option for Metrics Monitor plugin
* Added "RDSLEVEL" to `Multipath attach to`
* Added `Webserver signal panel` option for Metrics Monitor
* Added `Multipath right padding` setting
* Changed `Gradient buttons` to Off / Auto / Always
* Fixed Metrics Monitor plugin icons off-centre with RDS icon removed

v1.3.2
------
* Added "RDS Icon Scaling" setting
* Added "ECC flag height" setting with `Follow PTY` and `Custom` options
* Added "Icons Corner Radius" setting, which also supports ECC flag
* Renamed "RDS icon scale" to "General Scaling"
* Fixed "Sort plugin buttons" for mobile portrait mode
* Fixed multipath glow colour not matching the icon color, such as with auto colors

v1.3.1
------
* Fixed compatibility issues with FM-DX Webserver v1.4.0c ECC flags and spacing

v1.3.0
------
* Added RDS flag indicator: A/B option
* Settings panel reorganised
* Fixed RDS flag/multipath freezing after reconnect 
* Fixed observer leak on preset change
* Fixed wrong Auto spacing when scaled
* Minor fixes

v1.2.0
------
* Added `Auto-fit RDS icon scale`, `Auto-fit padding`, `Auto-fit padding (Metrics Monitor)`, `PTY icon spacing`, `PTY icon vertical offset`, `Lower toast notifications`, `Smaller PS/RT text when narrow`
* Added `Also search descriptions` search box option
* Minor fixes

v1.1.0
------

* Added new settings: `Show PTY as`, `Show ECC as`, `ECC active color`, `ECC country code glow`, `Horizontal icon spacing`, `Uniform horizontal spacing`, `Auto spacing minimum`, `Auto spacing maximum`, `PTY icon vertical offset`, `PTY icon spacing`
* Minor fixes

v1.0.6
------
* Added `S-units` options

v1.0.5
------
* Minor fixes for mobile

v1.0.4
------
* Added custom color options for Multipath, Bandwidth, and the ECC "off" label
* Colour and glow changes for icons apply instantly
* Minor fixes

v1.0.3
------
* Official release
