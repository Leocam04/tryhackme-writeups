#Letter challenge - tryhackme
---
-**Enlace:** https://tryhackme.com/room/letter
-**Categoría:** OSINT
-**Herramientas:** Gemini IA / google search
---
escenario:
>Es sólo otro lunes por la mañana en su ruta de entrega de correo cuando una carta inusual llama su atención. El sobre está maltratado y plagado de agujeros, como si hubiera pasado por una tormenta. La dirección es apenas legible y sus compañeros de trabajo en la oficina de correos la descartan como una causa perdida.
>Pero algo te molesta.
>Abres con cuidado el sobre húmedo. En el interior, encuentras un recorte de periódico descolorido y una breve nota escrita a mano. El recorte está roto y dañado por el agua, y faltan secciones clave. La nota es personal, claramente no está destinada a tus ojos, pero los fragmentos que puedes leer insinúan una historia enterrada en el tiempo.

archivo:
<img width="1448" height="1086" alt="letter" src="https://github.com/user-attachments/assets/d3cf169b-c5bd-42e3-b45e-2b1cf2ed0d5a" />

<img width="1021" height="397" alt="Newspaper_clipping" src="https://github.com/user-attachments/assets/a11a084c-e2a5-408c-a5d8-54d41382c4b9" />

---

Nota: Mi querido Édouard,

Hoy, mientras limpiaba el ático de la casa de mis abuelos, me encontré con este viejo recorte de periódico. Tu bisabuelo ni siquiera tenía edad suficiente para sacarse el permiso de conducir cuando destacó ese día. El miembro más joven del equipo, y ciertamente no el menos valiente.

Él también estaría muy orgulloso de verte en el agua.

Con todo mi cariño,
audette

---
Objetivo: utilice las pistas proporcionadas en el archivo zip para descubrir el nombre completo y la edad de la persona mencionada en la nota.

preguntas:
1-What is the postal code of the delivery address on the envelope?
2-What is the flag?

---

pasos:
<img width="957" height="436" alt="image" src="https://github.com/user-attachments/assets/66eb46d5-1162-4cc0-83c2-ddc8b5633170" />

al obtener la informacion busqué en google la ubicacion de la noticia y obtuve el zipcode, ahi completamos la primera pregunta.

y para la segunda pregunta escribí en google "miembro más joven del equipo"

y con esto obtuvimos la bandera (Flag format: THM{Name_Surname_age}, only the first letter of the name and surname should be capitalised).
