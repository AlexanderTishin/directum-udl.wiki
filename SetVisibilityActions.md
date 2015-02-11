## UDL_SetVisibilityActions
Функция предназначена для установки видимости действий справочника
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_SetVisibilityActions(
  Record: Вариантный;
  ActionArray: Вариантный;
  [Visible: Логический = True])`
### Параметры: 
* _Record_ - Справочник IReference или ТКЭД IEDocument  
* _ActionArray_ - Массив имен действий
* _Visible_ - Условие видимости действия 
 
### Возвращаемое значение: 
Нет
### Описание: 
Функция устанавливает видимость действий справочника
### Пример: 
`Actions = ArrayOf('ДобавитьСторону'; 'ИзменитьСторону')
  UDL_SetVisibilityActions(Object; Actions ; True)`