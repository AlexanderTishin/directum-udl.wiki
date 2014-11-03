## UDL_GetAddWhereForFilterByConstUserGroup
Функция предназначена для получения фильтра справочника по группам пользователей заданным в константах
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetAddWhereForFilterByConstUserGroup(
  Reference: Вариантный;
  UserID: Целое число;
  ConstNames: Вариантный;
  OurFirmReqNames: Вариантный;
  OrgReqNames: Вариантный)`
### Параметры: 
* _Reference_ - Справочник IReference 
* _UserID_ - ИД пользователя 
* _ConstNames_ - Массив имен констант 
* _OurFirmReqNames_ - Массив имен реквизитов типа справочник Наши организации 
* _OrgReqNames_ - Массив имен реквизитов типа справочник Организация 

### Возвращаемое значение: 
Строка AddWhere для использования в функции ChangeReferenceDataset()
### Описание: 
Функция формирует строку фильтра по группам пользователей заданным в константах.
Если в параметре OurFirmReqNames указаны имена реквизитов, то берутся индивидуальные для нашей организации значения константы.
### Пример: 
`User = UDL_GetCurrentUser()
AddWhere = UDL_GetAddWhereForFilterByConstUserGroup(Object; User.ID; ArrayOf('INTContractEDocReadGroup', 'INTContractEDocWriteGroup', 'INTContractEDocManageGroup'); ArrayOf("НашаОрг2"); "")
ChangeReferenceDataset(""; ""; AddWhere)`