---
layout: event
title: "Тебе, мой Герой"
slug: to_you_my_hero
menu_cards:
  - img: "menu.webp"
    from: 1
    to: 9
  - img: "menu1.webp"
    from: 10
    to: 10
  - img: "menu.webp"
    from: 11
    to: 13
  - img: "menu2.webp"
    from: 14
    to: 15
  - img: "menu3.webp"
    from: 16
    to: 18
  - img: "menu2.webp"
    from: 19
    to: 21
  - img: "menu4.webp"
    from: 22
    to: 23
  - img: "menu5.webp"
    from: 24
    to: 24
  - img: "menu4.webp"
    from: 25
    to: 33
  - img: "menu6.webp"
    from: 34
    to: 36
chapters:
  - "Акт I"
  - "Свет Святого Ириса"
  - "Вылазка „Месектета“"
  - "Аномалия за аномалией"
  - "Странное сочетание"
  - "Сияние Чёрного Солнца"
  - "Короткий путь на занятие"
  - "Первая линия"
  - "Схождение вечных солнц"
  - "Сначала захват, потом расследование"
  - "Многослойная проекция"
  - "За гранью симулякра"
  - "Брошенная перчатка"
  - "Перегруппировка"
  - "Точка сопряжения"
  - "Подкрепление для Сопротивления"
  - "Плывущие рыбы и парящие птицы"
  - "Предводительница Преисподней"
  - "Монахиня, пожирающая грехи"
  - "Нить судьбы"
  - "Искра, породившая пламя"
  - "Продвижение по всем фронтам"
  - "Тактика Антиоха"
  - "Мимикрирующие сущности класса R"
  - "К земле обетованной"
  - "Смысл имени"
  - "Наша третья встреча"
  - "Имя отражает сердце"
  - "Сон во Дворе Фантази"
  - "Снова в сборе"
  - "Пепельный цветок"
  - "Последствия"
  - "Эпилог"
  - "Акт II: Ход чёрных"
  - "Акт II: Ход белых"
  - "Предзнаменование"
menu_bg: ../../img/bg/x/bg35-4.webp
---

<div class="chapter" id="part1"> <!-- начало главы -->
<p class="title-1">Акт I</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene1 %}
<img class="pict1" src="../../img/bg/z/bg8-1.webp" data-bg="../../img/bg/z/bg8-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part1.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg8-1.webp" %}
{% include break_light.html %}
<img class="pict1" src="../../img/bg/x/bg19-5.webp" data-bg="../../img/bg/x/bg19-5.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part1.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
{% include break_light.html %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene2 %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene3 %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part1.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
{% include choice_header.html %}
{% assign rows = site.data.to_you_my_hero.part1.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" bg_overlay="blue-choise" %}
{% assign rows = site.data.to_you_my_hero.part1.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" bg_overlay="red-choise" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/m/bg4.webp" data-bg="../../img/bg/m/bg4.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part1.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/m/bg4.webp" %}
{% include break_light.html %}
<img class="pict1" src="../../img/bg/x/bg34.webp" data-bg="../../img/bg/x/bg34.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part1.chapter7.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg34.webp" %}
<img class="pict1" src="../../img/bg/q/bg28.webp" data-bg="../../img/bg/x/bg34.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part1.chapter8.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg34.webp" %}
{% include break_light.html %}
<img class="pict1" src="../../img/bg/n/bg8.webp" data-bg="../../img/bg/n/bg8.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part1.chapter9.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/n/bg8.webp" %}
{% include choice_header.html %}
{% assign rows = site.data.to_you_my_hero.part1.chapter10.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/n/bg8.webp" bg_overlay="blue-choise" %}
{% assign rows = site.data.to_you_my_hero.part1.chapter11.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/n/bg8.webp" bg_overlay="red-choise" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/y/bg6.webp" data-bg="../../img/bg/y/bg6.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part1.chapter12.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg6.webp" %}
{% include break_dark.html %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene4 %}
<img class="pict1" src="../../img/bg/q/bg29.webp" data-bg="../../img/bg/bgb.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part1.chapter13.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgb.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part2"> <!-- начало главы -->
<p class="title-1">Свет Святого Ириса</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene5 %}
<img class="pict1" src="../../img/bg/i/bg10-1.webp" data-bg="../../img/bg/i/bg10-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part2.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg10-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part2.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg10-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part2.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg10-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part2.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg10-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part2.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg10-1.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part2.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg10-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part2.chapter7.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg10-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part2.chapter8.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg10-1.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part3"> <!-- начало главы -->
<p class="title-1">Вылазка „Месектета“</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene6 %}
<img class="pict1" src="../../img/bg/x/bg19.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part3.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part3.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part3.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part4"> <!-- начало главы -->
<p class="title-1">Аномалия за аномалией</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene7 %}
<img class="pict1" src="../../img/bg/x/bg19-1.webp" data-bg="../../img/bg/x/bg19-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part4.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part4.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part4.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part4.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part5"> <!-- начало главы -->
<p class="title-1">Странное сочетание</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene8 %}
<img class="pict1" src="../../img/bg/x/bg19-1.webp" data-bg="../../img/bg/x/bg19-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part5.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part5.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part5.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part5.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part6"> <!-- начало главы -->
<p class="title-1">Сияние Чёрного Солнца</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene9 %}
<img class="pict1" src="../../img/bg/i/bg6.webp" data-bg="../../img/bg/i/bg6.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part6.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg6.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part7"> <!-- начало главы -->
<p class="title-1">Короткий путь на занятие</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene10 %}
<img class="pict1" src="../../img/bg/c/bg13.webp" data-bg="../../img/bg/c/bg13.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part7.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg13.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part7.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg13.webp" %}
{% include choice_header.html %}
{% assign rows = site.data.to_you_my_hero.part7.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg13.webp" bg_overlay="blue-choise" %}
{% assign rows = site.data.to_you_my_hero.part7.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg13.webp" bg_overlay="red-choise" %}
{% assign rows = site.data.to_you_my_hero.part7.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg13.webp" %}
{% include break_dark.html %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene11 %}
{% assign rows = site.data.to_you_my_hero.part7.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg13.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part8"> <!-- начало главы -->
<p class="title-1">Первая линия</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene12 %}
<img class="pict1" src="../../img/bg/x/bg20.webp" data-bg="../../img/bg/x/bg20.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part8.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg20.webp" %}
<img class="pict1" src="../../img/bg/b/bg5-1.webp" data-bg="../../img/bg/b/bg5-1.webp" alt="">
{% include loc.html td_class="loc" text="База Сопротивления — Линия обороны" %}
{% assign rows = site.data.to_you_my_hero.part8.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/b/bg5-1.webp" %}
{% include break_dark.html %}
{% include loc.html td_class="loc" text="База Сопротивления — Внешние воды" %}
{% assign rows = site.data.to_you_my_hero.part8.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/b/bg5-1.webp" %}
{% include break_dark.html %}
{% include loc.html td_class="loc" text="База Сопротивления — Линия обороны" %}
{% assign rows = site.data.to_you_my_hero.part8.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/b/bg5-1.webp" %}
{% include break_dark.html %}
{% include loc.html td_class="loc" text="База Сопротивления — Внешние воды" %}
{% assign rows = site.data.to_you_my_hero.part8.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/b/bg5-1.webp" %}
{% include break_dark.html %}
{% include loc.html td_class="loc" text="База Сопротивления — Линия обороны" %}
{% assign rows = site.data.to_you_my_hero.part8.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/b/bg5-1.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part9"> <!-- начало главы -->
<p class="title-1">Схождение вечных солнц</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene13 %}
<img class="pict1" src="../../img/bg/u/bg4-1.webp" data-bg="../../img/bg/u/bg4-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part9.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/u/bg4-1.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part10"> <!-- начало главы -->
<p class="title-1">Сначала захват, потом расследование</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene14 %}
<img class="pict1" src="../../img/bg/x/bg35.webp" data-bg="../../img/bg/x/bg35.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part10.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part10.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part11"> <!-- начало главы -->
<p class="title-1">Многослойная проекция</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene15 %}
<img class="pict1" src="../../img/bg/x/bg35.webp" data-bg="../../img/bg/x/bg35.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part11.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part11.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part11.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35.webp" %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene16 %}
{% assign rows = site.data.to_you_my_hero.part11.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part11.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part12"> <!-- начало главы -->
<p class="title-1">За гранью симулякра</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene17 %}
<img class="pict1" src="../../img/bg/x/bg19-1.webp" data-bg="../../img/bg/x/bg19-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part12.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% include loc.html td_class="loc" text="Неизвестное место — Месектет" %}
{% assign rows = site.data.to_you_my_hero.part12.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part12.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% include loc.html td_class="loc" text="??? — Флот Священного Ириса" %}
{% assign rows = site.data.to_you_my_hero.part12.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part12.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_blue.html %}
{% assign rows = site.data.to_you_my_hero.part12.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part13"> <!-- начало главы -->
<p class="title-1">Брошенная перчатка</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene18 %}
<img class="pict1" src="../../img/bg/c/bg4.webp" data-bg="../../img/bg/c/bg4.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part13.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg4.webp" %}
{% include choice_header.html %}
{% assign rows = site.data.to_you_my_hero.part13.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg4.webp" bg_overlay="blue-choise" %}
{% assign rows = site.data.to_you_my_hero.part13.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg4.webp" bg_overlay="red-choise" %}
{% assign rows = site.data.to_you_my_hero.part13.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg4.webp" %}
{% include break_light.html %}
<img class="pict1" src="../../img/bg/y/bg2.webp" data-bg="../../img/bg/y/bg2.webp" alt="">
{% include loc.html td_class="loc" text="Гавань Нью-Йорка — Кабинет" %}
{% assign rows = site.data.to_you_my_hero.part13.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg2.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part14"> <!-- начало главы -->
<p class="title-1">Перегруппировка</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene19 %}
<img class="pict1" src="../../img/bg/x/bg35.webp" data-bg="../../img/bg/x/bg35.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part14.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/x/bg19.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% include loc.html td_class="loc" text="Нормандские острова — Флот Священного Ириса" %}
{% assign rows = site.data.to_you_my_hero.part14.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part14.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part15"> <!-- начало главы -->
<p class="title-1">Точка сопряжения</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene20 %}
<img class="pict1" src="../../img/bg/x/bg35-1.webp" data-bg="../../img/bg/x/bg35-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part15.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35-1.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part15.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35-1.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/x/bg35-2.webp" data-bg="../../img/bg/x/bg35-2.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part15.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35-2.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part15.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35-2.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/x/bg35-1.webp" data-bg="../../img/bg/x/bg35-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part15.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35-1.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part16"> <!-- начало главы -->
<p class="title-1">Подкрепление для Сопротивления</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene21 %}
<img class="pict1" src="../../img/bg/b/bg5-1.webp" data-bg="../../img/bg/b/bg5-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part16.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/b/bg5-1.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/y/bg40.webp" data-bg="../../img/bg/y/bg40.webp" alt="">
{% include loc.html td_class="loc" text="База Сопротивления Железной Крови — Кабинет" %}
{% assign rows = site.data.to_you_my_hero.part16.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg40.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part17"> <!-- начало главы -->
<p class="title-1">Плывущие рыбы и парящие птицы</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene22 %}
<img class="pict1" src="../../img/bg/x/bg35.webp" data-bg="../../img/bg/x/bg35.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part17.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/x/bg19.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% include loc.html td_class="loc" text="Море у берегов Европы — Флот Ле Фантаск" %}
{% assign rows = site.data.to_you_my_hero.part17.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part17.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/z/bg8.webp" data-bg="../../img/bg/z/bg8.webp" alt="">
{% include loc.html td_class="loc" text="Бывшие земли Ириса — Порт Бреста" %}
{% assign rows = site.data.to_you_my_hero.part17.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg8.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part18"> <!-- начало главы -->
<p class="title-1">Предводительница Преисподней</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene23 %}
<img class="pict1" src="../../img/bg/x/bg35.webp" data-bg="../../img/bg/x/bg35.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part18.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35.webp" %}
{% include break_gold.html %}
<img class="pict1" src="../../img/bg/x/bg20.webp" data-bg="../../img/bg/x/bg20.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part18.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg20.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/z/bg8.webp" data-bg="../../img/bg/z/bg8.webp" alt="">
{% include loc.html td_class="loc" text="Бывшие земли Ириса — Окрестности Кана" %}
{% assign rows = site.data.to_you_my_hero.part18.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg8.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/x/bg19.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% include loc.html td_class="loc" text="Бывшие земли Ириса — Сена" %}
{% assign rows = site.data.to_you_my_hero.part18.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/x/bg19-5.webp" data-bg="../../img/bg/x/bg19-5.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part18.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/x/bg19.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% include loc.html td_class="loc" text="Бывшие земли Ириса — Окрестности Руана" %}
{% assign rows = site.data.to_you_my_hero.part18.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
<img class="pict1" src="../../img/bg/q/bg30.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part18.chapter7.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
<img class="pict1" src="../../img/bg/q/bg30-1.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part18.chapter8.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
<img class="pict1" src="../../img/bg/q/bg30.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part18.chapter9.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/q/bg31.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part18.chapter10.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part18.chapter11.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/i/bg6.webp" data-bg="../../img/bg/i/bg6.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part18.chapter12.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg6.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/x/bg19-5.webp" data-bg="../../img/bg/x/bg19-5.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part18.chapter13.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part19"> <!-- начало главы -->
<p class="title-1">Монахиня, пожирающая грехи</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene24 %}
<img class="pict1" src="../../img/bg/x/bg20.webp" data-bg="../../img/bg/x/bg20.webp" alt="">
{% include loc.html td_class="loc" text="Бывшие земли Ириса — Окрестности Нанта" %}
{% assign rows = site.data.to_you_my_hero.part19.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg20.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part19.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg20.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/z/bg8-1.webp" data-bg="../../img/bg/z/bg8-1.webp" alt="">
{% include loc.html td_class="loc" text="Бывшие земли Ириса — Окрестности Бордо" %}
{% assign rows = site.data.to_you_my_hero.part19.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg8-1.webp" %}
{% include break_dark.html %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part19.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg8-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part19.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg8-1.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part20"> <!-- начало главы -->
<p class="title-1">Нить судьбы</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene25 %}
<img class="pict1" src="../../img/bg/x/bg19-1.webp" data-bg="../../img/bg/x/bg19-1.webp" alt="">
{% include loc.html td_class="loc" text="Бывшие земли Королевского Флота — Окрестности порта LD" %}
{% assign rows = site.data.to_you_my_hero.part20.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene26 %}
{% assign rows = site.data.to_you_my_hero.part20.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part20.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
<img class="pict1" src="../../img/bg/q/bg32.webp" data-bg="../../img/bg/x/bg19-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part20.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part20.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-1.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part21"> <!-- начало главы -->
<p class="title-1">Искра, породившая пламя</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene27 %}
<img class="pict1" src="../../img/bg/c/bg4.webp" data-bg="../../img/bg/c/bg4.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part21.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg4.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/y/bg2.webp" data-bg="../../img/bg/y/bg2.webp" alt="">
{% include loc.html td_class="loc" text="Гавань Нью-Йорка — Кабинет" %}
{% assign rows = site.data.to_you_my_hero.part21.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg2.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part21.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg2.webp" %}
{% include choice_header.html %}
{% assign rows = site.data.to_you_my_hero.part21.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg2.webp" bg_overlay="blue-choise" %}
{% assign rows = site.data.to_you_my_hero.part21.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg2.webp" bg_overlay="red-choise" %}
{% assign rows = site.data.to_you_my_hero.part21.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg2.webp" %}
{% include choice_header.html %}
{% assign rows = site.data.to_you_my_hero.part21.chapter7.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg2.webp" bg_overlay="blue-choise" %}
{% assign rows = site.data.to_you_my_hero.part21.chapter8.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg2.webp" bg_overlay="red-choise" %}
{% assign rows = site.data.to_you_my_hero.part21.chapter9.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg2.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part22"> <!-- начало главы -->
<p class="title-1">Продвижение по всем фронтам</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene28 %}
<img class="pict1" src="../../img/bg/x/bg19.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% include loc.html td_class="loc" text="Бывшие земли Ириса — Окрестности Руана" %}
{% assign rows = site.data.to_you_my_hero.part22.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part22.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part22.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part22.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part23"> <!-- начало главы -->
<p class="title-1">Тактика Антиоха</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene29 %}
<img class="pict1" src="../../img/bg/x/bg19-5.webp" data-bg="../../img/bg/x/bg19-5.webp" alt="">
{% include loc.html td_class="loc" text="Бывшие земли Королевского Флота — Море у порта LD" %}
{% assign rows = site.data.to_you_my_hero.part23.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part24"> <!-- начало главы -->
<p class="title-1">Мимикрирующие сущности класса R</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene30 %}
<img class="pict1" src="../../img/bg/x/bg19.webp" data-bg="../../img/bg/x/bg19.webp" alt="">
{% include loc.html td_class="loc" text="Железная Кровь — Устье Эльбы" %}
{% assign rows = site.data.to_you_my_hero.part24.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/z/bg15.webp" data-bg="../../img/bg/z/bg15.webp" alt="">
{% include loc.html td_class="loc" text="Герцогство Железной Крови — ???" %}
{% assign rows = site.data.to_you_my_hero.part24.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part24.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/z/bg15.webp" data-bg="../../img/bg/z/bg15.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part24.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" bg_overlay="dark" %}
{% include break_purple.html %}
{% assign rows = site.data.to_you_my_hero.part24.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" bg_overlay="dark" %}
{% include break_blue.html %}
{% assign rows = site.data.to_you_my_hero.part24.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" bg_overlay="dark" %}
<img class="pict1" src="../../img/bg/x/bg35-3.webp" data-bg="../../img/bg/x/bg35-3.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part24.chapter7.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35-3.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part25"> <!-- начало главы -->
<p class="title-1">К земле обетованной</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene31 %}
<img class="pict1" src="../../img/bg/y/bg42.webp" data-bg="../../img/bg/y/bg42.webp" alt="">
{% include loc.html td_class="loc" text="Командный корабль — Каюта" %}
{% assign rows = site.data.to_you_my_hero.part25.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg42.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part25.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg42.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part25.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg42.webp" %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene32 %}
<img class="pict1" src="../../img/bg/c/bg4.webp" data-bg="../../img/bg/c/bg4.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part25.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg4.webp" %}
{% include break_light.html %}
<div class="image-overlay-container">
    <img class="base-image pict1" src="../../img/bg/c/bg6.webp" alt="">
    <img class="overlay-layer pict1" src="../../img/bg/bgm.png" alt="">
</div>
{% assign rows = site.data.to_you_my_hero.part25.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg memory-segment" bg_file="../../img/bg/c/bg6.webp" %}
{% include break_light.html %}
<div class="image-overlay-container">
    <img class="base-image pict1" src="../../img/bg/n/bg1-2.webp" alt="">
    <img class="overlay-layer pict1" src="../../img/bg/bgm.png" alt="">
</div>
{% assign rows = site.data.to_you_my_hero.part25.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg memory-segment" bg_file="../../img/bg/n/bg1-2.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part25.chapter7.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg4.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part26"> <!-- начало главы -->
<p class="title-1">Смысл имени</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene33 %}
<img class="pict1" src="../../img/bg/x/bg19-5.webp" data-bg="../../img/bg/x/bg19-5.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part26.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
{% include break_dark.html %}
{% include loc.html td_class="loc" text="Особое Зеркальное море — ???" %}
{% assign rows = site.data.to_you_my_hero.part26.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
{% include break_gold.html %}
<img class="pict1" src="../../img/bg/i/bg6.webp" data-bg="../../img/bg/i/bg6.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part26.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg6.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part26.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part26.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg6.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/z/bg15.webp" data-bg="../../img/bg/z/bg15.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part26.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part26.chapter7.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/i/bg6.webp" %}
{% include break_purple.html %}
{% assign rows = site.data.to_you_my_hero.part26.chapter8.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part26.chapter9.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part27"> <!-- начало главы -->
<p class="title-1">Наша третья встреча</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene34 %}
<img class="pict1" src="../../img/bg/bg23-1.webp" data-bg="../../img/bg/bg23-1.webp" alt="">
{% include loc.html td_class="loc" text="Неизвестное местоположение" %}
{% assign rows = site.data.to_you_my_hero.part27.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg23-1.webp" %}
{% include choice_header.html %}
{% assign rows = site.data.to_you_my_hero.part27.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg23-1.webp" bg_overlay="blue-choise" %}
{% assign rows = site.data.to_you_my_hero.part27.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg23-1.webp" bg_overlay="red-choise" %}
{% assign rows = site.data.to_you_my_hero.part27.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg23-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part27.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg23-1.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part27.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg23-1.webp" %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene35 %}
{% assign rows = site.data.to_you_my_hero.part27.chapter7.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg23-1.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part28"> <!-- начало главы -->
<p class="title-1">Имя отражает сердце</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene36 %}
<img class="pict1" src="../../img/bg/z/bg15.webp" data-bg="../../img/bg/z/bg15.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part28.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part28.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgb.webp" bg_overlay="dark" %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene37 %}
{% assign rows = site.data.to_you_my_hero.part28.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgb.webp" bg_overlay="dark" %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene38 %}
{% assign rows = site.data.to_you_my_hero.part28.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgb.webp" bg_overlay="dark" %}
{% include break_light.html %}
<img class="pict1" src="../../img/bg/q/bg31.webp" data-bg="../../img/bg/bgb.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part28.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_gold.html %}
{% assign rows = site.data.to_you_my_hero.part28.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part28.chapter7.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part28.chapter8.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part29"> <!-- начало главы -->
<p class="title-1">Сон во Дворе Фантази</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene39 %}
<img class="pict1" src="../../img/bg/bg23-1.webp" data-bg="../../img/bg/bg23-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg23-1.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/bg23.webp" data-bg="../../img/bg/bg23.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg23.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part29.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgw.webp" bg_overlay="white-full" %}
{% include break_light.html %}
<img class="pict1" src="../../img/bg/n/bg9.webp" data-bg="../../img/bg/n/bg9.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/n/bg9.webp" %}
{% include break_light.html %}
<img class="pict1" src="../../img/bg/q/bg33.webp" data-bg="../../img/bg/bgw.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgw.webp" bg_overlay="white-full" %}
<img class="pict1" src="../../img/bg/q/bg34.webp" data-bg="../../img/bg/bgw.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgw.webp" bg_overlay="white-full" %}
<img class="pict1" src="../../img/bg/q/bg33.webp" data-bg="../../img/bg/bgw.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter7.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgw.webp" bg_overlay="white-full" %}
<img class="pict1" src="../../img/bg/q/bg34.webp" data-bg="../../img/bg/bgw.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter8.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgw.webp" bg_overlay="white-full" %}
<img class="pict1" src="../../img/bg/q/bg33.webp" data-bg="../../img/bg/bgw.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter9.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgw.webp" bg_overlay="white-full" %}
<img class="pict1" src="../../img/bg/q/bg35.webp" data-bg="../../img/bg/bgw.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter10.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgw.webp" bg_overlay="white-full" %}
<img class="pict1" src="../../img/bg/q/bg36.webp" data-bg="../../img/bg/bgw.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter11.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgw.webp" bg_overlay="white-full" %}
{% include break_light.html %}
<img class="pict1" src="../../img/bg/q/bg37.webp" data-bg="../../img/bg/bgw.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part29.chapter12.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgw.webp" bg_overlay="white-full" %}
</div> <!-- конец главы -->

<div class="chapter" id="part30"> <!-- начало главы -->
<p class="title-1">Снова в сборе</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene40 %}
<img class="pict1" src="../../img/bg/x/bg35-3.webp" data-bg="../../img/bg/x/bg35-3.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part30.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35-3.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part31"> <!-- начало главы -->
<p class="title-1">Пепельный цветок</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene41 %}
<img class="pict1" src="../../img/bg/z/bg15.webp" data-bg="../../img/bg/z/bg15.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part31.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part31.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part31.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part31.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/z/bg15.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part32"> <!-- начало главы -->
<p class="title-1">Последствия</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene42 %}
<img class="pict1" src="../../img/bg/x/bg35-4.webp" data-bg="../../img/bg/x/bg35-4.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part32.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg35-4.webp" %}
{% include break_dark.html %}
{% include location.html lines=site.data.to_you_my_hero.scenes.scene43 %}
<img class="pict1" src="../../img/bg/x/bg20.webp" data-bg="../../img/bg/x/bg20.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part32.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg20.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part32.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg memory-segment" bg_file="../../img/bg/x/bg20.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part32.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg20.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part33"> <!-- начало главы -->
<p class="title-1">Эпилог</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene44 %}
<img class="pict1" src="../../img/bg/x/bg20.webp" data-bg="../../img/bg/x/bg20.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part33.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg20.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part33.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg20.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part33.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg20.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/c/bg11.webp" data-bg="../../img/bg/c/bg11.webp" alt="">
{% include loc.html td_class="loc" text="Командный корабль — Кабинет" %}
{% assign rows = site.data.to_you_my_hero.part33.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg11.webp" %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene45 %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene46 %}
</div> <!-- конец главы -->

<div class="chapter" id="part34"> <!-- начало главы -->
<p class="title-1">Акт II: Ход чёрных</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene47 %}
<img class="pict1" src="../../img/bg/bg5-1.webp" data-bg="../../img/bg/bg5-1.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part34.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg5-1.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/y/bg29.webp" data-bg="../../img/bg/y/bg29.webp" alt="">
{% include loc.html td_class="loc" text="Астрариум — Кабинет генерального директора" %}
{% assign rows = site.data.to_you_my_hero.part34.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg29.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part35"> <!-- начало главы -->
<p class="title-1">Акт II: Ход белых</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene48 %}
<img class="pict1" src="../../img/bg/s/bg21.webp" data-bg="../../img/bg/s/bg21.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part35.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/s/bg21.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part35.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/s/bg21.webp" %}
{% include break_light.html %}
<img class="pict1" src="../../img/bg/s/bg22.webp" data-bg="../../img/bg/s/bg22.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part35.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/s/bg22.webp" %}
{% include break_light.html %}
{% assign rows = site.data.to_you_my_hero.part35.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/s/bg22.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part36"> <!-- начало главы -->
<p class="title-1">Предзнаменование</p>
{% include location.html lines=site.data.to_you_my_hero.scenes.scene49 %}
<img class="pict1" src="../../img/bg/y/bg36.webp" data-bg="../../img/bg/y/bg36.webp" alt="">
{% assign rows = site.data.to_you_my_hero.part36.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg36.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/y/bg30.webp" data-bg="../../img/bg/y/bg30.webp" alt="">
{% include loc.html td_class="loc" text="Порт LD — Резиденция губернатора Нила" %}
{% assign rows = site.data.to_you_my_hero.part36.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg30.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part36.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg30.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.to_you_my_hero.part36.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg30.webp" %}
{% include blackscreen.html lines=site.data.to_you_my_hero.scenes.scene50 %}
</div> <!-- конец главы -->

