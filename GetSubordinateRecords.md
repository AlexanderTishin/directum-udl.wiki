## UDL_GetSubordinateRecords
Функция предназначена для получения подчиненных по иерархии записей справочника
### Группа: 
UDL. Работа со справочниками и ТКЭД 
### Синтаксис: 
`UDL_GetSubordinateRecords(
  LeaderRecordID: Целое число;
  ReferenceName: Строка;
  LeadRequisiteName: Строка)`
### Параметры: 
* _LeaderRecordID_ - ИД исходной записи справочника 
* _ReferenceName_ - Имя справочника 
* _LeadRequisiteName_ - Имя реквизита, по которому строится иерархия 

### Возвращаемое значение: 
Список с ИД записей справочника, IStringList
### Описание: 
Функция вычисляет все подчиненные по иерархии записи справочника
### Пример: 
`SubordinateContracts = UDL_GetSubordinateRecords(ContractID; "ДГВ"; "Contract")`