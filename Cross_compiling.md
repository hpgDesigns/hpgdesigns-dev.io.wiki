## Compiling From Linux to Windows

### Mingw32 (32bit Only)

<code>yaourt -Sy wine mingw32-alure-static mingw32-zlib mingw32-libffi

sudo ln -s /usr/i486-mingw32/lib/libffi-3.0.11/include/ffitarget.h
/usr/i486-mingw32/lib/ffitarget.h

sudo ln -s /usr/i486-mingw32/lib/libffi-3.0.11/include/ffi
/usr/i486-mingw32/lib/ffi.h</code>

### Mingw-w64 (32bit or 64bit)

<code>yaourt -Sy wine mingw32-alure-static mingw32-zlib mingw32-libffi

sudo ln -s /usr/i686-mingw-w64/lib/libffi-3.0.11/include/ffitarget.h
/usr/i486-mingw32/lib/ffitarget.h

sudo ln -s /usr/i686-mingw-w64/lib/libffi-3.0.11/include/ffi
/usr/i486-mingw32/lib/ffi.h</code>

Select appropriate in compiler drop down

Select Audio none (cause joshisafag)

Rebuild All

Run