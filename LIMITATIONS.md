# Ограничения / Known limitations

Публичных бинарных выпусков пока нет. Состояние первой внутренней сборки 0.1.0-beta.1.

- В Revit 2025.1 (25.1.0.44) работают выбор стен, план, эскиз и предпросмотр изменений проёмов, шага стоек и узлов. Правки в панели действуют в текущем сеансе. Применение правок панели к модели и полный сценарий типов стен ещё в работе.
- Вкладки «Перекрытия», «Сборки» и «Раскрой» показывают «В разработке».
- Установщик останавливается при активной регистрации Full. Испытания установки и обновления на чистой Windows остаются открытыми.
- Внутренний EXE не имеет цифровой подписи. Контрольная сумма позволяет сверить файл с конкретной сборкой.

## English

No binary release is public yet. These limitations apply to the internal 0.1.0-beta.1 build.

- Revit 2025.1 (25.1.0.44) can display selected walls, plans, wall elevations and previews of opening, stud-spacing and joint changes. Edits are held in the current session. Applying panel edits to the model and the complete wall-type workflow are in development.
- The floors, assemblies and cutting tabs each display “В разработке” (“In development”).
- Setup stops when Full is registered. Clean Windows installation and upgrade qualification are pending.
- The internal installer is unsigned. Its SHA-256 identifies the tested file.
