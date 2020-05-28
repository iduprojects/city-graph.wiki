Является подклассом [Reference](Reference).

## Подклассы
[CadastreNumber](CadastralNumber) - кадастровый номер, который в свою очередь содержит:
* [CadastralOkrug](CadastralOkrug) - кадастровый округ
* [CadastralDistrict](CadastralDistrict) - кадастровый район
* [CadastralBlock](CadastralBlock) - кадастровый квартал

Каждый из них использует свойства hasClassificationCode:
* hasCode - цифровое значение кода
* hasValue - содержит человеко-читаемое значение кода
Кадастровый номер связан с Кадастровым участком ([CadastralParcel](CadastralParcel)), который в свою очередь может быть связан непосредственно с сооружением, как на схеме ниже:
![](https://github.com/iduprojects/city-graph/blob/master/doc/img/CadasterRegister.png)