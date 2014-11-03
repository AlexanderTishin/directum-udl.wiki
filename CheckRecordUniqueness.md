## UDL_CheckRecordUniqueness
Функция предназначена для проверки единственности записи по значениям определенных реквизитов
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_CheckRecordUniqueness(
  Record: Вариантный;
  RequisiteNameArray: Вариантный)`
### Параметры: 
* _Record_ - Запись справочника, IReference или ТКЭД IEDocument 
* _RequisiteNameArray_ - Массив имен реквизитов, по которым происходит проверка 

### Возвращаемое значение: 
True - если запись единственна, False иначе
### Описание: 
Функция проверяет единственность записи по значениям определенных реквизитов
### Пример: 
`if not UDL_CheckRecordUniqueness(Object; ArrayOf("Contract"))
  // ...
endif`