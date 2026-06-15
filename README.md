# домашнее задание по docker и bash

структура проекта:

hw/
  generator/
    dockerfile
    generate.py
  reporter/
    dockerfile
    package.json
    report.js
  data/
  local_data/
  run.sh
  readme.md

как запустить:

1 сборка образов
  ./run.sh build_generator
  ./run.sh build_reporter

2 генерация данных
  ./run.sh run_generator
  после выполнения в папке data/ появится файл data.csv

3 создание отчета
  ./run.sh run_reporter
  после выполнения в папке data/ появится файл report.html

4 просмотр отчета через веб-сервер
  ./run.sh report_server
  сервер запустится на порту 8080

как открыть отчет в github codespaces:

если ты работаешь через github codespaces:
1 запусти команду ./run.sh report_server
2 codespaces автоматически определит что порт 8080 используется
3 появится уведомление a port is ready
4 нажми на уведомление или зайди во вкладку ports в нижней панели
5 найди порт 8080 и нажми на иконку глобуса или скопируй url
6 открой этот url в браузере и добавь /report.html в конец

пример url: https://your-codespace-name-8080.app.github.dev/report.html

если порт не открылся автоматически:
1 зайди во вкладку ports в нижней панели vscode
2 нажми add port и введи 8080
3 измени видимость порта на public если нужно
4 скопируй url и открой в браузере

вспомогательные команды:
  ./run.sh structure         показать структуру файлов
  ./run.sh clear_data        удалить все сгенерированные данные
  ./run.sh inside_generator  проверить что контейнер видит данные
  ./run.sh inside_reporter   проверить что контейнер видит данные
  ./run.sh create_local_data запустить генератор локально без докера

проверка:
1 выполни ./run.sh clear_data чтобы удалить старые данные
2 выполни ./run.sh run_generator - должен создаться data/data.csv
3 выполни ./run.sh run_reporter - должен создаться data/report.html
4 открой report.html через онлайн просмотрщик или через веб-сервер
