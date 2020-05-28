Класс описывает начальную школу.

## Атрибуты:

|Тип | Имя | Описание |
| ------------- | ------------- | ------------- |
| String| hasAddress | Адрес|  
| Integer| hasHeight| Высота здания|  
| Integer| hasFloors| Количество этажей|  
| [BuildingSeries](BuildingSeries)| hasBuildingSeries| Серия здания|  
| String| hasBuildingMaterial| Материал из которого построено здание|  
| String| hasTitle| Название детского сада|  
| String| hasWebsite| Веб-сайт|  
| String| hasAmenity| Класс объекта|  
| String| hasBuildingPart| Этот атрибут обозначает часть здания имеющее отличную высоту и/или число этажей от остального здания|  
| String| hasBuildingParts| Используется для описания того, как здание делится на части с различными атрибутами|  
| String| hasDesignedModifed| Какие изменения были внесены в структуру здания при ремонте|  
| [BuildingSeries](BuildingSeries)| desighCodeSPb| Тип здания по классификации Санкт-Петербурга|  

## Проблемы

Обработанные данные лежат тут: https://github.com/inxaoc/cityont-dev/blob/master/conceptual%20data%20model/data/exported%20from%20OSM/kindergartens-geojson.xls

Проблему с данными:
* Amenity содержат тип здания, но там есть больницы, полиция и пр. Значит ли это что данные объекты не являются начальной школой? Тогда их надо оттуда удалить? Выяснить у автора датасета.
* Слишком отрывочное наполнение датасета данными.
* При этом нету действительно полезных данных: кол-во учащихся и пр.