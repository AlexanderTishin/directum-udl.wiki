## UDL_GetRecordNameByReferenceParam
Функция предназначена для получения наименования записей справочников по значениям параметра ТМ коллекция записей справочника или запись справочника
### Группа: 
UDL. Работа с типовыми маршрутами и ролями
### Синтаксис: 
`UDL_GetRecordNameByReferenceParam(
  TaskParam: Вариантный)`
### Параметры: 
* _TaskParam_ - Параметр ТМ, IWorkflowParam  
 
### Возвращаемое значение: 
Список из наименований записей справочника, IStringList
### Описание: 
Функция получает наименования записей справочников по значениям параметра ТМ коллекция записей справочника или запись справочника
### Пример: 
`WorkflowParams = Object.WorkFlowParams 
FIO = UDL_GetRecordNameByReferenceParam(WorkflowParams.ValueByName("Согласующие"))`