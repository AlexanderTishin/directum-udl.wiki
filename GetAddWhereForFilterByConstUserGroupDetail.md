## UDL_GetAddWhereForFilterByConstUserGroupDetail
Функция предназначена для получения фильтра справочника по группам пользователей заданным в индивидуальных для наших организациях константах (по табличному разделу в карточке)
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetAddWhereForFilterByConstUserGroupDetail(
  Reference: Вариантный;
  UserID: Целое число;
  ConstNames: Вариантный;
  OurFirmReqNames: Вариантный;
  OrgReqNames: Вариантный;
  DetailDataSet: Вариантный)`
### Параметры: 
* _Reference_ - Справочник IReference 
* _UserID_ - ИД пользователя 
* _ConstNames_ - Массив имен констант 
* _OurFirmReqNames_ - Массив имен реквизитов типа справочник Наши организации 
* _OrgReqNames_ - Массив имен реквизитов типа справочник Организации 
* _DetailDataSet_ - Детальный раздел справочника IDataSet 

### Возвращаемое значение: 
Строка AddWhere для использования в функции ChangeReferenceDataset()
### Описание: 
Функция формирует строку фильтра по группам пользователей заданным в индивидуальных для наших организациях константах (по табличному разделу в карточке)
### Пример: 
`User = UDL_GetCurrentUser()
AddWhere = UDL_GetAddWhereForFilterByConstUserGroupDetail(Object; User.ID; ArrayOf('INTContractEDocReadGroup', 'INTContractEDocWriteGroup', 'INTContractEDocManageGroup'); ArrayOf("OurFirmT8"); ""; Object.DetailDataSet(8))
ChangeReferenceDataset(""; ""; AddWhere)`