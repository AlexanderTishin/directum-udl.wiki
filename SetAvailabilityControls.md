## UDL_SetAvailabilityControls
Функция предназначена для установки доступности контролов справочника
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_SetAvailabilityControls(
  Record: Вариантный;
  ControlArray: Вариантный;
  [ReadOnly: Логический = True])`
### Параметры: 
* _Record_ - Справочник IReference или ТКЭД IEDocument  
* _ControlArray_ - Массив имен контролов 
* _ReadOnly_ - Условие недоступности контрола 

### Возвращаемое значение:
Нет
### Описание: 
Функция устанавливает доступность контролов справочника
### Пример: 
`Controls = ArrayOf('STcxGrid1'; 'STcxGrid4')
UDL_SetAvailabilityControls(Object; Controls; True)`