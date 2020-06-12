Является подклассом [AuxiliaryTrafficArea](AuxiliaryTrafficArea).

Класс представляет автомобильные заправочные станции (АЗС) — комплекс оборудования на придорожной территории, предназначенный для заправки топливом транспортных средств.

## Подклассы:

* [PetrolFillingStation](PetrolFillingStation) - Бензозаправочная станция
* [AutogasFillingStation](AutogasFillingStation) - Газозаправочная станция
* [ChargingStation](ChargingStation) - Электрозаправка

## Атрибуты:

|Тип | Имя | Описание |
| ------------- | ------------- | ------------- |
| [Agent](Agent) | hasManagingOrganization | Заправка имеет управляющую организацию |
| String | hasTitle | Название заправки |
| String | hasOpeningHours | Часы работы заправки |
| string | hasPhoneNumber | Номер телефона заправки |
| string | hasWebsite | Вебсайт заправки |
| boolean | hasToilets | Заправка имеет в наличии туалет  |
| boolean | hasShop | Заправка имеет в наличии магазин |
| boolean | hasLPGFuel | Заправка имеет сжиженное топливо |
| boolean | hasCarWash | Заправка имеет мойку для  машин |
| boolean | hasOctane_98 | Заправка имеет бензин 98 октан |
| boolean | hasCompressedAir | Заправка имеет устройство с сжатым воздухом |