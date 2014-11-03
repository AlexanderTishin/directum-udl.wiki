## UDL_SetAvailabilityActions
Функция предназначена для установки доступности действий справочника
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_SetAvailabilityActions(
  Record: Вариантный;
  ActionArray: Вариантный;
  [Enabled: Логический = True])`
### Параметры: 
* _Record_ - Справочник IReference или ТКЭД IEDocument  
* _ActionArray_ - Массив имен действий 
* _Enabled_ - Условие доступности действия 

### Возвращаемое значение: 
Нет
### Описание: 
Функция устанавливает доступность действий справочника
### Пример: 
`Actions = ArrayOf('ДобавитьСторону'; 'ИзменитьСторону')
UDL_SetAvailabilityActions(Object; Actions ; True)`