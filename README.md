# Photo Plan Locator

Herramienta web para ubicar fotografías sobre una planta de arquitectura. Cada foto queda marcada con su número y un cono que indica hacia dónde mira. Sirve para levantamientos, memorias del estado actual e inspecciones de obra.

**Demo:** https://agrosssss.github.io/photo-plan-locator/

![Captura de la herramienta](captura.png)

## Cómo se usa

1. Agrega una o varias plantas con **+ Planta**, como imágenes PNG o JPG.
2. Con **+ Foto** crea un punto y arrástralo a su sitio.
3. Selecciona el punto y gira el círculo blanco para orientar la vista. **Vista hacia arriba** marca las fotos tomadas hacia el techo.
4. Pon el nombre de cada foto en la lista de la derecha. Desde ahí también puedes moverla a otra planta.
5. **Exportar imagen** descarga la planta con los puntos, lista para el informe.

Los cambios se guardan en el navegador. Con **Guardar proyecto** descargas un archivo `.json` que incluye las plantas y los puntos, y con **Abrir proyecto** lo recuperas en otro equipo.

Es un único archivo `index.html`, sin instalación ni servidor.

## Licencia

MIT. Ver [LICENSE](LICENSE).
