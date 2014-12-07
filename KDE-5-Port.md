# KDE Frameworks 5 Port

Branch: https://github.com/basket-notepads/basket/tree/kde5port

Status on 7.12.2014: basic build with cmake. Basket can run, but Settings window is still empty.

[[img/basket-kde5.png]]

### ToDo

* [ ] Make Settings window show the KCM pages
  * (see [KCMUtils - KSettings Namespace Reference](http://api.kde.org/frameworks-api/frameworks5-apidocs/kcmutils/html/namespaceKSettings.html))
  * Fix page icons
* Port KDE4 components
  * [ ] Soprano, Nepomuk (CMakeLists and source)
* Test optional components: GPG, libgit
* Features in CMakeLists
  * [ ] What should be OPTIONAL and what - REQUIRED
  * [ ] Can now remove "`X not found, configuring without`"
  * [ ] Cmake warnings (icons)
* Source code porting
  * (check updated kde-dev-scripts)
  * [ ] KFileMetaInfo - try KFileMetaData/Extractor or KMetaDataInfo (see Baloo extractor.cpp)
  * [ ] system tray icon (KStatusNotifierItem vs. QSystemTrayIcon)
  * [ ] BasketTreeListView::dragMoveEvent - qabstractitemmodeldatalist code is now commented out
  * [ ] Resolve porting TODOs (look for `PORTING SCRIPT`/`PORTING`/`PORT QT5` in the code)
  * [ ] `Qt*/*`-style includes are not in use? (e.g. `#include <QtGui/QPixmap>` not replaced with `#include <QPixmap>` - and it compiles)
* Bugs
  * [ ] Default baskets not loaded on first start?

### Test changed code
* Phonon
* KUniqueApplication → QApplication