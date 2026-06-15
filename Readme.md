# **Simulador y Pronóstico Mundial 2026 \- Edición Élite**

Este proyecto es un simulador interactivo de última generación para la Copa del Mundo de la FIFA 2026, diseñado y estructurado basándose fielmente en el fixture físico distribuido por *COODEDUCAR*.

El simulador permite registrar los marcadores de la fase de grupos en tiempo real, calcular automáticamente la clasificación de cada grupo bajo los criterios oficiales de desempate de la FIFA, identificar dinámicamente los 8 mejores terceros lugares para avanzar a la ronda de eliminación directa, y gestionar de forma automatizada todo el cuadro final hasta la consagración del Campeón del Mundo.

## **🚀 Arquitectura y Stack Tecnológico**

Para asegurar que la aplicación fuera completamente autónoma, de carga instantánea y de fácil distribución, se implementó bajo la filosofía de **Single-File Application (Aplicación de Archivo Único)**. Esto elimina la necesidad de configurar servidores locales o compiladores adicionales.

### **🛠️ Tecnologías Utilizadas:**

1. **HTML5 Semántico**: Para estructurar el esqueleto modular de la aplicación (vistas de grupos, árbol de eliminación directa, y paneles de análisis del podio).  
2. **Tailwind CSS (v3 \- CDN)**: Framework de diseño utilitario para construir una interfaz moderna, limpia, responsiva e inmersiva con temática oscura premium (background-color: \#0b130e) y acentos en verde esmeralda.  
3. **JavaScript Vanilla (ES6+)**: El núcleo lógico de la aplicación. Gestiona la reactividad del estado interno sin depender de librerías pesadas como React o Angular, garantizando un rendimiento óptimo.  
4. **Lucide Icons (vX \- CDN)**: Para dotar a la interfaz de iconos vectoriales interactivos de aspecto sobrio y profesional.  
5. **Fuentes Web (Plus Jakarta Sans)**: Incorporada desde Google Fonts para un aspecto tipográfico contemporáneo y de alta legibilidad.

## **📊 Estructura Interna del Motor de Datos**

El motor lógico de la aplicación se divide en tres componentes críticos:

### **1\. Modelo de Estado del Torneo**

Se definieron dos objetos globales que actúan como la "base de datos" en memoria del simulador:

* **groupsData**: Contiene la definición de los 12 grupos (A al L), la lista de selecciones nacionales y un arreglo con los 6 partidos correspondientes de cada sector con sus respectivas propiedades dinámicas (s1 y s2 para los goles).  
* **currentKnockouts**: Representa la plantilla de la fase eliminatoria (knockoutTemplate), la cual mapea las llaves de Dieciseisavos (P73 a P88), Octavos, Cuartos, Semifinal, Tercer Puesto y la Gran Final.

### **2\. Algoritmo de Desempate de la FIFA**

Al modificar cualquier marcador, la función reactiva calculateAndRefresh() desencadena una cascada de cálculos matemáticos:

1. Puntos totales obtenidos (![][image1] por victoria, ![][image2] por empate, ![][image3] por derrota).  
2. Diferencia de goles (Goles a Favor ![][image4] Goles en Contra).  
3. Goles a favor anotados.  
4. *Resolución automática:* El sistema genera la clasificación instantánea de las posiciones 1 a 4 para cada uno de los 12 grupos.

### **3\. Filtro Dinámico de los Mejores Terceros**

Uno de los mayores desafíos del formato de 48 equipos es clasificar a los 8 mejores terceros lugares de los 12 grupos. El simulador lo resuelve ejecutando una función de ordenamiento global en tiempo real que toma los terceros lugares de cada grupo, los evalúa bajo los mismos criterios de la FIFA (Pts \-\> GD \-\> GF) y asigna automáticamente sus nombres a las llaves correspondientes de los Dieciseisavos de Final (P75, P78, P79, P80, P81, P82, P85, P88) según el mapa oficial de distribución.

## **💻 Instrucciones de Ejecución**

Al ser un desarrollo nativo e independiente, la puesta en marcha es sumamente sencilla:

### **Ejecución Local**

1. Descarga o ubica el archivo fixture\_2026.html en tu computadora.  
2. Haz **doble clic** sobre el archivo para abrirlo directamente en tu navegador web de preferencia (Google Chrome, Mozilla Firefox, Safari, Microsoft Edge o Brave).  
3. *¡Listo\!* No se requiere instalar Node.js, Python, bases de datos o servidores web locales.

### **Instrucciones de Uso de la Interfaz**

* **Fase de Grupos**: Introduce los resultados numéricos en las casillas correspondientes de cada partido. Verás cómo la "Tabla de Posiciones" de ese grupo se actualiza en tiempo real de forma inmediata.  
* **Autocompletar Pronósticos**: Haz clic en el botón de la barra superior Autocompletar Pronósticos para que el algoritmo experto complete instantáneamente todo el torneo, desde la fase de grupos hasta la final con las predicciones optimizadas basadas en métricas de rendimiento y xG.  
* **Cuadro Eliminatorio (Pestaña 2\)**: Visualiza la progresión de los clasificados. En caso de empates en el marcador, la interfaz desplegará un menú interactivo inteligente para decidir manualmente al ganador mediante tanda de penaltis (Izquierda / Derecha).  
* **Podio y Reporte**: Accede a la última pestaña para consultar el podio definitivo (Oro, Plata y Bronce) y utiliza el botón de Copiar Reporte para copiar un resumen limpio al portapapeles y compartirlo fácilmente en redes sociales o WhatsApp.

## **🛠️ Personalización y Mantenimiento**

Si deseas realizar modificaciones técnicas en el futuro:

* **Cambiar Predicciones por Defecto**: Puedes editar los atributos def\_s1 y def\_s2 dentro del arreglo groupsData y knockoutTemplate en la etiqueta \<script\> para cambiar las predicciones por defecto que se cargan al presionar el botón inteligente.  
* **Estilos**: Al estar construido sobre Tailwind CSS, puedes cambiar los colores del tema simplemente modificando las clases de color (por ejemplo, reemplazar las clases bg-\[\#0f1c15\] o text-emerald-400 para adecuarlo a otros colores institucionales).

[image1]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAaCAYAAACO5M0mAAABtUlEQVR4Xo1TO0sDQRC+IAEhGglGD3J3+7i8FAQ110s6sbGysLfQTsTC2tLCJqWVQQT/gH3ATn+C2qSwE1FII0j8ZuceewbF5XZ3Ht98MzvDOQ6tgjlxxUK8Cj9US7Rl3ub6NcBohGKbuWLRck4wWBSQmo1GWQhxKKW8UFqdhmG9RZ6UjA6t9KqQcqCU6gJYwb0vhfyE7ZhzxAuGnpTiK/CDbdIBqkB/gP0VgctcCk4pxLkQcozUe2Rrt1uzANwB/KGQLX1HFEXFmlerQpkik+8HKwC+YQ8WqtWZOHHWZpKajWYZTNdgHyqt16wKebmuW0IJNyhhCKZnPGgTZZkMTJW+n25+o9ZqCQEvYL5y3cVS0t8UZE+A08ux0uqALf8FdjpREfUc0SY5CUS9J6h1rLXuGwJERYgeobkjvDSKcQ4C+wTE7pks6F8A5REBl2E9nCOQ53nzAN6DlXq5ziXhAOMWDE9wnmESu5BvhRTvZM+1hS6t1DRAXbDsoK4Nmlbis5/Mmz8n90sY0dL/Xlb6lMdUzlqeJ9Em2C2WiYg0KPNk8FwQjzEZZZK8YM02C6WZs9dyOM437DpJCAcU/2oAAAAASUVORK5CYII=>

[image2]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAaCAYAAACO5M0mAAABH0lEQVR4XoVRu20DMQy1xjDgiFSZIgukzgApM4O3uiJreAhvYMAjpDWcx5/EkxCEBx1/j48UdThACr74mz8ZkTadpLjvwTIA8TeEJlw6JhgjshT3og43m02+zM/UcIjotRKdoS84j8ZtG1dLIkDm9gn9joJ7Y96ii5AuRUT1SJVu7ECRuKCacX8wHnFu3HhqnWcNYK1gbJvlAuDa+HTW1NrjuwI1o7UwGjAgvqWBRltllPXkHaYnMfkHKJYZ0rrqjLJwp+iGavsUSMI4ZhxSnLr4rQFE+295WyNLG0W7D8x3r1QfYHwC/IT+4cbX08vpLUGFcQzfY+ux1pHOumNiigFYi9zbQfbibBqfkxOL+6PL5Hg6V+2dDln0nyKpPPUv8hYusNixjZsAAAAASUVORK5CYII=>

[image3]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAAAoAAAAaCAYAAACO5M0mAAABiElEQVR4Xo2SsUoEMRCGk0JQEOSKw2Z3JtkDxe64w9bKxkIRtFLfQ7A9bHwBwe4ewspCS8Fa7W2s7LzG5vwzk2SzJweGyyWZ/5t/JrtrjDXLhw2/AghbG//CKvuOWMwyLk4LRtlegahmh9IiClVdrRHxGTPfYd5477e7BpjNoNkgpgcAk36/v+6dHxLzG84n2SlMZrqE8AK4lwQmPmeid+fcpnBE1AuQc37a3sKauqp34fhd1/VRdOMdzC/nAea7WIPkMeIzrNfJEQGaofmpjc8xDJQWEKW1Evo4RGAupSMUBDVQUO6OwwHs514yExYuA5AAeqcGuCkCNAuOhWFuSUAJ/BskalD+sy2tuIAoDe1KIuFN4PCEPu/huppggPuI/4RVY5p9gfkBwaujtUicwPF5gNcbMWvG49EKgrcAH/E4jsM7B/iKCsPspl+q8HbQNFtwPvXe7Y2QLIJq6pgT8kj7UotJXbmwyMHSqBidarpPTXSt29ZLvAAW1wJKp26uass3Ri/yN+EXQvpN9ECVr+cAAAAASUVORK5CYII=>

[image4]: <data:image/png;base64,iVBORw0KGgoAAAANSUhEUgAAABAAAAAZCAYAAAA4/K6pAAABHklEQVR4Xn1SXdLCMAhsx/EKOr60qb2AY0/qq6c1BAgLoe58GWCXv34yTQ0zG/XpTymURDO3BWSYtVwf92YRJHiNImjTQm2PZKxTYD1Xg5hFsIFu49bNx6QbMYk+wH1EG+Rj78FK7LJFX+SAvgK/MWGC5qeE+DNSFmQ921IsgOwau25ACx9+5VBsmIejgbXex3Et23Zf1/XR3iKv+su6MCf2ue+3WnPBHlMp5VUTvjXhaza8hW3N/ZSyFRvf12IHt8w2Tu6fMXDwiRn83OTuDaDhdC6UANEnm+jSskIO5frohFHvfjaNoB3xM/4VATWq1IdMaJAlwjiPdnEWpe5YLYHyqlnOnBc4dC4m/0PIbdOJixudNcRE7yTQIwr/ox969xIuGOdN/QAAAABJRU5ErkJggg==>