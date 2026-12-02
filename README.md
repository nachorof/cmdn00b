# 💻 cmdn00b
Guía de comandos básicos en CMD.

## Qué es CMD? Qué puedo hacer con ella? Para qué la necesito?
🎬 [Ver vídeo de demostración en YouTube](https://www.youtube.com/watch?v=dJSYTJMU4GQ)


## 🚀 En marcha ...
Entra en CMD (Pulsa teclas WIN+R y escribe ```cmd``` e Intro)

Debes ver algo como esto:

<img width="704" height="354" alt="image" src="https://github.com/user-attachments/assets/b7d51c10-a4cf-4982-81ed-ebb8513d6889" />

Teclea ```help``` y verás. 


## 🐤 Primeros pasos
### Mostrar por la salida estándar

Ejecuta en la terminal `echo "Hola mundo!"`

Ejecuta `echo %USERNAME%`

### Redirige la salida (Operador '>')

Ejecuta `echo "Hola %USERNAME%" > salida.txt`

### Revisa el contenido de un fichero

Ejecuta `type <fichero.txt>`

## 🧭 Navegación

El prompt indica el directorio en el que estás.

### Listar el contenido del directorio actual

Ejecuta: ```dir```

### Crea carpetas

Crea una: ```mkdir Proyecto```

Crea múltiples: ```mkdir C1,C2,C3,C4,C5```

¿Eres más rápido con el ratón? Lo dudo. Prueba a crear un directorio por cada uno de los compañeros de fila con su nombre. Voilà. 

### Navega por el sistema de archivos

Entra en Proyectos: ```cd P``` **Pulsa tabulador para autocompletado!**
Vuelve al directorio anterior: ```cd ..```

### Borra carpetas
Borra C2: ```rmdir C2```

Verifica el borrado listando los archivos del directorio (ya tú sabes).

## 🗃️ Manipulación de ficheros

### Copia ficheros

Copia salida.txt a C3: ```copy ..\salida.txt C3\.```

Entra en C3 (ya tú sabes) y haz una **copia** de seguridad de salida.txt: ```copy salida.txt salida.txt.bck```

### Mueve ficheros

Dentro de C3 crea una carpeta BACKUP (ya tú sabes) y **mueve** el fichero con extensión bck a ese directorio: ```mv ..\salida.txt.bck .```

### Reto
Borra el directorio C3. ¿Puedes?

Echa un 👀 a la ayuda: ```help rmdir```

## 🍄 Level up

*Quien quiera peces que use help*

Muestra el árbol de directorios de Proyecto.

Muestra el árbol de directorios junto con los ficheros que contiene cada uno.

Copia la carpeta "Proyecto" quedando como "Proyecto-copia".

Borra de un solo comando el directorio Proyecto. 

## 🥇 Pro

Arranca un programa: ```start openoffice```

Crea un fichero odf usando openoffice y guárdalo como "mis_notas.odf". Cierra openoffice con ratón o `Alt + F4`.

Navega en la terminal hasta la carpeta donde hayas guardado tus notas y abre ese fichero: ```start mis_notas.odf```

Crea tres ficheros con extensión txt usando echo (ya tú sabes) y usa un comando para borrar los tres: ```del *.txt```

*You've come far kid. Congrats!* 

## 🪄 Máster

Descarga un fichero: `curl <url_fichero>`

Descromprime un fichero: `tar -xf <fichero.zip>`

**Agradecimientos a Aida y Javier**


