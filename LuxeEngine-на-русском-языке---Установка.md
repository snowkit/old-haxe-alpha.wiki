## Шаг 1: Убедитесь, что у вас установлен Haxe
![haxe](http://luxeengine.com/docs/images/haxe.png)

**[Установите Haxe 3.2.0+](http://haxe.org/)**

luxe использует современный, высокоуровневый язык программирования и кроссплатформенную утилиту, которая называется Haxe. (На период версии luxe 3.0, следует устанавливать именно [Haxe 3.2.1](http://haxe.org/download/version/3.2.1/))

## Шаг 2: Убедитесь, что у вас правильно установлен Git
![git](http://luxeengine.com/docs/images/github.png)

**[Хостинг luxe находится на Github.com](https://github.com/underscorediscovery/luxe)**

Для того, чтобы использовать luxe версией alpha, следует установить git.
Если он у вас еще не установлен, здесь присутствует инструкция по установке ниже.

## Шаг 3: Установите luxe
![luxesnowflow](http://luxeengine.com/docs/images/deps.png)

### luxe это:
[flow](https://github.com/underscorediscovery/flow) для создания проекта, и [snow](https://github.com/underscorediscovery/snow) для доступа к платформам.

## Автоматическая установка
Попробуйте snowfall, как хороший способ для установки luxe. После того, как все установится, продолжайте читать дальше!

* Наберите это в командной строке `haxelib install snowfall`
* Потом наберите `haxelib run snowfall update luxe`

**[Прочитайте об этом больше](https://snowkit.org/2016/02/17/snowfall/)** (На английском языке). Или наберите `haxelib run snowfall` и узнайте больше опций.

## Проверьте, правильно ли установлен luxe
Простейшим путем будет воспроизведение какого-нибудь теста в веб версии.
Для того, чтобы найти путь к luxe, впишите `haxelib path luxe`

Теперь наберите в командной строке вот это:

* cd /путь, который вы нашли с помощью команды выше/tests/features/draw/
* haxelib run flow run web

У вас должно открыться новое окно в браузере и появиться что-то подобное:

![test](http://luxeengine.com/docs/images/guide.drawing.png)

# Что дальше?
Установив все это дело, дальше идут еще шаги для создания более комфортной работы с luxe. 

* Вы можете или даже должны установить какой-нибудь IDE или редактор кода.
* Установка нативных платформ (mac/windows/linux/ios/android), для этого перейдите к Шагу 4.

### Также (Большая часть информации пока что на английском языке)
* Всегда посещайте http://snowkit.org для последних новостей и новых постов пользователей.
* Вы можете также следить за http://twitter.com/snowkitorg
* Вы можете присоединиться к чату http://snowkit.org/chat
* Вы можете взглянуть на [пользовательские гайды](http://luxeengine.com/docs/guide.html).
* Вы можете посетить [“awesome-snowkit”](https://github.com/anissen/awesome-snowkit), репозиторий с ресурсами для luxe.
* [Дополнительная информация и помощь](http://snowkit.org/2014/10/29/quick-setup-guides-and-help/)

***

## Шаг 4: Настройка нативных платформ.
**Шаг 4.0 - Установите hxcpp**

Впишите `haxelib install hxcpp` (При версии luxe 3.0, вам необходимо написать эту команду `haxelib install hxcpp 3.2.205`)

**Шаг 4.1 - Установите C++**
Для того, чтобы создавать игры и приложения на нативных платформах, вы должны установить C++
* Windows : [Visual C++](https://www.visualstudio.com/en-us/products/visual-studio-community-vs.aspx)
* Linux : GCC/G++
* Mac : [Xcode](https://developer.apple.com/xcode/downloads/) (и утилита командной строки)
* iOS : Xcode, [iOS SDK](https://developer.apple.com/ios/) (идет с Xcode)
* Android : [Android Studio](http://developer.android.com/tools/studio/index.html), [Android NDK](https://developer.android.com/tools/sdk/ndk/index.html), [Продолжите тут](http://snowkit.org/2014/10/29/quick-setup-guides-and-help/#androidspecificsetup)
**Шаг 4.2 - Установки, специфичные только для отдельных платформ**
* Windows - В данный момент установка OpenAL необходима https://www.openal.org/downloads/
* Linux - Некоторые библиотеки необходимы:

**`libgl1-mesa-dev`**

**`libglu1-mesa-dev`**

И OpenAL: **`libopenal-dev`**

[Больше информации](http://snowkit.org/2016/02/15/snow-alpha-2-0-changelog/) (На английском языке)

## Шаг 5: Установка IDE или редактора кода
### Sublime text
Используя плагины в Sublime Text, вы получаете доступ к управлению проектами, их созданию и их воспроизведению, а также к автозавершению кода.

[Прочитайте больше про установку Sublime Text](https://underscorediscovery.github.io/flow/guide/sublimetext.html) (На английском языке)

![](http://luxeengine.com/docs/images/plugins/sublime.png)

### Atom
Создание проекта, завершение кода, листинг ошибок: все это присутствует в Atom.

http://atom.io поддержка размещается менеджером пакетов Atom.

Для большей инструкции посетите ссылки ниже. Вам необходимы оба: flow и haxe для Atom.

http://atom.io/packages/haxe http://atom.io/packages/flow

![](http://luxeengine.com/docs/images/plugins/atom.png)

### Flash Develop или Haxe Develop
Когда вы используете шаблон, вы гарантировано получаете доступ к управлению проектом, ее созданию и воспроизведении, а также к автозавершению кода.

![](http://luxeengine.com/docs/images/plugins/fd.png)

FD шаблон находится на [snowkit-fd](https://github.com/Chman/Snowkit-FD),
и здесь ссылка на его скачку [Скачать](https://github.com/Chman/Snowkit-FD/blob/master/SnowkitTemplate.fdz?raw=true)

**Будьте уверены, что вы прочитали руководство по установке!**

[Прочитайте установку FD или HD для luxe](https://underscorediscovery.github.io/flow/guide/flashdevelop.html)

# Приложение A: Установка git
### **Windows**
Выберите только **одно** из этих опций:

1. Установите [Github для Windows](https://windows.github.com/). Самый легкий способ.
2. Установите cli [msysgit](http://msysgit.github.io/). Проверьте, присутствует ли git в PATH.
3. Установите [cmder](http://gooseberrycreative.com/cmder/).

### **Mac**
Проверьте, установлен ли git, введя `git --version` из `Terminal.app`.

### Установите из homebrew

* Установите [homebrew](http://brew.sh/), если вы это еще не сделали.
* Из `Terminal.app` наберите `brew install git`

### Установите с помощью Github для Mac

* Установите [Github](https://mac.github.com/) для Mac
* Откройте приложение, в меню выберите Preferences -> Advanced -> Install command line tools

### **Linux**
Все зависит от дистрибуции вашего Linux. Используйте ваш любимый пакет-менджер.

Например, на ubuntu 12+ вам нужно ввести `sudo apt-get install git-core`.

## **[Обратно на главную](https://github.com/underscorediscovery/luxe/wiki/LuxeEngine-на-русском-языке---Основное)**