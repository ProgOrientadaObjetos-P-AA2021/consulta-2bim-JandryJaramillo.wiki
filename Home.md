Welcome to the consulta-2bim-JandryJaramillo wiki!

Conceptos y ejemplos de el uso de **Interfaces en Java**.-

**Una interfaz** es similar a una clase abstracta, en la que puede especificar uno o más métodos que no tienen cuerpo. Esos métodos deben ser implementados por una clase para que se definan sus acciones, es decir, en una interfaz se especifica qué se debe hacer, pero no cómo hacerlo. Una vez que se define una interfaz, cualquier cantidad de clases puede implementarla. Además, una clase puede implementar cualquier cantidad de interfaces.

Java proporciona dos palabras reservadas para trabajar con interfaces: **interface e implements**.
**Ejemplo:**

    interface NombreInterfaz {
        ....
    }

**Definición de una interfaz:**

    interface Nave {
        public void moverPosicion (int x, int y);
        public void disparar();
        .....
    }

**Uso de la interfaz definida:**

    public class NaveJugador implements Nave {
        public void moverPosicion (int x, int y) {
            //Implementación del método
            posActualx = posActualx - x;
            posActualy = posActualy - y;
        }

        public void disparar() {
            //Implementación del método
        }

        ...
    }

En conlusión una interfaz en java es como una super clase abstracta de la cual varias clases pueden heredar sus métodos y modificarlos según el criterio del programa y a la vez la clase la puede implementar cualquier cantidad de veces. 

**Bibliografía:**

Rodríguez, Alex. “Para Qué Sirven Las Interfaces Java. Implementar Una Interfaz Del API. Ventajas y Ejemplos Básicos. (CU00697B).” Objetivo... Aprender a Programar, Mar. 2016, [Link1](https://www.aprenderaprogramar.com/index.php?option=com_content&view=article&id=671:para-que-sirven-las-interfaces-java-implementar-una-interfaz-del-api-ventajas-y-ejemplos-basicos-cu00697b&catid=68&Itemid=188) 

Walton, Alex. “Interfaces En Java Con Ejemplos.” Java Desde Cero, 7 May 2020, [Link2](https://javadesdecero.es/intermedio/interfaces-ejemplos/)

Conceptos y ejemplos de la implementación del principio de **Interface segregation**.-

**El Principio de Segregación de Interfaces**, Interface Segregation Principle o ISP, es el cuarto de los principios SOLID de la programación orientada a objetos, este nos dice que:

**Los objetos no deberían verse forzados a depender de interfaces que no utilizan.**

![](https://tech.tribalyte.eu/wp-content/uploads/2018/11/SOLID_I2.jpg)

Esto quiere decir que **ninguna clase debería depender de métodos que no usa**.
Por lo tanto, cuando creemos interfaces que definan comportamientos, es importante estar seguros de que todas las clases que implementen esas interfaces vayan a necesitar y ser capaces de agregar comportamientos a todos los métodos. En caso contrario, es mejor tener varias interfaces más pequeñas.
**Ejemplo:**
    
interfaz Product con varios métodos y un calse CD que hereda de esta...

interface Nave {
    public void moverPosicion (int x, int y);
    public void disparar();
    .....
}


interface Product {
    val name: String
    val stock: Int
    val numberOfDisks: Int
    val releaseDate: Int
        ....
    }

interface Product {
    val name: String
    val stock: Int
    val numberOfDisks: Int
    val releaseDate: Int
    ...
}

class CD : Product {
    ...
}

Se supone que debo implementar todos los métodos en la clase CD pero decido añadir un método más que puede que pueda implementarlo en varias clases ...

Lo más directo sería simplemente añadir la nueva propiedad a la interfaz:

interface Product {
    ...
    val recommendedAge: Int
}

Si en algún caso un CD no ocupa la edad recomendada pues nos lanzara una excepción, entonces le ponemos directamente que nos da error...

class CD : Product {
    ...
    override val recommendedAge: Int
        get() = throw UnsupportedOperationException()
}

La alternativa es segregar las interfaces, y que cada clase utilice las que necesite. Tendríamos por tanto una interfaz nueva:

interface AgeAware {
    val recommendedAge: Int
}

Y ahora nuestra clase DVD implementará las dos interfaces:

class CD : Product {
    ...
}

**class DVD : Product, AgeAware {**
    **...**
**}**

La ventaja de esta solución es que ahora podemos tener código AgeAware, y todas las clases que implementen esta interfaz podrían hacer uso de esta interfaz si es que lo necesitan y si no pues utilizar solo la interfaz Product.

En conclusión se debe hacer el uso correcto de la interfaz y creación de metodos sabiendo que todos pueden ser implementados en las clases que hereden de este para no tener ningun problema y luego crear metodos propios de cada sublcase y no tener ninguna excepción.

**Bibliografía:**

Freire, Alexandre. “▷ 🥇【SOLID】 Principio Segregación De Interfaces - Ejemplos.” Alexandre Freire, 14 Feb. 2021, [Link3](https://alexandrefreire.com/principios-solid/segregacion-interfaces/)

Rebordinos, Monica. “PRINCIPIOS S.O.L.I.D. - INTERFACE SEGREGATION.” Tribalyte Technologies, 20 Nov. 2020, [Link4](https://tech.tribalyte.eu/blog-principios-solid-interface-segregation)