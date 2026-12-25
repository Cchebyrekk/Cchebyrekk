# Hi, I'm Cheb

English · [Русский](#русский)

I'm a software engineering student building **local AI agents** and **VR tools for everyday computing**. I use AI coding assistants to prototype features, then check how they behave with automated tests and hands-on experiments.

I'm open to paid internships, part-time roles and freelance projects in AI-assisted development, automation and rapid prototyping.

## Selected projects

### [WoRkSpace](https://github.com/Cchebyrekk/WoRkSpace) · A Windows desktop in VR

Arrange virtual monitors around you on a Meta Quest, control them with your hands or controllers, and switch to SteamVR games. One question I explored was how to keep text readable while reducing the delay between a PC rendering a frame and the headset displaying it.

**Godot · GDScript · C++ · OpenXR · SteamVR**

[Frame compositor](https://github.com/Cchebyrekk/WoRkSpace/blob/main/native/steamvr_driver/frame_compositor.cpp) · [Latency experiments (RU)](https://github.com/Cchebyrekk/WoRkSpace/blob/main/docs/game_quality.md)

### [YuiSoul](https://github.com/Cchebyrekk/YuiSoul) · A local voice companion with long-term memory

YuiSoul runs a language model locally and combines semantic search with BM25 to recall facts from past conversations. It accepts voice and text input, asks for approval before changing the desktop, and limits which tools Telegram guests can use.

I use separate evaluations for memory retrieval and agent behavior. This helps distinguish a missed fact from a poor response when the right information was available.

**Python · llama.cpp · faster-whisper · Sentence Transformers · pytest**

[Memory retrieval](https://github.com/Cchebyrekk/YuiSoul/blob/main/scripts/memory/manager.py) · [Evaluation scenarios](https://github.com/Cchebyrekk/YuiSoul/blob/main/evals/scenarios.yaml) · [Guest access tests](https://github.com/Cchebyrekk/YuiSoul/blob/main/tests/test_guests.py)

### [Movie Tracker](https://github.com/Cchebyrekk/homework) · Flask coursework

A personal film journal with reviews, poster uploads and searchable lists. The test suite checks that users can manage their own entries while other accounts cannot read, edit or delete them.

**Python · Flask · SQLite · Jinja · pytest**

[Application tests](https://github.com/Cchebyrekk/homework/blob/main/tests/test_app.py)

---

## Русский

[English](#hi-im-cheb)

Привет, я Cheb. Учусь на программной инженерии, создаю локальных ИИ-агентов и разрабатываю инструменты для работы в VR. Использую ИИ при создании прототипов и проверяю результат с помощью автоматических тестов и практических экспериментов.

Рассматриваю оплачиваемые стажировки, частичную занятость и фриланс в разработке с помощью ИИ, автоматизации и быстром прототипировании.

### Избранные проекты

- **[WoRkSpace](https://github.com/Cchebyrekk/WoRkSpace#русский)** — рабочий стол Windows в Meta Quest. В проекте исследую, как сохранить читаемость текста и сократить задержку передачи кадров. [Результаты замеров](https://github.com/Cchebyrekk/WoRkSpace/blob/main/docs/game_quality.md)
- **[YuiSoul](https://github.com/Cchebyrekk/YuiSoul#русский)** — локальный голосовой собеседник с долговременной памятью. Отдельно проверяю поиск фактов и поведение модели в диалоге. [Сценарии проверок](https://github.com/Cchebyrekk/YuiSoul/blob/main/evals/scenarios.yaml)
- **[Movie Tracker](https://github.com/Cchebyrekk/homework)** — учебный проект на Flask и SQLite. Ведёт личный дневник фильмов с отзывами и постерами. [Тесты разграничения доступа](https://github.com/Cchebyrekk/homework/blob/main/tests/test_app.py)
