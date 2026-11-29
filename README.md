<p align="center"><img src="images/equalizer.png" width="426" alt="Логотип Equalizer"></p>

# Инструкция Equalizer

Приложение проверялось на ГУ Jeland J6 (Android 12)

[Скачать APK](https://github.com/plchkn/J6-Equalizer-releases/releases/latest)

## Возможности

- **Регулировка звука.** От 25 Гц до 16 кГц. Для быстрой настройки доступны 5 или 10 полос, для точной — 21.
- **Шесть готовых пресетов:** «Ровный», «Рок», «Поп», «Джаз», «Хип-хоп» и «Мягкий бас».
- **Свои пресеты.** Сохраняйте свои варианты под разными именами и переключайтесь между ними.
- **Автозапуск.** Выбранный пресет можно применять автоматически при запуске головного устройства.
- **Обновления.** Проверяйте и скачивайте новые версии из настроек приложения.

<details>
<summary>Пять оформлений</summary>

### Классический

<img src="images/guide/classic.png" width="326" alt="Классический">

### Современный

<img src="images/guide/modern.png" width="326" alt="Современный">

### Студия

<img src="images/guide/studio.png" width="326" alt="Студия">

### Ночной контур

<img src="images/guide/night.png" width="326" alt="Ночной контур">

### Моно

<img src="images/guide/mono.png" width="326" alt="Моно">
</details>

<details>
<summary>Установка на Jeland J6</summary>

### 1. Включите USB-отладку на ГУ

1. На экране автомобиля откройте **«Автомобиль» → «Система»**. Прокрутите правую часть экрана до блока с версиями.
2. Нажмите **пять раз на заголовок «Версия»** над строкой «Версия ПО». Откроется меню **Engineering**.
3. Выберите **Version information**. PIN-код — последние шесть цифр строки **SOC Version**.
4. Во вкладке **Version information** нажмите **пять раз на APP Version**.
5. Когда появится клавиатура, введите шестизначный сервисный PIN.
6. Откройте **Debug** и включите **Enable ADB**. Это первый переключатель справа.

![Три экрана по порядку. Стрелки показывают заголовок «Версия», строку APP Version и переключатель Enable ADB](images/j6-usb-debug.png)

### 2. Скачайте APK и подключите ноутбук

Скачайте файл **.apk** из [последнего выпуска Equalizer](https://github.com/plchkn/J6-Equalizer-releases/releases/latest). Подключите ноутбук кабелем для передачи данных к **USB-A со значком телефона** под центральной консолью.

<img src="images/j6-usb-port.png" width="510" alt="Стрелка указывает на USB-A со значком телефона в нише под центральной консолью">

### 3. Установите Equalizer через ADB

Скачайте [ADB для своей системы](https://developer.android.com/tools/releases/platform-tools#downloads) и распакуйте архив куда удобно, например в «Загрузки». Откройте распакованную папку **platform-tools**. Найдите в ней файл **adb.exe** (Windows) или **adb** (macOS и Linux). Скопируйте скачанный APK рядом с ним и дайте копии имя **equalizer.apk**.

**Windows**

В папке **platform-tools** нажмите **Alt+D**, введите `cmd` и нажмите **Enter**. Или щёлкните по пустому месту правой кнопкой и выберите **«Открыть в Терминале»**.

В открывшемся окне выполните команду.

```bat
.\adb.exe install -r equalizer.apk
```

<details>
<summary>Показать оба способа в Проводнике</summary>

![Ввод cmd в адресной строке](images/adb-win.png)

![Пункт «Открыть в Терминале»](images/adb-win-menu.png)

</details>

**macOS и Linux**

1. Откройте Терминал. Напечатайте `cd`, поставьте пробел и перетащите **папку platform-tools** из Finder (в Linux — из файлового менеджера) в окно Терминала. После `cd` появится полный путь к вашей папке. Нажмите **Enter**.

   ![Схема macOS. Папку platform-tools перетаскивают из Finder к курсору после cd и пробела в Терминале.](images/adb-mac.png)

2. Вставьте команду и нажмите Enter.

```sh
./adb install -r equalizer.apk
```

Если ГУ запросит разрешение на USB-отладку, нажмите **«Разрешить»**. Если команда завершилась сообщением `unauthorized`, повторите её.

Когда увидите **`Success`**, откройте **Equalizer** в списке приложений автомобиля.

<details>
<summary>Установка с Android-телефона вместо ноутбука</summary>

Скачайте APK на телефон и установите [Bugjaeger](https://play.google.com/store/apps/details?id=eu.sisik.hackendebug). Откройте его, подключите телефон к ГУ через USB OTG и подтвердите доступ на обоих экранах. В Bugjaeger выберите ГУ, откройте **Packages → ⊕** и выберите скачанный APK.

Этот способ описан разработчиком Bugjaeger. На Jeland J6 он отдельно не проверялся. [Пошаговая инструкция с картинками](https://sisik.eu/blog/android/bugjaeger/sideload-apk-files).

</details>
</details>
