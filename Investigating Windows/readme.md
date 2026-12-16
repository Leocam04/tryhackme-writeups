* **Plataforma:** TryHackMe
* **Enlace:** [Investigating Windows](https://tryhackme.com/room/investigatingwindows)
* **Categoría:** DFIR / Windows Forensics / Incident Response
* **Dificultad:** Fácil

escenario:
Este es un desafío que es exactamente lo que dice la lata, existen algunos desafíos relacionados con la investigación de una máquina con Windows que ha sido comprometida previamente.
Conéctese a la máquina mediante RDP. Las credenciales de la máquina son las siguientes:
Nombre de usuario: Administrador
Contraseña: letmein123!
Tenga en cuenta que esta máquina no responde al ping (ICMP) y puede tardar unos minutos en iniciarse.

preguntas:
¿Cuál es la versión y el año de la máquina con Windows??

¿Qué usuario inició sesión por última vez??

¿Cuándo inició John el sistema por última vez??

¿A qué IP se conecta el sistema cuando se inicia por primera vez??

¿Qué dos cuentas tenían privilegios administrativos (aparte del usuario Administrador)?

¿Cómo se llama la tarea programada que es maliciosa?.

¿Qué archivo intentaba ejecutar la tarea diariamente??

¿Qué puerto escuchó este archivo localmente??

¿Cuándo inició sesión Jenny por última vez??

¿En qué fecha se produjo el compromiso??

Durante el compromiso, ¿en qué momento Windows asignó por primera vez privilegios especiales a un nuevo inicio de sesión??

¿Qué herramienta se utilizó para obtener contraseñas de Windows??

¿Cuál era la IP de los servidores de comando y control externos de los atacantes??

¿Cuál era el nombre de extensión del shell cargado a través del sitio web del servidor??

¿Cuál fue el último puerto que abrió el atacante??

¿Cuál fue el último puerto que abrió el atacante??

pasos:
1) la primera pregunta es lo más facil, aquí solo me metí a propiedades de "my pc" y ahi obtuve la version.
<img width="631" height="595" alt="image" src="https://github.com/user-attachments/assets/852f13be-4099-4496-80a6-4a71458f632d" />

2 y 9)Aquí me metí al powershell y coloqué "Net user" y ahi obtuve varios nombres, coloqué la informacion de cada uno y ví que administrator fue el ultimo en iniciar sesion.
<img width="860" height="272" alt="image" src="https://github.com/user-attachments/assets/8603eec3-8230-44fd-a4ba-c8953967144f" />

3)con el mismo codigo de la pregunta anterior, obtuve info de John.

4)al prender el laboratorio se abre una terminal donde comenta que se conecta a una direccion ip, coloqué esa misma ip y me lo validó.
<img width="977" height="106" alt="image" src="https://github.com/user-attachments/assets/7aa44e35-e04c-48df-967b-53847906bf81" />

5)en powershell coloqué "net localgroup administratos" ahi me salió todos los nombres de los admins.
<img width="850" height="83" alt="image" src="https://github.com/user-attachments/assets/a307ee34-a9c1-48bb-938a-9b9d01f381bb" />

6, 7 y 8 )aquí fuí a "task scheduler" y en "task scheduler library" obtuve la tarea maliciosa.
<img width="866" height="208" alt="image" src="https://github.com/user-attachments/assets/7b62cc19-2021-47bd-9c3d-bd969f7bbc06" />

10, 12 y 15) en el task scheduler decia la direccion del programa malicioso así que fui y ahi estaba la fecha e info.
<img width="427" height="490" alt="image" src="https://github.com/user-attachments/assets/75f385f1-22ca-4cf4-8785-1f69a7734a92" />

11) esta vez me fuí a event viewer y obtuve su info:
<img width="1348" height="484" alt="image" src="https://github.com/user-attachments/assets/75f6eb39-a213-40ac-aa57-8078ebc56c82" />

13) la respuesta de esta pregunta lo tendremos en esta ubicacion:
<img width="824" height="107" alt="image" src="https://github.com/user-attachments/assets/a0657646-8e9b-4ee1-8c3c-2c5d53e64597" />

14) en las pistas de tryhackme solo me dijo "firewall" entonces me fui al firewall y ahi tenemos el port.
<img width="647" height="740" alt="image" src="https://github.com/user-attachments/assets/ea8a6a41-076b-475c-bd6f-670305abc0cc" />






