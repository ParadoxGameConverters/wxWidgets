# wxWidgets, Version 3.2.12

Windows headers, libs and DLLs sourced from:
https://www.wxwidgets.org/downloads/

* You need to include wxwidgets.props as a new property sheet in VS (View->Other Windows->Property Manager)
* In C++ section, add additional include directory: $(ProjectDir)\wxWidgets\3.2.12\include\msvc
* In Linker general, add additional library directory: $(ProjectDir)\wxWidgets\3.2.12\lib\vc14x_x64_dll
* Add wxbase32ud_vc14x_x64.dll and wxmsw32ud_core_vc14x_x64.dll to the project and set the to "Copy file" into output directory.
* In .h files, usually you need:
```
#pragma once
#include <wx/wxprec.h>
#ifndef WX_PRECOMP
#include <wx/wx.h>
#endif
```

For linux headers and libraries, install them locally:
```
sudo apt-get update
sudo apt-get install -y libcurl4-openssl-dev libwxgtk3.2-dev libnotify-dev lcov cmake ninja-build
```

wxWidgets comes from the distribution packages. Do not add the CodeLite repository:
`apt-key` has been removed from current Ubuntu releases and the CodeLite repository only targets jammy.
