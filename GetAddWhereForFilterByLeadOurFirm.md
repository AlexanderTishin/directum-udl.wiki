## UDL_GetAddWhereForFilterByLeadOurFirm
Функция предназначена для получения фильтра справочника по головным нашим организациям пользователя
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetAddWhereForFilterByLeadOurFirm(
  Reference: Вариантный;
  UserID: Целое число;
  OurFirmReqNames: Вариантный)`
### Параметры: 
* _Reference_ - Справочник IReference 
* _UserID_ - ИД пользователя 
* _OurFirmReqNames_ - Массив имен реквизитов типа справочник Наши организации 

### Возвращаемое значение: 
Строка AddWhere для использования в функции ChangeReferenceDataset()
### Описание: 
Функция формирует строку фильтра по головным нашим организациям пользователя
### Пример: 
`User = UDL_GetCurrentUser()
AddWhere = UDL_GetAddWhereForFilterByLeadOurFirm(Object; User.ID; ArrayOf("НашаОрг2"))
ChangeReferenceDataset(""; ""; AddWhere)`