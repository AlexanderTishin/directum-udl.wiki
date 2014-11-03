## UDL_SetupOurFirmConstants
Функция предназначена для отображения диалога, через который можно изменить значения констант в контексте нашей организации.
### Группа: 
UDL. Прочие функции 
### Синтаксис: 
`UDL_SetupOurFirmConstants(
  OurFirmCode: Строка;
  ConstantNames: Строка;
  ConstantCaptions: Строка;
  ConstantTypes: Строка;
  FormCaption: Строка)`
### Параметры: 
* _OurFirmCode_ - Код нашей организации 
* _ConstantNames_ - Список констант. Разделитель "|" 
* _ConstantCaptions_ - Список названий констант. Разделитель "|" 
* _ConstantTypes_ - Список типов. Разделитель "|" 
* _FormCaption_ - Заголовок окна 

### Возвращаемое значение: 
Нет
### Описание: 
Функция отображает диалог, через который можно изменить значения констант в контексте нашей организации. 
### Пример: 
`OurFirmCode  = Object.Requisites(SYSREQ_CODE).AsString
ConstantList = "INTContractEDocReadGroup|INTContractEDocWriteGroup"
LabelList = "Права на просмотр договорных документов|Права на изменение договорных документов"
TypeList = "Аналитика:ГПЛ|Аналитика:ГПЛ"
// Индивидуальные установки системы для %s 
WindowTitle = LoadStringFmt("DIRSTR_333"; "COMMON";ArrayOf(GetRequisiteValueAsString("НОР"; OurFirmCode; SYSREQ_NAME; False)))
UDL_SetupOurFirmConstants(OurFirmCode; ConstantList; LabelList; TypeList; WindowTitle)`