# Канкошев Малик Рустамович

## Лабораторная работа №4

В этой работе я реализовал приложение с нижней навигацией и переходами между фрагментами.
Навигация построена через XML, `NavController` и `BottomNavigationView`, а содержимое экранов выводится через `ComposeView` и composable-функции.

В приложении есть 4 вкладки: `Home`, `Dashboard`, `Notifications` и добавленная мной `Profile`.
Для каждого экрана используется отдельный `Fragment` и отдельный `ViewModel`.

## Краткое объяснение кода

- `MainActivity` связывает нижнее меню с `NavController`.
- `activity_main.xml` содержит `NavHostFragment` и `BottomNavigationView`.
- `mobile_navigation.xml` описывает все экраны и переходы между ними.
- Каждый `Fragment` получает данные из своего `ViewModel` через `LiveData`.
- Интерфейс внутри фрагментов рисуется общей composable-функцией `SectionScreen`.

