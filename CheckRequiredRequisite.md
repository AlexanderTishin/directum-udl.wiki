## UDL_CheckRequiredRequisite
Функция предназначена для проверки заполненности обязательного реквизита
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_CheckRequiredRequisite(
  RequisiteName: Строка;
  Record: Вариантный)`
### Параметры: 
* _RequisiteName_ - Имя реквизита 
* _Record_ - Справочник IReference или документ IEDocument 

### Возвращаемое значение: 
Нет
### Описание: 
Функция проверяет заполненность обязательного реквизита. В случае если не заполнен реквизит, генерируется исключение
### Пример: 
`UDL_CheckRequiredRequisite("RegisteringContractDocKind"; Object)`