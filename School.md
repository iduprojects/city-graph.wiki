Является подклассом [EducationalObject](EducationalObject).

## Атрибуты:

|Тип | Имя | Описание |
| ------------- | ------------- | ------------- |
| String| hasAddress| Адрес|
| Integer| hasFloors| Количество этажей|
| [BuildingSeries](BuildingSeries)| hasBuildingSeries| Серия здания|
| String| hasPostcode| Почта|
| String| hasBuildingMaterial| Материал из которого построено здание|
| String| hasTitle| Название|
| [BuildingSeries](BuildingSeries)| designCodeSPb| Классификация здания по Санкт-петербургу|
| String| hasAmenity| ОСМ класс|
| String| hasDesignedModified| Изменения в дизайне после ремонта|
| String| hasPhoneNumber| Номер телефона|
| String| hasWebsite| Вебсайт или электронная почта|
| String| hasConditionsForWheel| Имеет условия для колясок|
| String| hasSecondTitle| Второе название|
| Integer| hasYearConstruct| Дата постройки|
| String| hasBuildingParts| Деление здания на части|
| Integer| hasHeight| Высота|
| String| hasBuildingPart| Части здания с отличающейся высотой|
| String| hasArchitectureType| Тип архитектуры|

## Проблемы

* Большинство полей не заполнено. 
* У некоторых объектов класс ОСМ отличается от школы(скорее всего они ими не являются).