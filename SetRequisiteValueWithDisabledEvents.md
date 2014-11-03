## UDL_SetRequisiteValueWithDisabledEvents
Функция предназначена для изменения значения реквизита с отключением событий реквизита
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_SetRequisiteValueWithDisabledEvents(
  Record: Вариантный;
  RequisiteName: Строка;
  [RequisiteValue: Строка = ''])`
### Параметры: 
* _Record_ - Запись справочника или карточка документа IReference или IEDocument  
* _RequisiteName_ - Имя реквизита 
* _RequisiteValue_ - Значение реквизита 

### Возвращаемое значение: 
Нет
### Описание: 
Функция изменяет значение реквизита с отключением событий реквизита
### Пример: 
`UDL_SetRequisiteValueWithDisabledEvents(Object; 'Страна'; RussiaCode)`