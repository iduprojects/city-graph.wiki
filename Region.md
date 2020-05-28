Является подклассом [AdministrativeUnit](AdministrativeUnit).

Класс отражает субъекты Российской Федерации.

## Подклассы:
* [Republic](Republic) - республика
* [Kray](Kray) - край
* [Oblast](Oblast) - область
* [FederalCity](FederalCity) - город федерального значения
* [AutonomousOblast](AutonomousOblast) - автономная область
* [AutonomousOkrug](AutonomousOkrug) - автономный округ, входящий в состав Российской Федерации

## Атрибуты:

|Тип | Имя в онтологии | Описание |
| ------------- | ------------- | ------------- |
| String| hasTitle| Название региона.| 
| String| hascode| Код региона| 
| String| hasAdministrativeCenter| Название столицы региона.| 
| [OKATO](OKATO)| hasOKATO| Данный атрибут ссылается на индивид классификации ОКАТО данного региона.| 
| [OKTMO](OKTMO)| hasOKTMO| Данный атрибут ссылается на индивид классификации ОКТМО данного региона.| 
| [AdministrativeUnit](AdministrativeUnit)| hasNestedOBject | Атрибут ссылается на индивид административно-территориального деления, который входит в данный регион. |
| [AdministrativeUnit](AdministrativeUnit)| includedIn| Атрибут ссылается на индивид административно-территориального деления в который входит данный регион.| 