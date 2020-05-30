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

* Поле 'name' заполнено только у 221-го объекта, следовательно работать с остальными элементами имеет мало смысла.
* В поле 'amenity' указаны такие элементы как kindergarten university и public_building и если найти элементы, они действительно являются не общеобразовательными школами

