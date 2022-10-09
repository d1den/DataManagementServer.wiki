**DataManagementServer** представляет собой центральное ядро, обеспечивающее связь плагинов, работающий на основании различных протоколов. Система способна распознавать большое количество сигналов и не требует перенастройки при внедрении в неё нового модуля.

![Concept](https://github.com/d1den/DataManagementServer/blob/master/Img/DmsConceptScheme.png?raw=true)

Плагины взаимодействуют между собой через "каналы" - переменные ядра в оперативной памяти.  

![Concept](https://github.com/d1den/DataManagementServer/blob/master/Img/DmsAppComponentsScheme.png?raw=true)