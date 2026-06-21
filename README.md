# Проверь своего SEO-подрядчика — диагностика за 3 минуты

> Бесплатный инструмент для владельца бизнеса: авто-проверка технических сигналов сайта (один запрос) + чек-лист доверия. Поймите, честно ли работает SEO-подрядчик, и какие вопросы ему задать. Считается вживую.

[![license](https://img.shields.io/badge/license-MIT-blue.svg)](./LICENSE)

**▶ Use the free online tool: [Проверь своего SEO-подрядчика — диагностика за 3 минуты](https://nepolyakov.ru/tools/contractor-check)** — no install, runs in your browser.

This repository holds the open-source logic behind [Проверь своего SEO-подрядчика — диагностика за 3 минуты](https://nepolyakov.ru/tools/contractor-check), a free marketing-engineering tool by [Nikolai Polyakov](https://nepolyakov.ru/about).

## Reference implementation

The browser logic extracted from the live tool:

```js
(function(){
      "use strict";
      var QUESTIONS = [
        { id:"access", t:"Есть ли у вас личный доступ к Яндекс.Метрике / Google Analytics и Вебмастеру / Search Console?",
          h:"Подрядчик не должен быть единственным владельцем ваших аналитических данных.",
          opts:[ {l:"Да, полный доступ", v:12, c:"ok"}, {l:"Частично", v:4, c:"warn"}, {l:"Нет / не знаю", v:-12, c:"bad"} ] },
        { id:"nonbrand", t:"Показывает ли подрядчик рост небрендового органического трафика, а не только «позиции»?",
          h:"Позиции по брендовым запросам растут сами. Ценность — небрендовый трафик и заявки.",
          opts:[ {l:"Да, регулярно", v:14, c:"ok"}, {l:"Только позиции", v:-6, c:"warn"}, {l:"Не показывает", v:-12, c:"bad"} ] },
        { id:"leads", t:"Связаны ли отчёты с заявками/продажами, а не только с трафиком?",
          h:"Сквозная аналитика отличает результат от «красивых графиков».",
          opts:[ {l:"Да", v:12, c:"ok"}, {l:"Частично", v:3, c:"warn"}, {l:"Нет", v:-8, c:"bad"} ] },
        { id:"bounce", t:"Бывал ли резкий рост трафика при отказах около 100% или странной географии?",
          h:"Классический признак накрутки/ботов ради «галочки» в отчёте.",
          opts:[ {l:"Нет, трафик живой", v:10, c:"ok"}, {l:"Были странности", v:-10, c:"warn"}, {l:"Да, было", v:-16, c:"bad"} ] },
        { id:"links", t:"Использует ли подрядчик массовую закупку дешёвых ссылок или накрутку поведенческих?",
          h:"В 2025–2026 алгоритмы за это штрафуют — риск потери трафика.",
          opts:[ {l:"Нет", v:10, c:"ok"}, {l:"Не знаю", v:-4, c:"warn"}, {l:"Да", v:-16, c:"bad"} ] },
        { id:"guarantee", t:"Обещали ли вам «гарантию ТОП-1» или результат за неделю?",
          h:"Гарантировать позиции в SEO невозможно — это маркер недобросовестности.",
          opts:[ {l:"Нет, объясняют риски", v:10, c:"ok"}, {l:"Обтекаемо", v:-4, c:"warn"}, {l:"Да, гарантировали", v:-12, c:"bad"} ] },
        { id:"contract", t:"В договоре есть измеримые KPI (трафик/заявки), а не размытое «поспособствовать продвижению»?",
          h:"Размытые формулировки защищают подрядчика, а не вас.",
          opts:[ {l:"Да, конкретика", v:10, c:"ok"}, {l:"Размыто", v:-6, c:"warn"}, {l:"Нет / непонятно", v:-10, c:"bad"} ] },
        { id:"worklog", t:"Получаете ли вы понятный список выполненных работ за период?",
          h:"Отчёт «ради найденных ошибок» без перечня работ — повод насторожиться.",
          opts:[ {l:"Да, детально", v:9, c:"ok"}, {l:"Поверхностно", v:-3, c:"warn"}, {l:"Нет", v:-9, c:"bad"} ] },
        { id:"strategy", t:"Объясняет ли подрядчик стратегию под вашу нишу и отвечает ли по делу?",
          h:"Шаблонный подход без погружения = шаблонный результат.",
          opts:[ {l:"Да", v:9, c:"ok"}, {l:"Иногда", v:0, c:"warn"}, {l:"Нет, общие фразы", v:-9, c:"bad"} ] }
      ];

      var MAXPOS = 0, MINNEG = 0;
      QUESTIONS.forEach(function(q){
        var vs = q.opts.map(function(o){ return o.v; });
        MAXPOS += Math.max.apply(null, vs);
        MINNEG += Math.min.apply(null, vs);
      });

      var form = document.getElementById("checklist");
      QUESTIONS.forEach(function(q){
        var wrap = document.createElement("div"); wrap.className = "q";
        var t = document.createElement("div"); t.className = "qt"; t.textContent = q.t; wrap.appendChild(t);
        var opts = document.createElement("div"); opts.className = "opts";
        q.opts.forEach(function(o, i){
          var cell = document.createElement("div"); cell.className = "opt " + o.c;
          var id = q.id + "_" + i;
          var inp = document.createElement("input"); inp.type = "radio"; inp.name = q.id; inp.id = id; inp.value = o.v; inp.setAttribute("data-flag", o.c);
          inp.addEventListener("change", recalc);
          var lab = document.createElement("label"); lab.setAttribute("for", id); lab.textContent = o.l;
          cell.appendChild(inp); cell.appendChild(lab); opts.appendChild(cell);
        });
        wrap.appendChild(opts);
        var h = document.createElement("div"); h.className = "qh"; h.textContent = q.h; wrap.appendChild(h);
        form.appendChild(wrap);
      });

      var resultCard = document.getElementById("resultCard");

      function recalc(){
        var answered = 0, sum = 0, redFlags = [];
        QUESTIONS.forEach(function(q){
          var sel = form.querySelector('input[name="' + q.id + '"]:checked');
          if (!sel) { return; }
          answered++; sum += parseInt(sel.value, 10);
          if (sel.getAttribute("data-flag") === "bad") { redFlags.push(q.t); }
        });

        var bar = document.getElementById("bar"), v = document.getElementById("verdict"), scoreEl = document.getElementById("score");
        if (answered === 0) {
          resultCard.classList.add("hidden");
          bar.style.width = "0"; scoreEl.textContent = "—";
          v.textContent = "Начните отвечать"; v.style.background = "#eee"; v.style.color = "#777";
          return;
        }

        var score = Math.round((sum - MINNEG) / (MAXPOS - MINNEG) * 100);
        if (score < 0) { score = 0; } if (score > 100) { score = 100; }
        var color = score >= 70 ? "var(--ok)" : (score >= 45 ? "var(--warn)" : "var(--bad)");

        scoreEl.textContent = score;
        bar.style.width = score + "%"; bar.style.background = color;

        var label, vd;
        if (score >= 70) { label = "Похоже на добросовестную работу"; vd = "Базовые признаки доверия на месте. Держите доступы у себя и сверяйте отчёты с Метрикой."; }
        else if (score >= 45) { label = "Есть вопросы — нужен разговор"; vd = "Часть сигналов настораживает. Задайте подрядчику уточняющие вопросы по пунктам ниже."; }
        else { label = "Много красных флагов"; vd = "Совокупность признаков говорит о высоком риске. Стоит получить независимый аудит до продления договора."; }
        v.textContent = label; v.style.background = "#fff"; v.style.color = color; v.style.border = "1px solid " + color;

        resultCard.classLis
// …see tool.js
```

## Related tools

- [All marketing engineering tools](https://nepolyakov.ru/tools/)
- [About the author](https://nepolyakov.ru/about) — Nikolai Polyakov

## License

[MIT](./LICENSE) © [Nikolai Polyakov](https://nepolyakov.ru)
