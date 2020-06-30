## Building clean rom
* Keep in mind this guide is written in barebones right now.
* Before starting this you need to have valid/working device tree in youre source (Gonna cover this guide later.)
### initialize build env
```
. build/envsetup.sh
```
### Selecting device
```
lunch
```
### Starting compiler
```
time m kronic
```
* If this finishes you should have a flashable zip in out/product/(Device)/whatever.zip