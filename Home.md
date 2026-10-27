Diagramas del **Sistema de Convocatorias** de la Universidad de Caldas, construido como ejemplo de Clean Architecture. La explicación completa del proyecto, cómo levantarlo y cómo contribuir están en el [README del repositorio](https://github.com/SemilleroSOLID/clean-architecture-api/blob/main/README.md).

| Diagrama | Qué muestra |
|---|---|
| [Diagramas de secuencia](Diagramas-de-secuencia) | Los seis casos de uso con cajas **Api**, **Application**, **Domain** e **Infrastructure**: dónde vive cada regla y qué pasa cuando falla. |
| [Diagrama de clases](Diagrama-de-clases) | La convocatoria en las cuatro capas, el modelo de dominio, los estados y eventos de la solicitud y la seguridad. |
| [Estados de la convocatoria](Estados-de-la-convocatoria) | Ciclo de vida, acciones por estado y el patrón State. |
| [Diagrama entidad-relación](Diagrama-entidad-relacion) | Las tablas de SQL Server y sus relaciones. |
| [Diagrama de despliegue](Diagrama-de-despliegue) | Los contenedores del Docker Compose, sus puertos y volúmenes. |

Por dónde empezar: primero el [despliegue](Diagrama-de-despliegue) para ver las piezas, después las [clases por capas](Diagrama-de-clases) y al final las [secuencias](Diagramas-de-secuencia), que muestran una petición recorriendo las capas.

Los diagramas están escritos en [Mermaid](https://mermaid.js.org/) dentro de la carpeta [`diagramas/`](https://github.com/SemilleroSOLID/clean-architecture-api/blob/main/diagramas) del repositorio; estas páginas son una copia para leerlos con más comodidad.
