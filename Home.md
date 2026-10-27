Esta Wiki reúne los diagramas del Sistema de Convocatorias de la Universidad de Caldas, un proyecto hecho para aprender Clean Architecture con un caso real. Cada página trae el diagrama y una explicación de cómo leerlo. Para instalar el proyecto o contribuir, el punto de partida es el [README del repositorio](https://github.com/SemilleroSOLID/clean-architecture-api/blob/main/README.md).

## Orden de lectura sugerido

1. [Diagrama de despliegue](Diagrama-de-despliegue). Primero conviene saber qué piezas hay y dónde corre cada una: el backend, el front, la base de datos, RabbitMQ y el servicio de correos.
2. [Diagrama de clases](Diagrama-de-clases). Muestra cómo está organizado el código del backend en cuatro capas y hacia dónde apuntan las dependencias.
3. [Diagramas de secuencia](Diagramas-de-secuencia). Aquí se ve el sistema funcionando: una petición entra por la capa Api, pasa por Application, el dominio decide y la infraestructura guarda. Son seis casos de uso, cada uno con su camino normal y sus errores.
4. [Estados de la convocatoria](Estados-de-la-convocatoria). El ciclo de vida de una convocatoria y de una solicitud, y cómo se programó con el patrón State.
5. [Diagrama entidad-relación](Diagrama-entidad-relacion). Las tablas de SQL Server y cuáles relaciones cuida la base y cuáles el código.

Los diagramas están escritos en [Mermaid](https://mermaid.js.org/), dentro de la carpeta [`diagramas/`](https://github.com/SemilleroSOLID/clean-architecture-api/blob/main/diagramas) del repositorio. Estas páginas son una copia para leerlos con más comodidad; si algo cambia, se edita allá.
