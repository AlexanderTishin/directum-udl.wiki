## UDL_SetAvailabilityReferenceActions
Функция предназначена для установки доступности действий справочника
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_SetAvailabilityReferenceActions(
  Reference: Вариантный;
  ActionArray: Вариантный;
  [Enabled: Логический = True])`
### Параметры: 
* _Reference_ - Справочник IReference или IEDocument  
* _ActionArray_ - Массив имен действий 
* _Enabled_ - Условие доступности действий 

### Возвращаемое значение: 
Нет
### Описание: 
Функция устанавливает доступность действий справочника
### Пример: 
`// Запретить удаление, копирование и добавление всем   
Actions = ArrayOf('DeleteAction'; 'AddAction'; 'CopyAction')
UDL_SetAvailabilityReferenceActions(Object; Actions ; False)`