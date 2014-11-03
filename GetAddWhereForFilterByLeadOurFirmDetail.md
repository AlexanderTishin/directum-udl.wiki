## UDL_GetAddWhereForFilterByLeadOurFirmDetail
Функция предназначена для получения фильтра справочника по головным нашим организациям (в детальном разделе справочника) пользователя 
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetAddWhereForFilterByLeadOurFirmDetail(
  Reference: Вариантный;
  UserID: Целое число;
  OurFirmReqNames: Вариантный;
  DetailDataSet: Вариантный)`
### Параметры: 
* _Reference_ - Справочник IReference 
* _UserID_ - ИД пользователя 
* _OurFirmReqNames_ - Массив имен реквизитов типа справочник Наши организации 
* _DetailDataSet_ - Детальный раздел справочника IDataSet 

### Возвращаемое значение: 
Строка AddWhere для использования в функции ChangeReferenceDataset()
### Описание: 
Функция формирует строку фильтра по головным нашим организациям (в детальном разделе справочника) пользователя
### Пример: 
`User = UDL_GetCurrentUser()
AddWhere = UDL_GetAddWhereForFilterByLeadOurFirmDetail(Object; User.ID; ArrayOf("OurFirmT8"); Object.DetailDataSet(8))
ChangeReferenceDataset(""; ""; AddWhere)`