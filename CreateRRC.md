## UDL_CreateRRC
Функция предназначена для создания РКК
### Группа: 
UDL. Канцелярия 
### Синтаксис: 
`UDL_CreateRRC(
  [RRCKind: Строка = 'Входящий'];
  OurFirmCode: Строка;
  RegPlaceCode: Строка;
  EDocID: Целое число;
  RequisitesArray: Вариантный)`
### Параметры: 
* _RRCKind_ - Вид РКК, возможные значения: Входящий, Исходящий, Внутренний 
* _OurFirmCode_ - Код нашей организации 
* _RegPlaceCode_ - Место регистрации 
* _EDocID_ - ИД документа, для которой создается РКК 
* _RequisitesArray_ - Массив значений реквизитов РКК
ArrayOf(
ArrayOf("ИмяРеквизитаРКК1"; "Значение1");
ArrayOf("ИмяРеквизитаРКК2"; "Значение2")
) 

### Возвращаемое значение: 
IReferenceInfo для созданной РКК
### Описание: 
Функция создает РКК
### Пример: 
`RequisitesArray = ArrayOf(
  ArrayOf('ГруппаДел'; LogCode)
)
RRCInfo = UDL_CreateRRC('Внутренний'; OurFirmCode; RegPlaceCode; EDocID; RequisitesArray)`