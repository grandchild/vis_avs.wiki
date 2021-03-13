### Todo
* APEs to be integrated/rewritten:
  * **Colormap**
  * **Texer II**
  * **AVS Trans**
  * **Triangle**
  * Texer
  * AddBorder
  * Multifilter
  * Fyrewurx
* Find out why some APEs cannot be loaded. Some ABI difference, or symbol export thingie?

### Status
* Current slowdown for _mig - flounder - velvet ice.avs_ (from WA2 newpicks) @ 1332x662px resolution:

     **19.6fps** (gcc) vs. **22.3fps** (original)

* DDM is a bit faster than the one in original AVS! 🥳 😑

### Bugs
* BufferSave 4th action "Alternate Restore/Save" cannot be saved. If it is selected, the previously set mode is saved instead (i.e. nothing changes).