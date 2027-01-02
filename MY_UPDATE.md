# MY_UPDATE: что сейчас оставлено

помогал ИИ (Claude) , обновлено 03.01.2027

перед переносом на новую версию: проверить , не исправил ли это автор , потом переносить по одному

## код (кексты после обновления собирать заново)

| номер | что даёт | коммит | где |
|---|---|---|---|
| 27.12 | запуск: кэш списка режимов | 40a798d | NVRMFB |
| 2026-12-28-1 | запуск: короткий замер частоты экрана | 85a7c38 | NVRM |
| 2026-12-28-2 | запуск: без запроса UUID через PBI | b732e46 | NVRM |
| 2026-12-28-3 | запуск: копия середины картинки | 53a679c | NVRM |
| 2026-12-26-3 | значки Spotlight , PR #756 | 9da3c51 | плагин |
| 2026-12-29-4 | окна не лагают после входа (кэш шейдеров) | e72feb4 | плагин |
| 2027-01-02-1 | imgpark: память картинок используется повторно , оставлено по ощущениям | ac19665 | плагин |
| 2027-01-01-5 | 165 гц без прыжка на 60 при входе (нужен nvfbhz) | a3fed32 | NVRMFB |

- проверить: `git log --oneline my` , коммит на месте ; после установки перезагрузка , картинка есть
- перенести: `git cherry-pick -x КОММИТ` (если уже в ветке после merge , не нужно)
- вернуть NVRM на заводской: `sudo sh ~/nvrmback.sh` (старый скрипт может откатить и соседние кексты , потом проверить их)
- вернуть только imgpark: ~/NVMTLDriver.good , в git: `git revert $(git log -S ipark_take --format=%h -1 -- plugin)`
- вернуть плагин: ~/NVMTLDriver.before (до 29-4) или ~/NVMTLDriver.stock (заводской)
- вернуть NVRMFB: отдельной проверенной команды в журнале нет

## OpenCore и BIOS

- [2026-12-29-2] boot-arg nvrmsettle=0: запуск 25,5 -> 24,5 с ; проверить `nvram boot-args` ; вернуть: убрать из config.plist
- [2026-12-30-1] BIOS , SATA порты 0 , 1 , 2 выключены: 24 -> 20 с ; порт 3 не выключать ; вернуть: включить порты ; после сброса BIOS выключить заново
- [2027-01-01-1] boot-arg nvfbhz=165 и IODisplayModeID 70144 вместо 65536 в com.apple.windowserver plist (оба файла) ; проверить `nvram boot-args` ; вернуть: config.plist.before_nvfbhz2 и *.before_modeid ; вернуть NVRMFB: `sudo sh ~/fbstartback.sh`
- -nvrmnobootscreen [2026-12-26-2] ещё в config.plist , но код после 28-3 его игнорирует

## настройки macOS

### значки приложений в Spotlight [2026-12-26-3]

- что делает: заполняет мелкие уровни у скопированных текстур значков
- после обновления: проверить , есть ли PR #756 в новой версии ; если есть , свой коммит не переносить

### лаг переключения окон [2026-12-24-1]

- что делает: включает настройку драйвера pageoff_unlocked_wait ; по ощущениям лаг был 4-5/10 , стал ~1/10
- проверить: `sysctl debug.nvaccel_pageoff_unlocked_wait` (должно быть 1 ; если такой настройки нет , в новой версии её убрали)
- включить: `sudo sysctl debug.nvaccel_pageoff_unlocked_wait=1`
- выключить: то же с 0 , и убрать автозапуск
- автозапуск: /Library/LaunchDaemons/com.kira.nvfix.plist

```xml
<?xml version="1.0" encoding="UTF-8"?>
<!DOCTYPE plist PUBLIC "-//Apple//DTD PLIST 1.0//EN" "http://www.apple.com/DTDs/PropertyList-1.0.dtd">
<plist version="1.0">
<dict>
	<key>Label</key>
	<string>com.kira.nvfix</string>
	<key>ProgramArguments</key>
	<array>
		<string>/bin/sh</string>
		<string>-c</string>
		<string>for i in $(seq 60); do /usr/sbin/sysctl debug.nvaccel_pageoff_unlocked_wait=1 &amp;&amp; exit 0; sleep 2; done</string>
	</array>
	<key>RunAtLoad</key>
	<true/>
</dict>
</plist>
```

### значки грузятся заново [2026-12-26-1]

- что делает: выключает службу macOS , которая стирала кэш значков без сопряжённых устройств
- проверить: `launchctl print-disabled gui/$(id -u) | grep appplaceholder`
- включить: `launchctl disable gui/$(id -u)/com.apple.appplaceholdersyncd` , перезагрузиться два раза
- вернуть как было: то же с enable
- от драйвера не зависит , проверять после обновления macOS

## убраны герцовки , можно вернуть [2027-01-01-5]

- на 2560x1440 убраны все частоты ниже 165 гц (60 , 120 , 144 и прочие) , остался только 165 ; другие разрешения не трогали
- это делает код dtHidden в NVRMFB , работает только пока задан nvfbhz
- вернуть, вариант 1: `sudo sh ~/fbstartback.sh` и перезагрузка (NVRMFB как до 01.01)
- вариант 2 , без отката кекста: убрать nvfbhz=165 из boot-args в config.plist ; частоты вернутся , но драйвер снова будет стартовать на 60
- вариант 3: git revert коммита "hide slower rates" и пересобрать NVRMFB
