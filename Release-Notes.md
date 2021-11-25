# v2.0.3
**11/25/2021**

* Brought back the dialog that tells the user when they have an invalid Sims exe
* Use Microsoft.Toolkit.Mvvm instead of writing my own base classes for MVVM
* Made some classes static

# v2.0.2
**10/15/2021**

**Fixes**
* Fix bug where the application wouldn't accept custom resolutions manually typed in the resolution combobox

**Improvements**
* Move DI up to the App layer
* Improve the resolution validation regex

# v2.0.1
**10/14/2021**

**Improvements**
* Do dependency injection for services in MainViewModel

# v2.0.0
**10/12/2021**

**Features**
* New [Sims icon](https://i.redd.it/w626g2760eo61.png) by [thesimsone](https://www.deviantart.com/thesimsone)
* The resolution combobox is now editable so you can input any resolution you want while still given presets from your monitor
* Parallelized image composition and scaling. Computers with many threads will make patching massively faster

**Improvements**
* Improved the UI's enabled and disabled elements to guide and prevent people from shooting themselves in the foot
  * Can no longer patch twice in a row unless you uninstall first
  * Can no longer choose a new file, change resolution, or change graphics wrapper while patching or uninstalling is occurring
  * Can no longer patch if a previous backup is detected
* Renamed some files and namespaces for clarity