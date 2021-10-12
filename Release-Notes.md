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