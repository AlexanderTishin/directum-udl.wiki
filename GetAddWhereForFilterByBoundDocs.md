## UDL_GetAddWhereForFilterByBoundDocs
Функция предназначена для получения фильтра по правам на свяазнный электронный документ с учетом замещения
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetAddWhereForFilterByBoundDocs(
  Reference: Вариантный;
  UserID: Целое число;
  EDocReqFieldName: Строка;
  EDocTypeNames: Вариантный;
  EDocIDReqNames: Вариантный)`
### Параметры: 
* _Reference_ - Справочник IReference 
* _UserID_ - ИД пользователя 
* _EDocReqFieldName_ - Имя реквизита в ТКЭД, который ссылается на текущий справочник. 
* _EDocTypeNames_ - Массив имен ТКЭД, для ограничения выбора документов 
* _EDocIDReqNames_ - Массив имен с реквизитами ИД документа, имеет смысл если не задан параметр EDocReqFieldName 

### Возвращаемое значение: 
Строка AddWhere для использования в функции ChangeReferenceDataset()
### Описание: 
Функция формирует строку фильтра по правам на связанный электронный документ с учетом замещения
### Пример: 
`User = UDL_GetCurrentUser()
AddWhere = UDL_GetAddWhereForFilterByBoundDocs(Object; User.ID; "Dogovor"; ArrayOf("ДГД"); "")
ChangeReferenceDataset(""; ""; AddWhere)`