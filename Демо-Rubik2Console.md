# Демо:Rubik2Console

Приложение **Rubik2Console.exe** демонстрирует использование библиотеки **Net.Leksi.LibRubik2**. При запуске без параметров выводит краткую справку по использованию параметров.
![help](https://github.com/Leksiqq/rubik2.net/assets/103742789/8125f20c-d4e7-4c1f-b913-f934b3575288)

### Вывод инструкции для сборки разобранного кубика

Запускаем приложение с ключом `-s`, за которым следует в двойных кавычках строка, описывающая начальное состояние кубика. Данная строка должна содержать 24 латинские буквы, обозначающие цвета клеток:

**b** - синий,

**g** - зелёный,

**o** - оранжевый,

**r** - красный,

**w** - белый,

**y** - жёлтый.

Цвета должны быть перечислены в порядке, описанном здесь: [State](State-ru). 
Для удобства восприятия строка может содержать пробелы. Например, для состояния:
|![front2](https://github.com/Leksiqq/rubik2.net/assets/103742789/08ea3047-e05e-4221-aa72-576b6696aee7)|![bottom2](https://github.com/Leksiqq/rubik2.net/assets/103742789/4f3fbab7-e6d2-4f33-a3b6-07504127da0d)|![back2](https://github.com/Leksiqq/rubik2.net/assets/103742789/25b0742a-af82-42ab-bfef-0348eeb6878a)|![top2](https://github.com/Leksiqq/rubik2.net/assets/103742789/b880c310-f103-4313-8c89-c1e15a29dbb9)|![right2](https://github.com/Leksiqq/rubik2.net/assets/103742789/ec41858b-dfcf-4dd0-a119-dc20193fec8f)|![left2](https://github.com/Leksiqq/rubik2.net/assets/103742789/9017cbdc-8045-4e3f-b1de-4913729b90de)|
|-|-|-|-|-|-|
|Front|Bottom|Back|Top|Right|Left|

командная строка будет выглядеть: 

_> Rubik2Console -s "goyg byrr bbwb gorg ywrw owyo"_

После запуска получим инструкцию и конечное положение:
![run1](https://github.com/Leksiqq/rubik2.net/assets/103742789/ad2ef766-6cdb-4108-86b1-2d21e73b5330)


