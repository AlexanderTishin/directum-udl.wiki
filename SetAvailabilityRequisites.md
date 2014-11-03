## UDL_SetAvailabilityRequisites
Функция предназначена для установки доступности реквизитов на карточке справочника или документа
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_SetAvailabilityRequisites(
  Record: Вариантный;
  RequisiteArray: Вариантный;
  [CanGUIWrite: Логический = True])`
### Параметры: 
* _Record_ - Запись справочника или карточка документа IReference или IEDocument  
* _RequisiteArray_ - Массив имен реквизитов раздела "Карточка" 
* _CanGUIWrite_ - Условие доступности реквизитов 

### Возвращаемое значение: 
Нет
### Описание: 
Функция устанавливает доступность реквизитов на карточке справочника или документа
### Пример: 
`View = Object.View
if not VarIsClear(View) and InteractiveMode()
  Requisites = ArrayOf('Работник'; 'Работник2'; 'Employee')
  UDL_SetAvailabilityRequisites(Object; Requisites; AvailableContractState)    
endif`