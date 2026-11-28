# cpp

## 1. Компиляторы
```
g++            # Кроссплатформенный
clang          # MacOS. Путь: /Applications/Xcode.app/Contents/Developer/Toolchains/XcodeDefault.xctoolchain/usr/bin
MSVC           # Windows
```

## 2. Отладчики
```
CDB debugger   # Windows
LLDB           # MacOS (Clang)
WinDbg         # 
```

## 3. Автоматизация сборки
```
qmake          # Создают makefile
cmake          # Создают makefile. Путь: /opt/homebrew/bin/cmake
```

## 4. Сборка на MacOS
```
cd build       # Переход в папку сборки
cmake ..       # Читает CMakeLists.txt и подготавливает всё необходимое для последующей компиляции программы (Makefile итд)
make           # Читает Makefile и вызывает компилятор
make install   # Копирует файлы в /usr/local/ (например бинарники в /usr/local/bin)
```

## 5. Сборка на Windows (в x64 Native Tools Command Prompt for VS 2022)
```
cd build                            # Переход в папку сборки
cmake -G "NMake Makefiles" ..       # Читает CMakeLists.txt и подготавливает всё необходимое для последующей компиляции программы (Makefile итд)
nmake                               # Читает Makefile и вызывает компилятор
```

## 6. Компиляция
```
g++ -c square.cpp                     # Компиляция .cpp-файла в объектный файл square.o, содержащий машинный код
g++ -O2 -c square.cpp                 # Компиляция с оптимизацией второго уровня, по-умолчанию 0
g++ -o my_program main.o square.o.    # Компоновка (линковка) нескольких объектных файлов в исполняемый файл
MinGW                                 # Набор инструментов для разработки C++ под Windows, содержит g++, cdb.exe, mingw32-make
ar rc libsquare.a square.o            # Создать библиотеку libsquare.a из square.o
g++ -o my_program main.o -L. -lsquare # Подключение библиотеки
valgrind ./my_program                 # valgrind используется, в частности, для поиска утечек памяти и других проблем с памятью.
```

## 7. Методы
```
void foo(int x);                        # При передаче по значению аргумент копируется
void foo(const int& x);                 # Передача по ссылке
void foo(const int* x);                 # Передача по указателю
using fooptr = void(*)(int);            # Указатель на функцию
void prc(fooptr foo);                   # Функция, принимающая callback
[список захвата](список параметров) {}  # Лямбда-функция, [=] - захват по значению, [&] - захват по ссылке
```


## 8. Сборка qscintilla (MSVC)
```
Открываем Developer Command Prompt
cd src
qmake
nmake
nmake install

qmake CONFIG+=debug qscintilla.pro
nmake -f Makefile.Debug
```

## 9. Компоненты для QT
```
qt creator
CDB debugger (только для Windows)
Qt 6.12.0
  - MSVC 2022 64-bit or MacOS
```

## 10. Скопировать библиотеки QT в папку
```
macdeployqt MyApp.app -dmg  # Для MacOS выполнить из папки build, создаст dmg
windeployqt6 MyApp.app.     # Для Windows выполнить из папки build, будет папка со всеми зависимостями и exe. Папку можно перемещать на другие компы
Остальные библиотеки нужно самостоятельно скопировать в папку или пакет .app/frameworks
```

## 11. Установка PostgreSQL на MacOS
```
brew update
brew install postgresql
brew services start postgresql
brew services list
psql postgres
CREATE DATABASE vertinsky;
\c vertinsky;
```

## 12. Установка PostgreSQL на Ununtu
```
apt install postgresql
su - postgres
psql
```

## 13. Установка Drogon
```
git clone https://github.com/drogonframework/drogon #
cd drogon                                           #
git submodule update --init                         #
set(PostgreSQL_ADDITIONAL_VERSIONS "18")            # Добавить в cmake_modules в Findpg.cmake
mkdir build                                         #
cd build                                            #
cmake .. -DCMAKE_DISABLE_FIND_PACKAGE_OpenSSL=TRUE  # Не поддерживает пока что openssl4 
make                                                # Компиляция
sudo make install                                   # Копирует файлы в /usr/local/ (например бинарники в /usr/local/bin)
```


## 14. Установка libsodium
```
sudo apt update
sudo apt install wget
cd ~
wget https://download.libsodium.org/libsodium/releases/libsodium-1.0.22-stable.tar.gz
tar -xzf libsodium-1.0.22-stable.tar.gz
cd libsodium-1.0.22-stable
./configure
make
sudo make install                                                        # Копирует файлы в /usr/local/ (например бинарники в /usr/local/bin)
sudo ldconfig
```

## 15. Создание службы для сервера
```
sudo nano /etc/systemd/system/server.service
```
```
[Unit]
Description=Server
After=network-online.target
Wants=network-online.target

[Service]
Type=exec
ExecStart=/home/username/project/build/myapp
WorkingDirectory=/home/username/project/build
User=appuser
Group=appuser
Restart=always
RestartSec=3

[Install]
WantedBy=multi-user.target
```
```
sudo systemctl daemon-reload          # Перезагрузить конфигурацию systemd, чтобы он увидел новый файл
sudo systemctl start myapp
sudo systemctl status myapp
sudo systemctl enable myapp           # Включить автозапуск при загрузке системы
```
