## UDL_GetRRCListOnEDoc
Функция предназначена для поиска РКК по документу
### Группа: 
UDL. Канцелярия 
### Синтаксис: 
`UDL_GetRRCListOnEDoc(
  EDocID: Целое число;
  [IsResultCode: Логический = TRUE])`
### Параметры: 
* _EDocID_ - ИД документа 
* _IsResultCode_ - TRUE - если требуется получить код РКК, FALSE - если требуется получить ИД РКК 

### Возвращаемое значение: 
Список IStringList кодов или ИД РКК по документу
### Описание:
Функция ищет РКК по документу
### Пример: 
`EDocID = 147648
RRCList = UDL_GetRRCListOnEDoc(EDocID; TRUE)`