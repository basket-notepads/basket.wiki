# KDE Frameworks 5 Port

Branch: https://github.com/basket-notepads/basket/tree/kde5port

Status on 19.12.2015: Added Kdelibs4ConfigMigrator (for copying config and data)

[[img/kde5/welcome-baskets.png]]

[[img/kde5/locked-basket.png]]

### ToDo

* [x] Make Settings window show the KCM pages
  * (see [KCMUtils - KSettings Namespace Reference](http://api.kde.org/frameworks-api/frameworks5-apidocs/kcmutils/html/namespaceKSettings.html))
  * Fix page icons
* Port KDE4 components
  * [ ] ~~Soprano, Nepomuk (CMakeLists and source)~~ Baloo does not seem to have custom indexing features yet (FileModifyJob has been removed). Write KRunner plugin from scratch?
* [x] Test optional components: GPG, libgit
* Features in CMakeLists
  * [x] What should be OPTIONAL and what - REQUIRED
  * [ ] Can now remove "`X not found, configuring without`"
  * [ ] ~~Cmake warnings (icons)~~
* Source code porting
  * (check updated kde-dev-scripts)
  * [x] KFileMetaInfo - try KFileMetaData/Extractor or KMetaDataInfo (see Baloo extractor.cpp)
  * [ ] system tray icon (~~KStatusNotifierItem~~ KDEPlatformSystemTrayIcon/QPlatformSystemTrayIcon)
  * [x] BasketTreeListView::dragMoveEvent - qabstractitemmodeldatalist code is now commented out
  * [x] Resolve porting TODOs (look for `PORTING SCRIPT`/`PORTING`/`PORT QT5` in the code)
  * [ ] `Qt*/*`-style includes are not in use? (e.g. `#include <QtGui/QPixmap>` not replaced with `#include <QPixmap>` - and it compiles)
  * [x] Add [Kdelibs4ConfigMigrator](http://community.kde.org/Frameworks/Porting_Notes#Migrating_configuration)
* Bugs
  * [x] Default baskets not loaded on first start?
  * [x] Export as Basket archive: two dialogs are shown at the same time
( ```m_url->fileDialog()->setAcceptMode(QFileDialog::AcceptSave); //<-- deprecated``` )
  * [x] LinkNote cannot be inserted (see console output)
  * [x] Customize tags action is disabled; Add new tag causes QObject::connect complaints
  * [ ] Select icon file dialog (Basket icon - Other icon) is frozen
  * [x] Note disappears after dragging it to other column

Monitor terminal output for crash on exit (backtrace was often empty => no crash mail)

### Test changed code
* Phonon
* KUniqueApplication → QApplication + KDBusService
* GPG key selection dialog, Password dialog (ButtonBox)
* baskets and notes drag&drop (basket tree)
* automatic migration of config and data from KDE4 [run from console and see debug messages]