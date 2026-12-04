# Análisis de Memoria RAM

## Análisis inicial de la memoria RAM

Una vez instalado en la máquina virtual Kali Linux, los archivos Python de Volatility; y descargado y descomprimido el volcado de la memoria, pasos que se han omitido por no aportar información relevante, se comienza con el análisis del volcado.

El primer paso será descubrir a qué sistema operativo pertenecía el equipo de la memoria RAM, lo que descubriremos ejecutando el script de Volatility “imageinfo”:  
![](images/image1.png)

Al ejecutar este comando, podemos ver que el sistema operativo a la que pertenece esta memoria será perteneciente a Windows, pudiendo ser uno de estas versiones:  
![](images/image2.png)

Para detectar qué procesos se estaban realizando en el momento del volcado, empleamos el comando “malfind”:  
![](images/image3.png)

Dicho comando lanza un log de procesos:  
![](images/image4.png)
Process: svchost.exe Pid: 1024 Address: 0xe60000  
Vad Tag: VadS Protection: PAGE\_EXECUTE\_READWRITE  
Flags: CommitCharge: 2, MemCommit: 1, PrivateMemory: 1, Protection: 6

Process: svchost.exe Pid: 1108 Address: 0x6c0000  
Vad Tag: VadS Protection: PAGE\_EXECUTE\_READWRITE  
Flags: CommitCharge: 2, MemCommit: 1, PrivateMemory: 1, Protection: 6

Process: explorer.exe Pid: 816 Address: 0x9d0000  
Vad Tag: VadS Protection: PAGE\_EXECUTE\_READWRITE  
Flags: CommitCharge: 1, MemCommit: 1, PrivateMemory: 1, Protection: 6  
Process: explorer.exe Pid: 816 Address: 0x1f10000  
Vad Tag: VadS Protection: PAGE\_EXECUTE\_READWRITE  
Flags: CommitCharge: 2, MemCommit: 1, PrivateMemory: 1, Protection: 6

Process: xampp-control.e Pid: 2768 Address: 0x280000  
Vad Tag: VadS Protection: PAGE\_EXECUTE\_READWRITE  
Flags: CommitCharge: 1, MemCommit: 1, PrivateMemory: 1, Protection: 6

Process: FTK Imager.exe Pid: 2120 Address: 0x4f40000  
Vad Tag: VadS Protection: PAGE\_EXECUTE\_READWRITE  
Flags: CommitCharge: 2, MemCommit: 1, PrivateMemory: 1, Protection: 6

## Contestando a las preguntas

**¿Qué pasaría si se hubiera apagado este servidor?**  
Si se hubiera apagado el servidor, la memoria RAM se habría vaciado y se habría perdido todo registro de procesos, por lo que no se podría tener la información necesaria para el trabajo forense.

**¿Qué tipo de comandos ha ejecutado el cibercriminal? ¿Qué sugiere?**  
Para comprobar los comandos que aún quedan guardados en la memoria RAM en el momento de la imagen, se pueden utilizar varios comandos, como son cmdline, cmdscan y consoles para analizar los procesos guardados en el momento de la generación de la imagen de la memoria RAM.

Al ejecutar los comandos cmdline y consoles no se obtiene ningún resultado especialmente sospechoso:  
![](images/image5.png) 
![](images/image6.png)
(se ha omitido parte del log por no aportar información destacable)

![](images/image7.png)
![](images/image8.png)
(también se ha omitido parte del log)

Pero al ejecutar el comando cmdscan, se detectan una serie de procesos bastante sospechosos, los cuales parecen indicar el acceso de un usuario con el objetivo de obtener acceso remoto:  
![](images/image9.png)
![](images/image10.png)

**¿Cómo se han ejecutado los comandos?**  
Para descubrir el modo de acceso del usuario, ejeutaremos el comando de Volatility pslist, el cuál nos da el listado de los procesos con sus identificadores y el PID, es decir, el identificador del proceso padre de este.

En el caso del proceso cmd.exe, que es el que ejecutó los comandos para obtener acceso externo, descubrimos que su PID es el 816  
![](images/image11.png)

Y con este dato, podemos extraer el proceso padre, el cuál es explorer.exe.  
![](images/image12.png)

Este proceso indica que se accedió mediante interfaz gráfica, por lo que podemos asumir que se accedió con una sesión local en el equipo o una sesión remota intentando a través de un acceso inicial aumentar los permisos con un usuario independiente (user1).