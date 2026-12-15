# Тестирование в продакшене

[![hexlet-check](https://github.com/ma-us-cyber/qa-engineer-js-from-scratch-project-85/actions/workflows/hexlet-check.yml/badge.svg)](https://github.com/ma-us-cyber/qa-engineer-js-from-scratch-project-85/actions)

Протестируйте проект, который уже работает в продакшене

Учебный проект Хекслета: https://ru.hexlet.io/programs/qa-engineer-js-from-scratch
Как это должно работать: https://codebattle.hexlet.io/

Codebattle — проект Хекслета с открытым исходным кодом. Текущая версия разрабатывается целиком и полностью силами комьюнити. В проекте за несколько лет поучаствовали десятки разработчиков.

Codebattle — игра, в которой два программиста одновременно выполняют одну задачу на разных языках программирования. Кто выполнил быстрее, тот побеждает.
Проще говоря, это площадка, где можно:
- потренироваться писать код на скорость;
- посоревноваться с другом, незнакомым игроком или ботом;
- подсматривать за чужими решениями и учиться на них;
- подниматься в рейтинге, набирая очки за победы.

Играть можно на задачах разной сложности, а законченные партии сохраняются — их можно посмотреть как запись, как будто пересматриваешь видео.

## Стек

- YAML — требования, тест-кейсы, отчёты о прогонах
- Chrome DevTools — Network, Console
- Git / GitHub
- GitHub Issues — баг-репорты

## Установка

<!-- Опишите установку: клонирование, зависимости, переменные окружения -->

```bash
git clone https://github.com/ma-us-cyber/qa-engineer-js-from-scratch-project-85.git
cd qa-engineer-js-from-scratch-project-85
```

## Использование

<!-- Добавьте примеры запуска и запись asciinema — именно это смотрит работодатель -->
Этот репозиторий используется для ручного тестирования работающего сайта . Здесь хранятся чек-листы, тест-кейсы и результаты проверок.
1. Требования описаны в `requirements.yml`.https://github.com/ma-us-cyber/qa-engineer-js-from-scratch-project-85/blob/main/requirements.yml
2. Проверки выполняются по кейсам из `test-cases.yml`.https://github.com/ma-us-cyber/qa-engineer-js-from-scratch-project-85/blob/main/test-cases.yml
3. Результаты прогонов фиксируются в `testing-report.yml`.https://github.com/ma-us-cyber/qa-engineer-js-from-scratch-project-85/blob/main/testing-report.yml
---

<details>
<summary>Автоматические тесты Хекслета</summary>

Тесты запускаются на каждый коммит. За запуск отвечает файл `.github/workflows/hexlet-check.yml` — не удаляйте и не переименовывайте ни его, ни репозиторий.

</details>

## О Хекслете

[Хекслет](https://ru.hexlet.io/) — школа программирования: авторские программы обучения с практикой, поддержкой наставников и реальными проектами, которые остаются в резюме. Этот репозиторий — один из таких проектов.
