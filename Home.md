Изменяет состояние курсора в разных условиях (навести,нажать и пр)

**Порядок использования:**
1. Установить на главную камеру(-ы) компонент `PhysicsRaycaster`;

![image](https://user-images.githubusercontent.com/31155244/208240862-748864de-3283-44ce-aadd-31b97f085258.png)

2. Реализовать производные `CursorCaller` от [`AbstractCursorCaller`](https://github.com/koliadrot/GameCursor/blob/master/Assets/GameDev/GameCursor/Scripts/AbstractCursorCaller.cs) и настроить смену курсора под свои условия;
3. Создать скриптуемые объекты [`CursorData`](https://github.com/koliadrot/GameCursor/blob/master/Assets/GameDev/GameCursor/Scripts/CursorData.cs) с данными о курсоре;

![image](https://user-images.githubusercontent.com/31155244/208241212-722d86c5-20cc-4180-a073-71cb19362364.png)

3. Установить на сцене [`CursorController`](https://github.com/koliadrot/GameCursor/blob/master/Assets/GameDev/GameCursor/Scripts/CursorController.cs) и подключить камеру с данными курсора по-умолчанию;

![image](https://user-images.githubusercontent.com/31155244/208241175-770efde1-b258-4b6e-87f4-4c74762afea3.png)

4. Имеются готовые шаблоны:
   - [`EnterCursorCaller`](https://github.com/koliadrot/GameCursor/blob/master/Assets/GameDev/GameCursor/Scripts/EnterCursorCaller.cs) - Вызов смены курсора при входе в объект;
   - [`PressDownCursorCaller`](https://github.com/koliadrot/GameCursor/blob/master/Assets/GameDev/GameCursor/Scripts/PressDownCursorCaller.cs) - Вызов смены курсора при нажатии на объект.

* Текущая реализация поддерживает как 3д объекты, так и UI.;
* В проекте имеется демо сцена с презентацией работоспособности механики при наведении курсора и при нажатии;