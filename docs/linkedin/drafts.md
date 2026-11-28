# Черновики постов для LinkedIn

Пять постов о проекте Warren. Каждый дан в двух версиях: русской, чтобы проверить смысл,
и английской, готовой к публикации. Все цифры взяты из журнала разработки (`docs/journal/`).

Ссылки в текст не включены: адрес сайта и репозитория предполагается давать первым
комментарием.

---

## 1. О проекте в целом

### RU

В этом месяце я собирал небольшой проект для портфолио под названием Warren, то есть четыре интерфейсных эксперимента на одном сайте, и в нескольких постах опишу, что было сделано и как, включая ошибки.

Замысел состоял в том, чтобы использовать вместе два фронтенд-фреймворка, Svelte и Solid, взять Figma как источник дизайнерских решений и посмотреть, где каждый из фреймворков действительно подходит лучше. Четыре эксперимента — это путешествие по Солнечной системе с симулятором орбит, глобус, показывающий по данным NOAA, где сейчас полярные сияния, синтезатор в браузере, картинка которого строится из его же звука, и сайт часовой мастерской, которой не существует, с часами, идущими по настоящему времени посетителя.

Несколько цифр описывают результат точнее прилагательных:
• весь собранный сайт весит 840 КБ, из которых 212 КБ занимают шрифты
• исходный код составляет около 7 600 строк
• в сборке один файл изображения, маска суши для глобуса на 37 КБ, потому что планеты, сияния, визуализация звука и часы нарисованы кодом
• сайт статический и работает на обычном виртуальном хостинге без серверной части

Стоит сказать и о том, как это делалось, поскольку это тоже часть эксперимента. Код писал Claude Code в роли инженера-ассистента, а я ставил задачи, выбирал между направлениями, проверял результат в браузере и сообщал, что работает неправильно. Две самые поучительные ошибки проекта были найдены именно так, взглядом на экран, а не тестом, и о них я расскажу отдельно.

Если вы совмещали два фреймворка в одном продукте, мне было бы интересно узнать, что к этому привело и оправдались ли затраты.

#frontend #svelte #solidjs

### EN

This month I have been building a small portfolio project called Warren, which is four interface experiments on one site, and over several posts I will describe what was made and how, including the mistakes.

The idea was to use two frontend frameworks together, Svelte and Solid, with Figma as the source of design decisions, and to see where each framework is actually the better fit. The four experiments are a scroll journey through the Solar System with an orbit simulator, a globe that shows from NOAA data where the aurora is at this moment, a browser synthesizer whose picture is built from its own sound, and a site for a watchmaker that does not exist, with a watch that keeps the visitor's real time.

A few figures describe the result more precisely than adjectives would:
• the whole built site weighs 840 KB, of which 212 KB is fonts
• the source code is about 7,600 lines
• the build contains one image file, a 37 KB land mask for the globe, because the planets, the aurora, the sound visuals and the watch are all drawn by code
• the site is static and runs on ordinary shared hosting with no server-side part

It is worth saying how it was made, because that is part of the experiment too. The code was written by Claude Code acting as an engineering assistant, while I set the tasks, chose between directions, checked the result in the browser and reported what worked incorrectly. The two most instructive bugs in the project were found in exactly that way, by looking at the screen and not by a test, and I will describe them separately.

If you have combined two frameworks in one product, I would be interested to know what led to it and whether the cost was justified.

#frontend #svelte #solidjs

---

## 2. Два фреймворка на одной странице

### RU

Когда речь заходит о двух фронтенд-фреймворках на одной странице, обычно предполагается, что между ними нужен какой-то интеграционный слой. В проекте Warren Svelte и Solid работают вместе на трёх страницах, и связывает их модуль примерно из двадцати строк.

Этот модуль представляет собой обычное наблюдаемое значение с тремя методами, get, set и subscribe, и он не зависит ни от одного из фреймворков. Astro собирает каждую интерактивную часть как независимый «остров», а сборщик выносит общий модуль в отдельный файл, поэтому оба острова получают один и тот же экземпляр.

Вот как это выглядит на странице с полярными сияниями, где Solid рисует глобус и приборы, а Svelte ведёт рассказ и строит графики. Когда читатель доходит до новой главы, Svelte записывает в хранилище, куда смотреть, например «широта 84, ночная сторона», а Solid читает это значение и поворачивает глобус. Данные NOAA запрашиваются один раз и достаются обоим островам.

Стоимость в байтах после сжатия такая:
• рантайм Svelte занимает 18,0 КБ
• рантайм Solid занимает 6,4 КБ
• общий модуль данных занимает 1,5 КБ

Разделение ролей, которое выдержало все четыре эксперимента, оказалось таким: Svelte там, где главное подача, а Solid там, где много значений меняется каждый кадр, потому что сигнал в нём привязан к одному узлу DOM и его обновление не перезапускает компонент.

У подхода есть ограничение, которое проявилось уже после выкладки. Хранилище живёт на уровне модуля, и при переходах между страницами без перезагрузки оно переживает уход со страницы, из-за чего один из экспериментов при повторном входе открывался в уже запущенном состоянии, и состояние пришлось сбрасывать явно.

Из этого я могу заключить, что двум фреймворкам не нужно знать друг о друге, а достаточно нейтрального места, где лежит общее состояние.

Если вы решали похожую задачу иначе, мне было бы интересно узнать, чем закончилось.

#frontend #svelte #solidjs

### EN

When two frontend frameworks share one page, it is usually assumed that some integration layer is needed between them. In the Warren project Svelte and Solid work together on three pages, and what connects them is a module of about twenty lines.

The module is a plain observable value with three methods, get, set and subscribe, and it depends on neither framework. Astro builds each interactive part as an independent island, and the bundler places the shared module in a separate file, so both islands receive the same instance.

Here is how it works on the aurora page, where Solid draws the globe and the instruments while Svelte tells the story and builds the charts. When the reader reaches a new chapter, Svelte writes where to look into the store, for example "latitude 84, night side", and Solid reads that value and turns the globe. The NOAA data is requested once and reaches both islands.

The cost in bytes after compression is as follows:
• the Svelte runtime takes 18.0 KB
• the Solid runtime takes 6.4 KB
• the shared data module takes 1.5 KB

The division of roles that held across the four experiments was Svelte where presentation matters most, and Solid where many values change on every frame, because a signal there is bound to a single DOM node and updating it does not re-run a component.

The approach has a limitation that showed itself only after release. The store lives at module level, and with page transitions that do not reload the document it survives leaving the page, so one of the experiments reopened in an already started state and the state had to be reset explicitly.

From this I can conclude that the two frameworks do not need to know about each other, and a neutral place for the shared state is sufficient.

If you solved a similar problem differently, I would be interested to know how it turned out.

#frontend #svelte #solidjs

---

## 3. Комета, которая прыгала

### RU

В симуляторе орбит из проекта Warren положения тел не анимируются по кругу, а вычисляются по кеплеровым элементам орбит на заданную дату. Всего там 5 610 тел, от планет и кометы Галлея до астероидов и пояса Койпера.

После выкладки я заметил, что комета Галлея перемещается по экрану скачками, хотя планеты ведут себя правильно.

Причина оказалась в решении уравнения Кеплера, которое решается подбором по методу Ньютона. Для почти круговых орбит годится любое разумное начальное приближение, но орбита кометы сильно вытянута, её эксцентриситет равен 0,967, и для таких орбит подбор сходится только при старте с нужной стороны. В коде он всегда начинался с +π, тогда как при отрицательной средней аномалии должен начинаться с −π.

Проверка на 20 000 точек вдоль орбиты показала следующее:
• до исправления решение не сходилось на 35% орбиты
• после исправления невязка по всей орбите стала ниже 10⁻¹²

Планеты ошибка не затрагивала, потому что для их орбит работает другая ветка алгоритма. По той же причине её не поймала ни одна автоматическая проверка, ведь они открывали страницу и смотрели, нет ли ошибок в консоли, а когда комета находится не там, в консоли ничего не появляется.

Остаточная неточность при этом известна и записана. Ближайший перигелий в симуляции приходится на июнь 2061 года, тогда как прогноз даёт 28 июля, и эти полтора месяца за 75 лет объясняются тем, что модель не учитывает притяжение планет.

Из этой истории я могу заключить, что проверка работоспособности программы ничего не говорит о правильности результата, и для численного кода обычно достаточно посчитать невязку на самом неудобном случае, что здесь заняло около двадцати строк.

Если у вас был случай, когда ошибку в расчётах нашли только на глаз, мне было бы интересно о нём узнать.

#frontend #javascript #testing

### EN

In the orbit simulator from the Warren project the bodies are not animated along circles, and their positions are computed from Keplerian orbital elements for a given date. There are 5,610 bodies in total, from the planets and Halley's comet to the asteroids and the Kuiper belt.

After the release I noticed that Halley's comet was moving across the screen in jumps, although the planets behaved correctly.

The cause was in the solution of Kepler's equation, which is found iteratively by Newton's method. For nearly circular orbits any reasonable first guess is suitable, but the comet's orbit is strongly elongated, with an eccentricity of 0.967, and for such orbits the iteration converges only when it starts from the correct side. In the code it always started from +π, while for a negative mean anomaly it has to start from −π.

A check on 20,000 points along the orbit showed the following:
• before the fix the solution did not converge on 35% of the orbit
• after the fix the residual along the whole orbit was below 10⁻¹²

The planets were not affected, because a different branch of the algorithm handles their orbits. For the same reason none of the automated checks caught it, since they opened the page and looked for errors in the console, and nothing appears in the console when a comet is in the wrong place.

The remaining inaccuracy is known and written down. The next perihelion in the simulation falls in June 2061, while the forecast gives 28 July, and that month and a half over 75 years comes from the model ignoring the pull of the planets.

From this I can conclude that checking that a program runs says nothing about whether its result is correct, and for numerical code it is usually sufficient to compute the residual on the most awkward case, which took about twenty lines here.

If you have had a case where an error in calculations was found only by eye, I would be interested to hear about it.

#frontend #javascript #testing

---

## 4. Полярные сияния из открытых данных

### RU

Второй эксперимент проекта Warren задумывался как землетрясения на глобусе, и от этой идеи я отказался ещё до написания кода, поскольку таких визуализаций сделано очень много. Вместо этого были просмотрены открытые источники, не требующие ключа, и из них выбрана модель полярных сияний NOAA.

Первым делом проверялось, может ли браузер запрашивать эти данные напрямую. NOAA отдаёт их с заголовком, разрешающим запросы с любого сайта, поэтому собственный сервер не понадобился и сайт остался статическим.

Сами данные выглядят так:
• сетка 360 × 181, то есть 65 160 точек с вероятностью увидеть сияние над головой
• файл размером 920 КБ, или 154 КБ после сжатия
• модель сияний публикуется примерно каждые пять минут, а солнечный ветер каждую минуту

Сетка плоская, и если просто покрасить ею поверхность глобуса, получается зелёное пятно на карте. Поэтому шейдер читает ту же сетку на десяти прозрачных оболочках над поверхностью, нижние из которых зелёные, а верхние уходят в фиолетовый, и благодаря этому занавес сияния выступает за край планеты. Яркость считается по формуле 1 − exp(−7p), потому что в спокойную ночь максимум вероятности составляет 10–20%, и линейная шкала дала бы почти чёрный глобус.

Поскольку страница зависит от чужого сервера, у неё три уровня работы. Сначала используются живые данные, при их недоступности берётся снимок, сохраняемый при каждой сборке сайта и упакованный по байту на точку, что даёт 100 КБ вместо 920, а если нет и его, показывается глобус без сияния с прямым сообщением об этом. Панель на странице всегда показывает, какой из вариантов сейчас на экране.

Вид страницы во время настоящей магнитной бури остаётся непроверенным, поскольку в дни разработки индекс Kp был равен 2,7, что соответствует спокойной обстановке.

Если вы строили что-то на открытых данных без собственного сервера, мне было бы интересно узнать, какие источники оказались пригодными.

#frontend #opendata #dataviz

### EN

The second experiment in the Warren project was planned as earthquakes on a globe, and I dropped the idea before any code was written, since a great many such visualisations already exist. Open sources that require no key were reviewed instead, and the NOAA aurora model was chosen from among them.

The first thing checked was whether a browser can request this data directly. NOAA serves it with a header that permits requests from any site, so no server of my own was needed and the site stayed static.

The data itself looks like this:
• a grid of 360 × 181, which is 65,160 points holding the probability of seeing aurora overhead
• a file of 920 KB, or 154 KB after compression
• the aurora model is published about every five minutes, and the solar wind every minute

The grid is flat, and simply painting it onto the surface of the globe produces a green stain on a map. The shader therefore reads the same grid on ten transparent shells above the surface, the lower ones green and the upper ones shifting to violet, and this is what makes the curtain of the aurora stand out beyond the edge of the planet. Brightness is computed as 1 − exp(−7p), because on a quiet night the peak probability is 10–20% and a linear scale would give an almost black globe.

Since the page depends on someone else's server, it works at three levels. Live data is used first, and when it is unavailable the page takes a snapshot that is saved at every build of the site and packed at one byte per point, which gives 100 KB in place of 920, and if that is missing as well, the globe is shown without the aurora and with a plain statement of the fact. A panel on the page always shows which of the three is on the screen.

How the page looks during a real geomagnetic storm remains unverified, since the Kp index was 2.7 during development, which corresponds to quiet conditions.

If you have built something on open data without a server of your own, I would be interested to know which sources turned out to be usable.

#frontend #opendata #dataviz

---

## 5. Часы без 3D-модели

### RU

Последний эксперимент проекта Warren — это сайт вымышленной часовой мастерской с конфигуратором, и главный объект на нём, часы, сделан без трёхмерной модели и без фотографий.

Часы представляют собой два рисунка SVG, лицо и оборот, поставленные спиной к спине в трёхмерном пространстве CSS. Толщину корпуса дают семь дисков между ними, сдвинутых на 2 пикселя друг от друга, которые при наклоне складываются в боковую стенку. Стрелки показывают время на устройстве посетителя, причём секундная делает восемь шагов в секунду, как это происходит у механизма с частотой 28 800 полуколебаний в час, а на обороте баланс качается четыре раза в секунду.

Конфигуратор устроен так:
• 4 корпуса, 5 циферблатов, 3 вида стрелок, 3 усложнения, 5 ремешков и 3 размера дают 2 700 сочетаний
• выбранное сочетание записывается в адрес страницы, поэтому ссылка восстанавливает часы вместе с гравировкой
• сервер и база данных для этого не нужны, а значения из адреса проверяются и при ошибке заменяются стандартными

Самая показательная ошибка здесь была визуальной. На экранах с высокой плотностью пикселей часы выглядели размытыми, потому что браузер растрирует слой с трёхмерным преобразованием один раз, в размере CSS, и затем растягивает полученную картинку. Помогло то, что каждая грань верстается втрое крупнее и уменьшается обратно через масштаб, в результате чего в растре оказывается в девять раз больше пикселей.

Код при этом остаётся небольшим: часы занимают 5,8 КБ после сжатия, а конфигуратор 2,4 КБ.

Не проверенным остаётся Safari, где трёхмерные преобразования и фильтры SVG ведут себя иначе, и я считаю это главным риском страницы.

Если вы делали продуктовую визуализацию без 3D-движка, мне было бы интересно узнать, где этот подход перестал работать.

#frontend #svg #css

### EN

The last experiment in the Warren project is a site for a fictional watchmaker with a configurator, and its main object, the watch, is made without a 3D model and without photographs.

The watch consists of two SVG drawings, the face and the back, placed back to back in CSS three-dimensional space. The thickness of the case comes from seven discs between them, set 2 pixels apart, which form a side wall when the watch tilts. The hands show the time on the visitor's device, and the seconds hand takes eight steps a second, as happens in a movement running at 28,800 vibrations per hour, while on the back the balance wheel swings four times a second.

The configurator is arranged as follows:
• 4 cases, 5 dials, 3 styles of hands, 3 complications, 5 straps and 3 sizes give 2,700 combinations
• the chosen combination is written into the page address, so a link restores the watch together with its engraving
• no server or database is needed for this, and the values from the address are validated and replaced with defaults when they are wrong

The most telling bug here was a visual one. On screens with a high pixel density the watch looked blurred, because the browser rasterises a layer with a 3D transform once, at its CSS size, and then stretches the resulting bitmap. What helped was laying out each face three times larger and scaling it back down, which leaves nine times as many pixels in the bitmap.

The code remains small all the same, with the watch taking 5.8 KB after compression and the configurator 2.4 KB.

Safari remains unverified, since 3D transforms and SVG filters behave differently there, and I consider this the main risk of the page.

If you have made a product visualisation without a 3D engine, I would be interested to know where the approach stopped working.

#frontend #svg #css
