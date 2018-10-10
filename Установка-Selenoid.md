**Selenoid** - это сервер для запуска браузерных тестов.

1. Выкачать [конфигуратор](https://github.com/aerokube/cm/releases/download/1.2.4/cm_windows_amd64.exe) в папку C:\selenoid (C:\Users\%UserName%\selenoid если командная строка начинает свою работу с этой папки).
2. Запустить конфигуратор командой. Он подготовит среду для запуска тестов.
> Команда: cm_windows_amd64.exe selenoid configure
2.1. Если возникает [такая](https://image.ibb.co/ea1hDp/unknown_1.png) ситуация, нужно ввести команду: "CD %FolderName%", а после запускать конфигуратор, как описано выше.
3. Перейти в папку C:\Users\%UserName%\.aerokube\selenoid (способом, описанным в пункте 2.1) и запустить selenoid командой.
> Команда: selenoid_windows_amd64.exe -conf browsers.json -disable-docker -limit 30 -session-delete-timeout 300s

Selenoid установлен и настроен! :>