Является подклассом [PublicObject](PublicObject).

Класс уличной мебели. 

## Подклассы:
  * [Bench](Bench) - скамьи
  * [VideoCamera](VideoCamera) - Видеокамера
  * [Fence](Fence) - Забор
  * [PublicSign](PublicSign) - Знак
  * [InformationDesk](InformationDesk) - Информационный щит
    * [AdvertisingDesk](AdvertisingDesk) - Рекламный щит
  * [Flowerbed](Flowerbed) - Клумба
  * [BikeParking](BikeParking) - Парковка для велосипедов
  * [PostBox](PostBox) - Почтовый ящик
  * [Installation](Installation) - Скульптура
  * [StreetTable](StreetTable) - Стол
  * [StreetLamp](StreetLamp) - Уличная лампа
  * [TrashBin](TrashBin) - Урна
  * [Fountain](Fountain) - Фонтан
  * [StreetClock](StreetClock) - Часы


## Подкласс [Bench](Bench)
Данный подкласс представляет все скамьи и лавки, относящиеся к городскому благоустройству. Существует формальное разделение скамейки (имеет спинку) и лавки (не имеет спинки). Также скамья может быть стационарной (невозможно перенести без демонтажа), переносная (может быть перенесена), встроенная (например, в остановке). Если скамья не имеет спинки и является лавкой, то можно создать соответствующий экземпляр.