# Talking micro:bit / Говорящий micro:bit

A voice assistant on micro:bit V2: the board records your question and speaks the answer; a web page connects it to Gemini.

Голосовой помощник на micro:bit V2: плата записывает вопрос и озвучивает ответ, а веб-страница связывает её с Gemini.

## Запуск / Setup
1. Перетащи `microbit_ai_voice.hex` на диск MICROBIT. / Drag the hex file onto the MICROBIT drive.
2. Открой `index.html` в Chrome или Edge на компьютере. / Open `index.html` in desktop Chrome or Edge.
3. Выбери язык, вставь свой ключ Gemini API, подключи плату. / Pick a language, paste your own API key, connect.
4. Держи логотип или A и говори. / Hold the logo or button A and speak.

**Never commit your API key. Не добавляй свой ключ в репозиторий.**

Сборка / Build: put `main.cpp` into `source/` of [microbit-v2-samples](https://github.com/lancaster-university/microbit-v2-samples), run `python build.py`.
