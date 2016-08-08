![LuxeEngine Icon](http://luxeengine.com/images/logo.png)
# Что такое LuxeEngine?
Это бесплатный и открытый кроссплатформенный игровой движок для разработки игр для Mac, Windows, Linux, Android, iOS и WebGL. Он базируется на языке программирования Haxe.

Luxe создан на основе **[snow](https://github.com/underscorediscovery/snow)** и использует **[flow](https://github.com/underscorediscovery/flow)** для удобной настройки компиляции. Вы программируете только на Haxe и выпускаете игры на все доступные платформы.

![](http://luxeengine.com/docs/images/haxe.png)

## Рассмотрим пример
Создание Sprite:

```haxe
var player = new Sprite({
    texture : Luxe.resources.texture('assets/player.png'),
    pos : Luxe.screen.mid,
    depth : 4
});
```

## Коммьюнити
Присоединяйтесь к http://snowkit.org. Делитесь вашими проектами, задавайте вопросы и изучайте примеры и гайды на английском языке.

**Пожалуйста, посетите http://snowkit.org для последних новостей и изменений luxe и других библиотек из snowkit.**

Вы также можете присоединиться к [чату](http://snowkit.org/chat) для общения и помощи.

## Alpha
Пожалуйста, прочтите

Luxe в настоящее время разрабатывается в альфе стадии. Это означает, что могут присутствовать ошибки, нестыковки, а также возможные незначительные изменения API. Однако Alpha по-прежнему считается достаточно стабильной и в настоящее время используется несколькими инструментами и играми.

Присоединяйся к разработке и тестам движка выше.

# Документация
## [Посмотреть документацию по установке](https://github.com/underscorediscovery/luxe/wiki/LuxeEngine-на-русском-языке---Установка)
## [Посмотреть документацию по luxe](https://github.com/underscorediscovery/luxe/wiki/LuxeEngine-на-русском-языке-Пользовательские Гайды)
# Поддержка редакторов кода
Везде, где возможно, присутствует поддержка Luxe.

**[Sublime Text](https://underscorediscovery.github.io/flow/guide/sublimetext.html) (mac/windows/linux)**

![](http://luxeengine.com/docs/images/plugins/sublime.png)

**[Atom](https://atom.io/packages/flow) (mac/windows/linux)**

![](http://luxeengine.com/docs/images/plugins/atom.png)

**[FlashDevelop](https://underscorediscovery.github.io/flow/guide/flashdevelop.html) и [HaxeDevelop](http://www.haxedevelop.org) (только для windows)**

Шаблон здесь [snowkit-fd](https://github.com/Chman/Snowkit-FD), и здесь [ссылка на скачивание](https://github.com/Chman/Snowkit-FD/blob/master/SnowkitTemplate.fdz?raw=true)

![](http://luxeengine.com/docs/images/plugins/fd.png)

# Преимущества
Обратите внимание, есть особенности, которые не перечислены,
ожидающие быть помечены на roadmap.

Данные особенности могут выдавать не то, что вы ожидали.

_design_ : Краткие сведения о системе и ее содержании.
_guide_ : Пользовательские гайды, которые раскрывают особенности подробней.

## **Краткий перечень и цели:**

* Открытость - Свободный код и бесплатность, которое распространяется под MIT license.
* Доступность - Достаточно низкий порог вхождения, легкий для использования API.
* Быстрота - Подходит как и для jam-игр, так и для серьезных проектов, как таковых.
* Документирование - Сосредоточенность на документировании с высокими стандартами.
* Аудио - OpenAL/HowlerJS.
* Рендеринг - WebGL API, одинаковый код на разных платформах.
* Портативность - Написан для портирования, для поддерживания новых платформ.
* Ввод - Низкий уровень, быстрота, базирующаяся на событиях или высокий уровень API для Геймпадов, Сенсорных экранов, Клавиш и Мыши.

## **Геймплей**

* Сцена - Простое и автоматическое управление сценами.
* Столкновение - SAT запросы на столкновения для фигур и лучей.
* Физика - Фреймворки, например, nape.
* Трансформация - Трансформации для позицирования и рендеринга.
* Расчет времени - Управление временной шкалой.
* Таймер - Создание планов выполнения функций и событий во временной шкале [guide](http://luxeengine.com/docs/guide.timers.html)
* Аудио - Легкий для использования, но гибкий аудио api.

# Игры, разработанные на luxe
То есть разработанные или разрабатывающиеся

## **The Westport Independent**
[Новости](https://twitter.com/0010_Games)

[Домашняя страница](http://www.doublezeroonezero.com/westport.html)

![](http://luxeengine.com/docs/images/games/wpi/wpi_logo.png)

## **-Heavier than Air-**
[Лог разработки](http://forums.tigsource.com/index.php?topic=47030.0)

[Страница игры](http://snowkit.org/2015/01/21/heavier-than-air-wip/)

![Heavier than Air](http://luxeengine.com/docs/images/games/hta/1.png)

## **SOIL**
[Новости](http://soil.sudsdev.net/)

[Твиттер](https://twitter.com/JustSuds)

![SOIL](http://luxeengine.com/docs/images/games/soil/soil_ingame.png)

## **Operator Overload**
[Новости](https://twitter.com/bennpowell)

[Страница игры](http://snowkit.org/2016/02/25/luxe-alpha-3-0-bennpowell/)

![Operator Overload](http://luxeengine.com/docs/images/games/eq/eq_menu.png)
