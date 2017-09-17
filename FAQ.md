## Instalar una dependencia con npm
Para instalar dependencia es necesario conocer el nombre de la librería que se desea instalar. Si se necesita, se puede utilizar la búsqueda del web site de npm (https://www.npmjs.com/search), y una vez se conozca en nombre exacto, utilizar el comando `npm install`. ej:
```sh
npm install uuid
```
instalar la dependencia y guardarla como dependencia de desarrollo
```sh
npm install uuid --save-dev
```
Para más detalles y conocer todas las opciones de `npm install`, visite el siguiente link: https://docs.npmjs.com/cli/install


## mocha
mocha es el framewok de test utilizado para este workshop, para obtener mayor información, revise la documentación oficial de mocha: https://mochajs.org/

## HTTP
Ya que lo que estamos probando son servicios que utilizan `HTTP` como protocolo de comunicación, es importante que tenga buenas bases, sobre el mismo. Wikipedia nos ofrece una buena información: https://es.wikipedia.org/wiki/Protocolo_de_transferencia_de_hipertexto

## Modelo de madures de REST
Sobre este modelo y sus niveles, se puede seguir esta entrada en el blog de Martin Fowler: https://martinfowler.com/articles/richardsonMaturityModel.html


