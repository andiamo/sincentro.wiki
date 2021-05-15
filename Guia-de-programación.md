Los pinceles son el aspecto de SINCENTRO que permite modificación dentro del marco existente para obtener trazos completamente distintos a los existentes. Los nuevos pinceles tienen que seguir unas pocas pautas de estructura de código para poder ser incorporados. Como ejemplo, el siguiente es un pincel muy simple que dibuja una línea que pasa por los puntos o toques que definen el trazo del dibujante:

```
var PincelLinea = function(indice, nombre, teclas) { 
  this.indice = indice;
  this.nombre = nombre;
  this.teclas = teclas;
}

PincelLinea.prototype = {  
  nuevoPincel: function() {
    return new PincelLinea(this.indice, this.nombre, this.teclas);
  },
  
  pintar: function(toques, tinta, escala) {
    stroke(tinta);
    strokeWeight(escala);
    let ptoque = null;
    for (let toque of toques) {
      if (distintos(ptoque, toque) && !toque.primero) {        
        line(ptoque.x, ptoque.y, toque.x, toque.y);      
      }
      ptoque = toque;
    }
  }
}
```

En este caso, la clase de este pincel es PincelLinea, y tiene tres parametros basicos: nombre que se utiliza para mostrar el pincel seleccionado en el texto de ayuda, un índice de cero en adelante, y las teclas para seleccionar este pincel. Esta es toda la información requerida para crear el pincel y agregarlo a la lista de pinceles en uso:

```
function cargarPinceles() {
  pinceles = [];
  pinceles.push(new PincelLinea(0, "LIN", ['Q', 'q']));
  ...
}

```

Todo esto está en el archivo [Pinceles.js](https://github.com/codeanticode/sincentro/blob/main/snctr_web/Pinceles.js). Es decir que para implementar un nuevo pincel hay que escribir el código de la clase, y luego asegurarse de que un instancia de dicha clase sea agregada a la lista de pinceles. Esto último tiene que hacerse en el la función [cargarPinceles](https://github.com/codeanticode/sincentro/blob/main/snctr_web/Pinceles.js#L4). Sin embargo el código de la clase puede estar en otro archivo, lo único de lo que hay que prestar atención en ese caso es de agregar el archivo con el código dentro del [index.html](https://github.com/codeanticode/sincentro/blob/main/snctr_web/index.html) para que sea cargado por el navegador web.