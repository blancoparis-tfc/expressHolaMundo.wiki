## Crear Node

Vamos a crear el proyecto en node.
```
npm init
```
> Crear el fichero package.json.

## Instalar el paquet de express

Vamos a instalar el proyecto de express.
```
npm install express --save
```
> Si lo que tenemos tener temporalmente, no usaremos el save.

## Página de inicio

Con esta pagina inicializaremos el framework.
```javascript
var express = require('express');
var app = express();

app.get('/',function(req,res){
  res.send('Hola caracola');
});

app.listen(3000,function(){
  console.info('se ha arrancado el servidor en el puerto 3000');
});

```