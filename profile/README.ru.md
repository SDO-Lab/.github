<p align="right"><a href="https://github.com/SDO-Lab">English</a> &nbsp;·&nbsp; <strong>Русский</strong></p>

[![SDO Lab · Spiking Digital Organism](https://raw.githubusercontent.com/SDO-Lab/.github/main/profile/sdo-lab.webp)](https://lane.digital-spik-1411.chatgpt.site/)

<p align="center">
  <a href="https://lane.digital-spik-1411.chatgpt.site/#about"><strong>О лаборатории</strong></a> &nbsp;·&nbsp;
  <a href="https://github.com/GitMaxer/lane1beta/blob/main/translations/ru/README.md">Lane 1</a> &nbsp;·&nbsp;
  <a href="https://lane.digital-spik-1411.chatgpt.site/#architecture/answer">Архитектура</a> &nbsp;·&nbsp;
  <a href="https://lane.digital-spik-1411.chatgpt.site/#partnership">Сотрудничество</a>
</p>

## Может ли цифровой организм учиться всю жизнь?

**SDO Lab** — некоммерческая лаборатория искусственного интеллекта. Мы исследуем рекуррентные спайковые сети. Наша цель — создать цифровой организм, который сможет учиться на новом опыте и сохранять уже приобретённые знания.

Мы изучаем, как внутреннее состояние сети влияет на выбор слов. Изменится ли ответ на тот же вопрос, если у сети станет меньше энергии? Может ли такая чувствительность помочь ей адаптироваться к незнакомым условиям и находить неожиданные решения?

## [Lane 1](https://github.com/GitMaxer/lane1beta/blob/main/translations/ru/README.md) · Бета

Lane 1 — первая модель на архитектуре Lane. В записи эксперимента можно по шагам проследить, как формировался один из её ответов.

[![За 34 тика зарегистрирован 701 спайк. Пик в 110 спайков пришёлся на тик 42. Открыть этот момент записи.](https://raw.githubusercontent.com/SDO-Lab/.github/main/profile/trace.ru.svg)](https://lane.digital-spik-1411.chatgpt.site/#lab/42)

На [тике 40](https://lane.digital-spik-1411.chatgpt.site/#lab/40) Lane 1 выбрала `electrical`. Пик активности пришёлся **на два тика позже**. В этот момент зарегистрировано 110 спайков. По записи видно, в каком порядке происходили события. Чтобы выяснить, как активность нейронов повлияла на выбор слова, нужен отдельный эксперимент.

<details>
<summary>Дословный ответ и данные эксперимента</summary>

> **Вопрос**　What do neurons transmit?
>
> **Lane 1**　`electrical... electrical..`

Для записи на CPU использовали компактную конфигурацию из четырёх колонок по 128 нейронов с seed 42. Модель обучили на одной паре «вопрос — ответ» и повторили тот же вопрос. Повторы и пунктуация сохранены. Способность отвечать на новые вопросы в этом опыте не проверяли.

Каждый столбец показывает длину массива `spikes` в записи `type=tick`. Поле `active` указывает, какие колонки наблюдались. Запись охватывает тики 35–68 и завершается с `final.reason = learned_eos`. Токены и итоговый ответ взяты из `choice.piece` и `final.text`.

[Исходные данные](https://lane.digital-spik-1411.chatgpt.site/lane-1-4x128.jsonl) · [Условия записи](https://lane.digital-spik-1411.chatgpt.site/capture.txt) · [Версия кода](https://github.com/GitMaxer/lane1beta/commit/1a055539cb67f38c68f983d349c4dc9464847e33)

</details>

## Присоединиться к исследованию

Как отличить запоминание от обобщения? Как сделать активность нейронов понятнее на экране? Если у вас есть идея эксперимента, вы хотите воспроизвести результат или помочь с кодом и дизайном, будем рады познакомиться.

**[Предложить сотрудничество →](https://lane.digital-spik-1411.chatgpt.site/#partnership)** &nbsp; · &nbsp; [Написать в лабораторию](https://lane.digital-spik-1411.chatgpt.site/#contact) &nbsp; · &nbsp; [Сообщить об ошибке](https://github.com/GitMaxer/lane1beta/issues)
