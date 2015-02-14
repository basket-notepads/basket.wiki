# KDE Frameworks 5 Port

Branch: https://github.com/basket-notepads/basket/tree/kde5port

Status on 14.02.2015: Restored button box location (OK, Cancel are at the bottom again). Porting is ongoing.

[[img/basket-settings.png]]

[[img/kde5/new-basket.png]]

### ToDo

* [x] Make Settings window show the KCM pages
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
  * [x] KFileMetaInfo - try KFileMetaData/Extractor or KMetaDataInfo (see Baloo extractor.cpp)
  * [ ] system tray icon (~~KStatusNotifierItem~~ KDEPlatformSystemTrayIcon/QPlatformSystemTrayIcon)
  * [ ] BasketTreeListView::dragMoveEvent - qabstractitemmodeldatalist code is now commented out
  * [ ] Resolve porting TODOs (look for `PORTING SCRIPT`/`PORTING`/`PORT QT5` in the code) _(in progress)_
  * [ ] `Qt*/*`-style includes are not in use? (e.g. `#include <QtGui/QPixmap>` not replaced with `#include <QPixmap>` - and it compiles)
* Bugs
  * [ ] Default baskets not loaded on first start?
  * [ ] Export as Basket archive: two dialogs are shown at the same time
( ```m_url->fileDialog()->setAcceptMode(QFileDialog::AcceptSave); //<-- deprecated``` )
  * [ ] LinkNote cannot be inserted (see console output)
  * [ ] Customize tags action is disabled; Add new tag causes QObject::connect complaints

### Test changed code
* Phonon
* KUniqueApplication → QApplication
* GPG key selection dialog, Password dialog (ButtonBox)