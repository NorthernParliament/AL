---
layout: event
title: "Путь Избранного"
slug: path_of_the_chosen
menu_cards:
  - img: "menu.webp"
    from: 1
    to: 2
  - img: "menu1.webp"
    from: 3
    to: 3
  - img: "menu.webp"
    from: 4
    to: 7
chapters:
  - "Небольшое дело"
  - "Жемчужина Императрицы"
  - "В погоне за большими сенсациями"
  - "Планы внутри планов?"
  - "Прелюдия к вечной ночи"
  - "Проект H"
  - "Апостол"
menu_bg: ../../img/bg/bg3.webp
---

<div class="chapter" id="part1"> <!-- начало главы -->
<p class="title-1">Небольшое дело</p>
<img class="pict1" src="../../img/bg/bg10-2.webp" data-bg="../../img/bg/bg10-2.webp" alt="">
{% assign rows = site.data.path_of_the_chosen.part1.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg10-2.webp" %}
{% include break_dark.html %}
{% include location.html lines=site.data.path_of_the_chosen.scenes.black_scene %}
<img class="pict1" src="../../img/bg/c/bg11.webp" data-bg="../../img/bg/c/bg11.webp" alt="">
{% assign rows = site.data.path_of_the_chosen.part1.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg11.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part2"> <!-- начало главы -->
<p class="title-1">Жемчужина Императрицы</p>
{% include location.html lines=site.data.path_of_the_chosen.scenes.black_scene1 %}
{% assign rows = site.data.path_of_the_chosen.part2.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgb.webp" %}
{% include break_light.html %}
<img class="pict1" src="../../img/bg/c/bg5.webp" data-bg="../../img/bg/c/bg5.webp" alt="">
{% assign rows = site.data.path_of_the_chosen.part2.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg5.webp" %}
{% include choice_header.html %}
{% assign rows = site.data.path_of_the_chosen.part2.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg5.webp" bg_overlay="blue-choise" %}
{% assign rows = site.data.path_of_the_chosen.part2.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/c/bg5.webp" bg_overlay="red-choise" %}
</div> <!-- конец главы -->

<div class="chapter" id="part3"> <!-- начало главы -->
<p class="title-1">В погоне за большими сенсациями</p>
{% include location.html lines=site.data.path_of_the_chosen.scenes.black_scene2 %}
<img class="pict1" src="../../img/bg/bg15.webp" data-bg="../../img/bg/bg15.webp" alt="">
{% assign rows = site.data.path_of_the_chosen.part3.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg15.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part4"> <!-- начало главы -->
<p class="title-1">Планы внутри планов?</p>
{% include location.html lines=site.data.path_of_the_chosen.scenes.black_scene3 %}
<img class="pict1" src="../../img/bg/x/bg19-5.webp" data-bg="../../img/bg/x/bg19-5.webp" alt="">
{% assign rows = site.data.path_of_the_chosen.part4.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.path_of_the_chosen.part4.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.path_of_the_chosen.part4.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/x/bg19-5.webp" %}
{% include break_dark.html %}
<img class="pict1" src="../../img/bg/bg4-1.webp" data-bg="../../img/bg/bg4-1.webp" alt="">
{% assign rows = site.data.path_of_the_chosen.part4.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg4-1.webp" bg_overlay="white-full" %}
</div> <!-- конец главы -->

<div class="chapter" id="part5"> <!-- начало главы -->
<p class="title-1">Прелюдия к вечной ночи</p>
{% include location.html lines=site.data.path_of_the_chosen.scenes.black_scene4 %}
<img class="pict1" src="../../img/bg/bg3.webp" data-bg="../../img/bg/bg3.webp" alt="">
{% assign rows = site.data.path_of_the_chosen.part5.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg3.webp" %}
</div> <!-- конец главы -->

<div class="chapter" id="part6"> <!-- начало главы -->
<p class="title-1">Проект H</p>
<img class="pict1" src="../../img/bg/bg4.webp" data-bg="../../img/bg/bg4.webp" alt="">
{% assign rows = site.data.path_of_the_chosen.part6.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg4.webp" bg_overlay="white-full" %}
{% include break_dark.html %}
<div class="image-overlay-container">
    <img class="base-image pict1" src="../../img/bg/y/bg19.webp" alt="">
    <img class="overlay-layer pict1" src="../../img/bg/bgnoise.png" alt="">
</div>
{% assign rows = site.data.path_of_the_chosen.part6.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg19.webp" bg_overlay="noise" %}
{% include choice_header.html %}
{% assign rows = site.data.path_of_the_chosen.part6.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg19.webp" bg_overlay="blue-choise" %}
{% assign rows = site.data.path_of_the_chosen.part6.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg19.webp" bg_overlay="red-choise" %}
{% assign rows = site.data.path_of_the_chosen.part6.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg19.webp" bg_overlay="yellow-choise" %}
{% assign rows = site.data.path_of_the_chosen.part6.chapter6.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/y/bg19.webp" bg_overlay="noise" %}
</div> <!-- конец главы -->

<div class="chapter" id="part7"> <!-- начало главы -->
<p class="title-1">Апостол</p>
<img class="pict1" src="../../img/bg/bg15.webp" data-bg="../../img/bg/bg15.webp" alt="">
{% assign rows = site.data.path_of_the_chosen.part7.chapter1.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg15.webp" %}
{% include break_dark.html %}
{% include location.html lines=site.data.path_of_the_chosen.scenes.black_scene5 %}
<img class="pict1" src="../../img/bg/bg10-2.webp" data-bg="../../img/bg/bg10-2.webp" alt="">
{% assign rows = site.data.path_of_the_chosen.part7.chapter2.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg10-2.webp" %}
{% include break_light.html %}
{% assign rows = site.data.path_of_the_chosen.part7.chapter3.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg10-2.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.path_of_the_chosen.part7.chapter4.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bgb.webp" %}
{% include break_dark.html %}
{% assign rows = site.data.path_of_the_chosen.part7.chapter5.rows %}
{% include dialog.html rows=rows bg_class="table-bg" bg_file="../../img/bg/bg10-2.webp" %}
{% include blackscreen.html lines=site.data.path_of_the_chosen.scenes.black_scene6 %}
</div> <!-- конец главы -->

