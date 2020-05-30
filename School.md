Является подклассом [EducationalObject](EducationalObject).

## Атрибуты:

|Тип | Имя | Описание |
| ------------- | ------------- | ------------- |
| String| hasPostcode| Почтовый индекс школы|
| String| hasBuildingMaterial| Материал из которого построено здание|
| String| hasTitle| Название школы|
| [BuildingSeries](BuildingSeries)| designCodeSPb| Дизайн здания по классификации Санкт-петербурга|
| String| hasAmenity| Тип школьного учреждения|
| String| hasDesignedModified| Изменения в дизайне после ремонта|
| String| hasPhoneNumber| Номер телефона школы|
| String| hasWebsite| Вебсайт или электронная почта школы|
| String| hasConditionsForWheel| Имеет ли школа условия для маломобильных граждан|
| String| hasSecondTitle| Второе название|
| String| hasBuildingParts| Деление здания на части|
| String| hasArchitectureType| Тип архитектуры|

## Проблемы

* Большинство полей не заполнено. 
* У некоторых объектов класс ОСМ отличается от школы(скорее всего они ими не являются).