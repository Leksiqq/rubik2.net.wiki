# Демо:Rubik2Console

Приложение **Rubik2Console.exe** демонстрирует использование библиотеки **Net.Leksi.LibRubik2**. При запуске без параметров выводит краткую справку по использованию параметров.
![help](https://github.com/Leksiqq/rubik2.net/assets/103742789/8125f20c-d4e7-4c1f-b913-f934b3575288)

[Вывод инструкции для сборки разобранного кубика](#%D0%B2%D1%8B%D0%B2%D0%BE%D0%B4-%D0%B8%D0%BD%D1%81%D1%82%D1%80%D1%83%D0%BA%D1%86%D0%B8%D0%B8-%D0%B4%D0%BB%D1%8F-%D1%81%D0%B1%D0%BE%D1%80%D0%BA%D0%B8-%D1%80%D0%B0%D0%B7%D0%BE%D0%B1%D1%80%D0%B0%D0%BD%D0%BD%D0%BE%D0%B3%D0%BE-%D0%BA%D1%83%D0%B1%D0%B8%D0%BA%D0%B0)

### Вывод инструкции для сборки разобранного кубика

Запускаем приложение с ключом `-s`, за которым следует в двойных кавычках строка, описывающая начальное состояние кубика. Данная строка должна содержать 24 латинские буквы, обозначающие цвета клеток:

**b** - синий,

**g** - зелёный,

**o** - оранжевый,

**r** - красный,

**w** - белый,

**y** - жёлтый.

Цвета должны быть перечислены в порядке, описанном здесь: [State](State-ru). 
Если использовать другую букву или задать порядок, невозможный в реальности, приложение выдаст ошибку.
Для удобства восприятия строка может содержать пробелы. Например, для состояния:
|![front2](https://github.com/Leksiqq/rubik2.net/assets/103742789/08ea3047-e05e-4221-aa72-576b6696aee7)|![bottom2](https://github.com/Leksiqq/rubik2.net/assets/103742789/4f3fbab7-e6d2-4f33-a3b6-07504127da0d)|![back2](https://github.com/Leksiqq/rubik2.net/assets/103742789/25b0742a-af82-42ab-bfef-0348eeb6878a)|![top2](https://github.com/Leksiqq/rubik2.net/assets/103742789/b880c310-f103-4313-8c89-c1e15a29dbb9)|![right2](https://github.com/Leksiqq/rubik2.net/assets/103742789/ec41858b-dfcf-4dd0-a119-dc20193fec8f)|![left2](https://github.com/Leksiqq/rubik2.net/assets/103742789/9017cbdc-8045-4e3f-b1de-4913729b90de)|
|-|-|-|-|-|-|
|Front|Bottom|Back|Top|Right|Left|

командная строка будет выглядеть: 

_> Rubik2Console -s "goyg byrr bbwb gorg ywrw owyo"_

После запуска получим инструкцию и конечное положение:
![run1](https://github.com/Leksiqq/rubik2.net/assets/103742789/d6d20e5e-e1c5-423b-8c55-453e4cce0f5f)

Можно применить ключ `-v` чтобы выводить состояния после каждого поворота: 
![run2](https://github.com/Leksiqq/rubik2.net/assets/103742789/f7253953-985b-46bb-a0ff-80e38b0001e4)

Каждый поворот в инструкции обозначается `<грань/проекция>:<поворот>`, возможные варианты для граней и проекций описаны здесь: [Face](Face-ru), для поворотов здесь: [Spin](Spin-ru). Следует обратить внимание, что когда речь идёт о грани, мы крутим соответствующий слой, а в случае проекции - поворачиваем кубик целиком.
Например для перехода: 
|![front3](https://github.com/Leksiqq/rubik2.net/assets/103742789/423bf39a-d640-45c6-9888-abed72cabdb9)|![front4](https://github.com/Leksiqq/rubik2.net/assets/103742789/853ffb18-d5d1-43eb-b9a0-fe007626b30d)|
|-|-|

понадобится повернуть проекцию `TopBottom` против часовой стрелки.
![run3](https://github.com/Leksiqq/rubik2.net/assets/103742789/55d408c6-497c-4e33-9a36-8a36b766622c)

