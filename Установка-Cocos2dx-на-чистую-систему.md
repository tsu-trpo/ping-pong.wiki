### Процесс установки руками на чистую систему с нуля:
1. Скачать архив с Cocos с официального сайта: http://www.cocos2d-x.org/download (Cocos 3.15.1)
2. Распаковать в любое место (например, `~/work/cocos/cocos2d-x-3.8.1/`)
3. После того, как все было успешно загружено, нужно, нужно установить все зависимости. Для этого можно запустить скрипт (с sudo правами):
`~/work/cocos/cocos2d-x-3.8.1/build/install-deps-linux.sh `
4. Если не использовать скрипт, то пакеты можно установить вручную:
> 1. libx11-dev
> 1. libxmu-dev
> 1. libglu1-mesa-dev
> 1. libgl2ps-dev
> 1. libxi-dev
> 1. g+±4.9
> 1. libzip-dev
> 1. libpng12-dev
> 1. libcurl4-gnutls-dev
> 1. libfontconfig1-dev
> 1. libsqlite3-dev
> 1. libglew-dev
> 1. libssl-dev
> 1. glfw3
5. Для установки glfw3 нужно запустить еще один скрипт:

`~/work/cocos/cocos2d-x-3.8.1$ tools/travis-scripts/install_glfw.sh`

6. После чего, запускаем установку:

`~/work/cocos/cocos2d-x-3.8.1$ ./setup.py`

7. Запустим cmake для создания makefile:

`cd ~/work/cocos/cocos2d-x-3.8.1/build`

`mkdir linux-build`

`cd linux-build`

`cmake ../.. `

8. Теперь осталось запустить тестовое приложение:

`make`

`cd bin/cpp-tests/`

`./cpp-tests`

9. Всё. Если все прошло хорошо, вы должны увидеть тестовое приложение, что-то вроде демо-версии. 

**Если появилась ошибка `error while loading shared libraries: libfmod.so.6: cannot open shared object file: No such file or directory`, то:**
1. Копируем:

`sudo cp <COCOS FOLDER LOCATION>/external/linux-specific/fmod/prebuilt/64-bit/libfmod.so /usr/lib/`

`sudo cp <COCOS FOLDER LOCATION>/external/linux-specific/fmod/prebuilt/64-bit/libfmodL.so /usr/lib/`

2. Создаем ссылку в /usr/lib/:

`ln -s libfmod.so libfmod.so.6`

3. Запускаем `./install-deps-linux` снова