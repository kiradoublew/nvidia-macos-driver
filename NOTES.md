# мои правки драйвера NullMoth

Железо: i5 11400F, RTX 3050, монитор 165 Гц, macOS Tahoe 26.7.4, драйвер 3.4.1.
Помогал ИИ (Claude).

## Ветки
- `my`: моя основная, чистый 3.4.1 плюс эти заметки
- `imgpark`: эксперимент с памятью картинок
- `upstream`: репа разработчика
- `origin`: мой форк

## Замеры (перетаскивание окна Telegram, "обычно" = медиана кадров в секунду)

```bash
sleep 3; p=$(sysctl -n debug.nvrmfb_flip_n); for i in {1..100}; do sleep 0.1; n=$(sysctl -n debug.nvrmfb_flip_n); echo $(((n-p)*10)); p=$n; done | sort -n | awk '{v[NR]=$1; s+=$1} END {print "худший:", v[1], " плохие 5%:", v[5], " обычно:", v[50], " среднее:", s/NR}'
```

| Что | "обычно" | Вывод |
|---|---|---|
| своя сборка без правок | 70, 80 | точка отсчёта |
| NVMTL_IMAGE_POOL=1 (конфиг) | 70 | прироста нет, выкинул |
| imgpark | 90, 80, 70 | выделений памяти стало меньше, прирост fps не доказан |
| imgpark + понизить прозрачность | 90, 90, 100 | немного лучше, размытие стоит кадров |
| imgpark + NVRM_EVENT_WAIT=0 | 90, 80, 90 | заметного прироста нет, выкинул |

Сейчас в системе стоит сборка imgpark (не откатывал).

## Открытые проблемы
- окна далеко от 165 fps
- полсекунды лага при переключении на другое окно (причина неизвестна)
- значки заново загружаются после перезагрузки (причина неизвестна)

## Сборка (ничего не ставит)
Заголовки Vulkan лежат в `~/vh` (github.com/KhronosGroup/Vulkan-Headers).

```bash
cd ~/nm/plugin && xcrun clang -arch x86_64 -mmacosx-version-min=15.0 -bundle -fobjc-arc -O1 -DNVMTL_RELEASE=1 -Wno-protocol -Wno-incomplete-implementation -I ~/vh/include -o ~/NVMTLDriver NVMTLDevice.m nvmtl_dlss.c dlss/elfhost.c dlss/lnxlibc.c -framework Foundation -framework Metal -framework IOSurface -framework IOKit -framework CoreFoundation -framework MetalFX -liconv 2> ~/build.err && codesign -f -s - ~/NVMTLDriver && echo СОБРАНО || grep error ~/build.err | head
```

## Установка (перезагружает комп)
Только если написало СОБРАНО.

```bash
D=/Library/GPUBundles/NVMTLDriver.bundle/Contents/MacOS; sudo cp ~/NVMTLDriver $D/NVMTLDriver.new && sudo chmod 755 $D/NVMTLDriver.new && sudo mv -f $D/NVMTLDriver.new $D/NVMTLDriver && sudo reboot
```

## Откат
Если чёрный экран: в меню загрузки "1401: Start once without the NVIDIA driver", потом:

```bash
cd /Library/GPUBundles/NVMTLDriver.bundle/Contents/MacOS && sudo cp ~/NVMTLDriver.stock NVMTLDriver.new && sudo mv -f NVMTLDriver.new NVMTLDriver && sudo reboot
```

`~/NVMTLDriver.stock` это родной файл 3.4.1. Не удалять.
После обновления драйвера старый `.stock` не ставить: сначала сохранить новый родной файл.

## Когда вышла новая версия
Пример для 3.5.0, номер заменить на настоящий:

```bash
cd ~/nm && git switch my && git fetch upstream --tags && git rebase --onto v3.5.0 v3.4.1 my
```

Если git пишет CONFLICT, ничего не ставить, `git rebase --abort` вернёт как было.

## кто тормозит выключение

    sudo grep -h "did not exit" /var/log/com.apple.xpc.launchd/launchd.log* | tail -20

## где мы и что дальше (24.12)

- стоит сборка gputrace плюс NVRM_EVENT_WAIT=0
- дальше: тест surfkeep , потом devnull , потом оставленные вместе
- откат на прошлую сборку: поставить ~/NVMTLDriver.prev

## где мы и что дальше (25.12)

* devnull и SCHEDULE_AFTER откатил , курсоры вернулись
* стоит сборка ~/NVMTLDriver.before_devnull
* дальше: NVMTL_SURF_IMPORT_CACHE=1 — ФАТАЛЬНЫЙ ЭКСПЕРИМЕНТ. система намертво зависла. настройку не использовать и повторно не тестировать. , теперь Chrome с ускорением против Safari
