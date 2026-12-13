<p align="center">
  <img src="assets/icon.webp" alt="Иконка МантаЧека" width="112" />
</p>

<h1 align="center">МантаЧек</h1>
<p align="center"><strong>Сканируй чек — делись честно</strong></p>
<p align="center">Android-приложение для разделения общего счёта по позициям. Командный учебный проект.</p>

<p align="center">
  <img alt="Android" src="https://img.shields.io/badge/Android-3DDC84?style=flat-square&logo=android&logoColor=172D20" />
  <img alt="Kotlin" src="https://img.shields.io/badge/Kotlin-7F52FF?style=flat-square&logo=kotlin&logoColor=white" />
  <img alt="Jetpack Compose" src="https://img.shields.io/badge/Jetpack_Compose-4285F4?style=flat-square&logo=jetpackcompose&logoColor=white" />
  <img alt="Spring Boot" src="https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=172D20" />
  <img alt="PostgreSQL" src="https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white" />
  <img alt="Figma" src="https://img.shields.io/badge/Figma-29232F?style=flat-square&logo=figma&logoColor=white" />
</p>

<p align="center">
  <a href="https://github.com/t34M4-n3-R4k0V/mantacheck-showcase/releases/latest/download/mantacheck-android.apk"><strong>↓ Скачать «МантаЧек» для Android</strong></a>
  · <a href="https://github.com/t34M4-n3-R4k0V/mantacheck-showcase/releases/latest">Последний релиз</a>
</p>

Кто-то оплатил общий счёт? Отсканируйте чек или добавьте позиции вручную и создайте комнату. Друзья присоединятся по приглашению, отметят свои заказы и увидят, сколько должен каждый.

<p align="center">
  <img src="assets/home.png" alt="Главная со сканированием и списком комнат" width="170" />
  <img src="assets/editor.png" alt="Редактор позиций чека" width="170" />
  <img src="assets/room.png" alt="Комната с участниками и выбором позиций" width="170" />
  <img src="assets/summary.png" alt="Итог с долей каждого участника" width="170" />
</p>

## Как работает приложение

1. Сделайте фото чека, выберите снимок из галереи или введите позиции вручную.
2. Проверьте названия, количество и цены в редакторе.
3. Создайте комнату и отправьте друзьям ссылку или код приглашения.
4. Отметьте свои позиции и откройте итог. Сервер посчитает доли участников.

## Дизайн

Начали с wireframe и зелёной Material 3. Когда сценарий заработал на телефоне, выбрали более заметные оранжевые действия и фиолетовые акценты. Для итоговых макетов собрали тёмную тему Manta Bold с типографикой Onest.

[Как менялся дизайн](design/README.md) · [Схема экранов в Figma](https://www.figma.com/design/GMkBFTMxBaLjMFOCVF4vB2/Mantacheck?node-id=83-230) · [UI-kit в Figma](https://www.figma.com/design/GMkBFTMxBaLjMFOCVF4vB2/Mantacheck?node-id=77-794)

## Технологии

| Часть проекта | Технологии и назначение |
| --- | --- |
| Android | Kotlin, Jetpack Compose, CameraX и Tesseract для распознавания чека |
| Общий модуль | Kotlin Multiplatform, Ktor и kotlinx.serialization для моделей, парсера и работы с API |
| Сервер | Spring Boot, Java, PostgreSQL и REST API |
| Комнаты | WebSocket со STOMP для обновлений, серверный расчёт долей |
| Проверки | Unit-тесты, Roborazzi, серверные интеграционные тесты и GitHub Actions |

## Команда

- **Антон Замышляев** — Android-клиент, дизайн, навигация и тесты интерфейса.
- **Матвей Георгиев** — REST API, база данных и расчёт долей.
- **Георгий Летнев** — WebSocket, синхронизация комнат и тестирование серверных сценариев.

## Схема базы данных

Чек принадлежит пользователю и состоит из строк. Для совместного разделения позиции копируются в комнату. Запись в `participant_items` связывает участника с позицией, долю которой он выбрал.

```mermaid
erDiagram
    USERS ||--o{ CHECKS : "владеет"
    CHECKS ||--o{ CHECK_ITEMS : "содержит"
    USERS ||--o{ PARTICIPANTS : "входит как"
    ROOMS ||--o{ PARTICIPANTS : "объединяет"
    ROOMS ||--o{ ROOM_ITEMS : "содержит"
    PARTICIPANTS ||--o{ PARTICIPANT_ITEMS : "выбирает"
    ROOM_ITEMS ||--o{ PARTICIPANT_ITEMS : "распределяется"
```

## Схема экранов

Схема показывает путь от входа и добавления чека до комнаты и итогов. На снимке — этап сверки экранов со скриншотами Android.

[![Схема экранов МантаЧека](assets/flow.png)](https://www.figma.com/design/GMkBFTMxBaLjMFOCVF4vB2/Mantacheck?node-id=83-230)
