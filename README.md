# 💻 cmdn00b
Guía de comandos básicos en CMD.

## Qué es CMD? Qué puedo hacer con ella? Para qué la necesito?
🎬 [Ver vídeo de demostración en YouTube](https://www.youtube.com/watch?v=dJSYTJMU4GQ)


## 🚀 En marcha ...
Abre una terminal (Teclea WIN+R y escribe ```cmd``` e Intro)

Debes ver algo como esto:

<img width="704" height="354" alt="image" src="https://github.com/user-attachments/assets/b7d51c10-a4cf-4982-81ed-ebb8513d6889" />

Teclea ```help``` para obtener un listado de comandos. 


## 🐤 Primeros pasos
### Mostrar por la salida estándar

Ejecuta en la terminal `echo Hola mundo!`

Ejecuta `echo %USERNAME%`

### Redirige la salida (Operador '>')

Ejecuta `echo hola %USERNAME% > salida.txt`

### Revisa el contenido de un fichero

Ejecuta `type salida.txt`

## 🧭 Navegación

El prompt indica el directorio en el que estás.

### Listar el contenido del directorio actual

Ejecuta: ```dir```

### Crea carpetas

Crea un directorio: ```mkdir Proyecto```

Crea múltiples directorios con un comando: ```mkdir C1, C2, C3, C4, C5``` 

### Navega por el sistema de archivos

Entra en el directorio Proyecto (usa el **tabulador** para **autocompletar**): ```cd Proyecto``` 
Vuelve al directorio anterior: ```cd ..``` . Observa que `..` referencia al directorio padre y `.` al directorio actual. 

### Borra carpetas
Borra C2: ```rmdir C2```

Verifica el borrado listando los archivos del directorio (ya tú sabes).

## 🗃️ Manipulación de ficheros

### Copia ficheros

Copia salida.txt a C3: ```copy salida.txt C3\```

Entra en C3 (ya tú sabes) y haz una **copia** de seguridad de salida.txt: ```copy salida.txt salida.txt.bck```

### Mueve ficheros

Dentro de C3 crea una carpeta BACKUP (ya tú sabes) y **mueve** el fichero con extensión bck a ese directorio: ```move salida.txt.bck BACKUP\```

### Reto
Borra el directorio C3. ¿Puedes?

Echa un 👀 a la ayuda: ```help rmdir``` o también: ```rmdir \?```

## 🍄 Level up

*Quien quiera peces que use help*

Muestra el árbol de directorios de Proyecto (comando ```tree```).

Muestra el árbol de directorios junto con los ficheros que contiene cada uno (comando ```tree``` con parámetro).

Copia la carpeta "Proyecto" quedando como "Proyecto-copia" (comando ```xcopy```).

Borra de un solo comando el directorio Proyecto. (comando ```rmdir /S Proyecto``` desde fuera del directorio "Proyecto")

## 🥇 Pro

Arranca un programa: ```start libreoffice``` o ```start notepad```

Crea un fichero odf usando openoffice y guárdalo como "mis_notas.odf". Cierra openoffice con ratón o `Alt + F4`.

Navega en la terminal hasta la carpeta donde hayas guardado tus notas y abre ese fichero: ```start mis_notas.odf```

Crea un fichero txt con notepad. Muestra su contenido en la terminal: ```type fichero.txt```

Crea tres ficheros con extensión txt usando echo (ya tú sabes) y usa un comando para borrar los tres: ```del *.txt```

*You've come far kid. Congrats!* 

## 🪄 Máster

Descarga un fichero: comando `curl`

Descromprime un fichero: comando `tar -xf`

**Agradecimientos a Aida y Javier**


# Preparando entorno portable MySQL

## 🏗️ Creación del entorno
- [ ] Conecta tu USB stick y averigua la unidad asignada. 

- [ ] Abre una terminal ( Win+R teclea `cmd` e Intro). A partir de este punto, todos los pasos deben ser ejecutados en consola.

- [ ] Sitúate en la raíz de tu USB (en la terminal pon la letra y : e Intro, por ejemplo, ```e:```). 

- [ ] Crea una carpeta "MiEntornoPortable" y accede al directorio.

- [ ] Crea una carpeta "MySQLPortable" y accede al directorio.

## ⏬ Descarga MySQL Community Edition

<img width="1126" height="84" alt="image" src="https://github.com/user-attachments/assets/f7265780-78f5-4c57-9293-3a45b9b5875b" />

- [ ] Descarga la versión 'no-install' de MySQL de esta URL "https://dev.mysql.com/get/Downloads/MySQL-26.10/mysql-26.10.0.1-winx64.zip"

      Tip: 'Crtl + Shift + V' para pegar texto en una terminal.
      
- [ ] Descomprime el zip (comando ```tar -xf mysql*.zip```).
- [ ] Renombra el directorio resultante: ```rename mysql* mysqlPortable```` 

## 👩‍🔧 Configuración de MySQL
Se usa una versión 'no-install' por lo que es necesario hacer la configuración a mano. En caso de usar el instalador, el asistente solicita los datos de configuración.

⚠️ La versión 'no-install' **no** instala el SGBD como servicio autoarrancable. Esto quiere decir que es necesario saber como 'levantar' el servicio manualmente cada vez que sea necesario usarlo. 

### Generación del fichero my.ini
- [ ] Abre el notepad desde consola.
      
- [ ]  Añade la siguiente información y guarda el fichero como 'my.ini' dentro de la carpeta 'MySQLPortable':

```[text]
[mysqld]

# Directorio de instalación
basedir=.

# Directorio de datos
datadir=./data

# Puerto de escucha; Generalmente MySQL usa el 3306
port=3307

# Solo aceptar conexiones desde este ordenador
bind-address=127.0.0.1

mysqlx=0

[client]

port=3307
host=127.0.0.1
```

### Secciones
* [ mysqld ]: sección de configuración del servicio
* [ client ]: sección para definir configuración de programas cliente como mysqldump, mysql, mysqladmin, ...

## 🏛️ Inicializa el SGBD
- [ ] Sitúate en el "MySQLPortable". Ejecuta el siguiente comando para crear un usuario **root** y el directorio ```\data```.  
`bin\mysqld.exe --defaults-file="my.ini" --initialize --console` 

- [ ] ⚠️⚠️⚠️ Custodia la contraseña que se muestra por pantalla ⚠️⚠️⚠️

## 🏎️ Arrancando el servicio del SGBD

- [ ] Arranca el servicio: `bin\mysqld.exe --defaults-file="my.ini" --console`

## 🔌 Conecta un cliente al SGBD

- [ ] Sin cerrar el proceso anterior, abre una nueva terminal (cmd) y ejecuta el **cliente de línea de comandos**: `bin\mysql.exe --defaults-file="my.ini" -u root -p`
      
- [ ] El prompt cambia a `mysql>` y podrás ejecutar tu primera sentencia sql: `select version();` y/o `show databases;`

## 🛑 Parando el servicio del SGBD
      
- [ ] Ejecuta el siguiente comando desde cmd dentro de "MySQLPortable": `bin\mysqladmin.exe --defaults-file="my.ini" -u root -p shutdown`

## 🧠 Recuerda
* Custodia la clave de root.
  * De lo contrario, deberás borrar el directorio `/data` dentro de "MySQLPortable" y volver a ejecutar el comando de inicialización. 
* Cómo arrancar el servicio.
* Cómo conectar el cliente.
* Cómo salir del cliente.
* Cómo parar el servicio. 
