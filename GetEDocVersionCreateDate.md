## UDL_GetEDocVersionCreateDate
Функция предназначена для определения даты создания версии документа
### Группа: 
UDL. Работа с документами 
### Синтаксис: 
`UDL_GetEDocVersionCreateDate(
  EDocID: Целое число;
  VersionNumber: Целое число)`
### Параметры: 
* _EDocID_ - ИД документа  
* _VersionNumber_ - Номер версии 

### Возвращаемое значение: 
Дата создания версии электронного документа
### Описание: 
Функция определяет дату создания версии документа по таблице SBEDocProtocol с одним из типов действия (ActionType):
* «3» – Импорт с разблокировкой
* «C» – Создание
* «E» – Изменение
* «I» – Импорт без разблокировки
* «Q» – Восстановление из локальной копии
* «V» – Создание версии
* «Z» – Копирование 

### Пример: 
`EDocument = EDocuments.GetObjectById(EDocInfo.ID)
// получить последнюю версию документа
EDocVersions = EDocument.Versions
EDocVersionsCount = EDocVersions.Count    
EDocVersion = EDocVersions.Values(EDocVersionsCount - 1)
// получить дату создания версии
EDocumentVersionCreateDate = UDL_GetEDocVersionCreateDate(EDocInfo.ID; EDocVersion.Number)`