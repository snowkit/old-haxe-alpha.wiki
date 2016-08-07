![LuxeEngine Icon](http://luxeengine.com/images/logo.png)
# Что такое LuxeEngine?
Это бесплатный и открытый кроссплатформенный игровой движок для разработки игр для Mac, Windows, Linux, Android, iOS и WebGL. Он базируется на языке программирования Haxe.

Luxe создан на основе **[snow](https://github.com/underscorediscovery/snow)** и использует **[flow](https://github.com/underscorediscovery/flow)** для удобной настройки компиляции. Вы программируете только на Haxe и выпускаете игры на все доступные платформы.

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
Присоединяйтесь на http://snowkit.org. Делитесь вашими проектами, задавайте вопросы и изучайте примеры и гайды на английском языке.

**Пожалуйста, посетите http://snowkit.org для последних новостей и изменениях luxe и других библиотек из snowkit.**

Вы также можете присоединиться к [чату](http://snowkit.org/chat) для общения и помощи.

# Поддержка редакторов кода

Везде, где возможно, присутствует поддержка Luxe.

**[Sublime Text](https://underscorediscovery.github.io/flow/guide/sublimetext.html) (mac/windows/linux)**

![](http://luxeengine.com/docs/images/plugins/sublime.png)

**[Atom](https://atom.io/packages/flow) (mac/windows/linux)**

![](http://luxeengine.com/docs/images/plugins/atom.png)

**[FlashDevelop](https://underscorediscovery.github.io/flow/guide/flashdevelop.html) и [HaxeDevelop](http://www.haxedevelop.org) (только для windows)**

Шаблон здесь [snowkit-fd](https://github.com/Chman/Snowkit-FD), и здесь [ссылка на скачивание](https://github.com/Chman/Snowkit-FD/blob/master/SnowkitTemplate.fdz?raw=true)

![](http://luxeengine.com/docs/images/plugins/fd.png)

(https://github.com/Chman/Snowkit-FD/blob/master/SnowkitTemplate.fdz?raw=true).