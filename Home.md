# hsh man page

### **Name**
Shell

### **Sypnosis**
hsh [options] [name]

### **Description**
La Shell es un interprete de lenguaje de comandos que ejecuta comandos leídos de la entrada estandar (del teclado) o de un archivo.

### **Options**
Nothing for this yet...

### **Arguments**
La primera palabra que se introduzca en el prompt va a ser tenida en cuenta por la shell como el comando  e iniciará la busqueda primero en las funciones incorporadas o builtins y luego en los ejecutables que se encuentran en el PATH, si el comando es encontrado, la shell procede a interpretarlo, ya sea una sola palabra o que está acompañada de argumentos como flags o rutas según sea el caso.

### **Signals**
La shell tiene la capacidad de entender algunas señales que se le envían a través de la entrada estandar, y se utilizan normalmente para terminar la interacción. Ctrl + d se usa para cerrar la ejecución de la shell.

### **Prompting**
Cuando la shell se ejecuta interactivamente, muestra el prompt inicial, lo que quiere decir que está lista para leer un comando, una vez se ejecuta, el prompt queda listo para el siguiente comando. Si el comando que se introduce no es encontrado en los ejecutables, se imprime un error y el consecutivo que cuenta el número de comandos ingresados.

### **Builtins Commands**
Son los comandos que trae la shell incorporados, es decir, son funciones que se incluyen en el código y que cuentan con una función específica.

### **Exit**
Causa que la shell salga sin un estado de n. Si se omite n, El estado de salida es el del último comando ejecutado. Se ejecuta una trampa en EXIT antes de que la shell termine.

### **Env**
Al ingresar este comando por la entrada estandar se envía a la salida estandar todas las variables de entorno que existen en el momento en que se hace la ejecución.