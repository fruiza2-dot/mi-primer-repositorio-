# ¿Qué es Markdown?

Markdown es un lenguaje de marcado ligero creado por John Gruber y Aaron
Swartz en 2004. Su objetivo principal es permitir que las personas escriban
utilizando un formato de texto plano fácil de leer y de escribir, el cual se puede
convertir de forma limpia en HTML estructurado.
A diferencia de los procesadores de texto tradicionales (como Microsoft Word),
donde usas una interfaz visual (WYSIWYG), en Markdown utilizas caracteres
simples (como asteriscos o almohadillas) para dar formato al texto.
### ¿Por qué se considera un lenguaje de marcado ligero?
Se le llama &quot;ligero&quot; en comparación con lenguajes de marcado más complejos y
robustos como HTML o XML.
1. Sintaxis minimalista: Utiliza caracteres comunes del teclado que no
ensucian la lectura del documento original. Un archivo .md es perfectamente
legible para un humano incluso si no está renderizado.
2. Curva de aprendizaje baja: Se puede aprender en menos de 10 minutos.
3. Sin etiquetas de cierre complejas: En lugar de escribir &lt;h1&gt;Título&lt;/h1&gt;
(HTML), solo escribes # Título.

### ¿Dónde se usa Markdown en ingeniería de software?
Markdown es el estándar de facto en la industria del software para la documentación
técnica gracias a su compatibilidad con sistemas de control de versiones como Git.
Se utiliza principalmente en:
1. Archivos README: El archivo de presentación obligatorio en repositorios de
GitHub, GitLab o Bitbucket para explicar de qué trata un proyecto y cómo
instalarlo.
2. Documentación de APIs y código: Plataformas como Read the Docs,
Swagger, o generadores de sitios estáticos (Docusaurus, Hugo) se alimentan
de Markdown.
3. Plataformas de colaboración: En los comentarios de Jira, issues de GitHub,
mensajes de Slack or Microsoft Teams para dar formato al texto o compartir
fragmentos de código.
4. Plataformas de blogging técnico: Sitios como Dev.to, Hashnode y Medium
lo soportan de forma nativa.
### Encabezados o títulos
Se crean utilizando el símbolo de almohadilla (#). El número de almohadillas indica
el nivel del encabezado (del 1 al 6).

### Párrafos y saltos de línea
1. Párrafos: Se crean simplemente escribiendo texto normal. Para separar un
párrafo de otro, debes dejar una línea en blanco.
2. Saltos de línea: Si quieres dar un salto de línea simple (sin crear un nuevo
párrafo), debes dejar dos espacios en blanco al final de la línea y presionar
Enter.
### Negrita, cursiva y texto combinado
Para dar estilo al texto, utilizas asteriscos (*) o guiones bajos (_).
### Listas ordenadas y no ordenadas
1. Listas no ordenadas (con viñetas): Puedes usar asteriscos (*), guiones (-)
o signos de más (+).
Listas ordenadas (numeradas): Se utilizan números seguidos de un punto.
Curiosamente, Markdown indexa automáticamente, por lo que puedes usar el
número 1. para todos los elementos si lo deseas.
