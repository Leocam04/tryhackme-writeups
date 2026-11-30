#Overheard at Breakfast challenge - tryhackme
---
-**Enlace:** https://tryhackme.com/room/hh-overheardatbreakfast-6f01793c
-**Categoría:** OSINT
-**Herramientas:** terminal / hashing
---
escenario:
>"Información del conserje
>Esta mañana hay mucho ruido en la terraza del desayuno: el tintineo de los cubiertos, las máquinas de café expreso y la charla habitual. Un invitado no pudo evitar quedarse en una mesa cercana, viendo más conversación de la que debía ver.
>Cuando el ocupante de la mesa se alejó para volver a llenarla, aprovechó el momento y tomó una captura de pantalla antes de que pudiera desaparecer. En algún lugar de esa conversación es suficiente para rastrear una cuenta que se suponía que nadie debía encontrar."
---
archivo:
<img width="1175" height="781" alt="conversation" src="https://github.com/user-attachments/assets/ae129153-5c72-4275-8e2a-05b58db576a2" />

---
objectivo:
buscar la bandera.
---
pasos:
abrí la terminal y copié este codigo:

<img width="1483" height="177" alt="image" src="https://github.com/user-attachments/assets/1d6cbfac-7d9f-4f08-a7fa-171297aac069" />

---
y me da este echo:
<img width="1307" height="216" alt="image" src="https://github.com/user-attachments/assets/c3505fbf-2e91-45a8-a89e-960205d7b959" />

---
Con el resultado obtenido, accedí al perfil correspondiente en el navegador para revisar los detalles:
<img width="1825" height="759" alt="image" src="https://github.com/user-attachments/assets/342c80d8-71cf-43c0-9198-3de3032828ca" />

---
Localicé el dato en la descripción y lo procesé en la terminal con Base64
<img width="1639" height="255" alt="image" src="https://github.com/user-attachments/assets/5d816866-eb46-4300-bd33-a1e66379d6da" />

---
y así obtuvimos la bandera del challenge.
