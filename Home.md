
[![UNLP](https://user-images.githubusercontent.com/11927172/42327256-b272085e-8041-11e8-897e-5c2d2d15097b.png)
](http://sedici.unlp.edu.ar/)

SEDICI es el Repositorio Institucional de la Universidad Nacional de La Plata (UNLP), creado con el fin de reunir, preservar y difundir en acceso abierto el material científico e institucional producido por cada una de las unidades académicas, incrementando así su accesibilidad y visibilidad.

Un repositorio es una infraestructura web capaz de brindar un conjunto de servicios a una comunidad, destinados a recopilar, gestionar, difundir y preservar contenidos a través de una colección organizada y accesible en abierto que debe estar provista de facilidades que le permiten interoperar con otros repositorios similares. Además, en un repositorio se debe asegurar la interoperabilidad, es decir, la capacidad de sus sistemas y servicios para trabajar en conjunto intercambiando datos con otros de manera transparente.

SEDICI se encuentra desarrollado sobre [DSpace](http://dspace.org/) una plataforma de código abierto que habilita a una organización a:
* capturar y describir material digital usando un módulo de submission y workflow, o una variedad de opciones programáticas de ingesta de items.
* distribuir los activos digitales de una organización sobre la web a través de un sistema de búqueda y obtención
* preservar los activos digitales a largo plazo.

Entre sus funcionalidades y características básicas se encuentran:
* Estructuración de contenidos en comunidades y colecciones.
* Búsqueda a texto completo.
* Distintos modos de navegación del repositorio a través de potentes motores de búsqueda.
* Distintos formatos de archivos soportados.
* Mecanismo optimizados para una mejor indexación de los contenidos en la web.
* Administración de metadatos.
* Gestión de Autoridades.
* Administración de licencias (p.e. CreativeCommons) sobre contenidos.
* Integración con URLs persistentes (Handle, DOI, etc.).
* Definición de flujos de carga (Submission y Workflow).
* Interoperabilidad mediante varios protocolos (OAI-PMH, SWORD, etc).
* Administración de usuarios, grupos, y permisos sobre la manipulación y acceso a los contenidos.
* Generación de Estadísticas.
* Provee una REST API para manipulación de contenidos.

Para leer más sobre las funcionalidades soportadas por DSpace, leerel capítulo [Functional Overview](https://wiki.duraspace.org/display/DSDOC6x/Functional+Overview) en documentación oficial.

# Indice

* [Arquitectura](https://github.com/sedici/DSpace/wiki/Arquitectura)
  * Introducción a dspace
  * Tecnología
  * Modelo de contenidos
  * Estructura de proyectos
  * Aplicaciones
  * Módulos
  * Línea de comandos
* [Ingesta](https://github.com/sedici/DSpace/wiki/Ingesta)
  * Proceso de carga (submission)
  * Formularios de carga de metadatos (input-forms.xml)
  * Flujos de trabajo (workflow)
  * Importación / exportación de metadatos
* [Entorno de desarrollo](https://github.com/sedici/DSpace/wiki/Entorno-de-desarrollo)
  * Dependencias
  * Descarga de fuentes
  * Base de datos
  * Compilación y empaquetado: maven y ant
  * IDE
  * Deploy
* Aplicaciones
  * [XMLUI](https://github.com/sedici/DSpace/wiki/XMLUI)
    * [Mirage2](https://github.com/sedici/DSpace/wiki/Mirage%202)
  * [OAI](https://github.com/sedici/DSpace/wiki/OAI)
  * [Solr](https://github.com/sedici/DSpace/wiki/Solr)
  * Otras: JSPUI, Sword, Rest...
* Módulos principales
  * [Google Analytics](https://github.com/sedici/DSpace/wiki/Estadísticas#google-analytics)
  * [Estadísticas](https://github.com/sedici/DSpace/wiki/Estad%C3%ADsticas)
  * [Solr Statistics](https://github.com/sedici/DSpace/wiki/Estadísticas#estadisticas-de-solr)
  * [Discovery](https://github.com/sedici/DSpace/wiki/Discovery)
  * [Embargo](https://github.com/sedici/DSpace/wiki/Embargo)
  * [Authority Management](https://github.com/sedici/DSpace/wiki/Authority-Management)
  * [i18n](https://github.com/sedici/DSpace/wiki/Internacionalización-(i18n))
  * [Authorization: grupos, usuarios y permisos](https://github.com/sedici/DSpace/wiki/Grupos-en-DSpace)
  * [Submission y Workflow](https://github.com/sedici/DSpace/wiki/Submission-y-Workflow)
* [Configuración del servidor de producción](https://github.com/sedici/DSpace/wiki/Configuraci%C3%B3n-del-servidor-de-producci%C3%B3n)
  * Cronjobs
  * Rotación de logs
  * Tomcat web container
  * Apache como proxy reverso
  * Base de Datos
  * Actualización de aplicación
  * Monitoreo del servidor: logs
* [Gestión](https://github.com/sedici/DSpace/wiki/Gesti%C3%B3n)
  * Grupos, Usuarios y Permisos
  * Workflows
    * Workflow autoarchivo
    * Workflow Dependiente
    * Workflow Comunidad Independiente
    * Configuración
  * Backend de administración
    * Menu administrativo
    * Panel de control
    * Curation tasks
    * Estado del Workflow
    * Grupos y usuarios
    * Autorizaciones
  * Items
  * Registry de metadatos

* [Operaciones frecuentes](https://github.com/sedici/DSpace/wiki/Operaciones-frecuentes)
  * Operaciones sobre de metadatos
  * Modificar mensajes de la aplicación
  * Discovery
  * OAI
  * Estadísticas
  * Modificación de la vista (Frontend XMLUI)
  * Configuraciones frecuentes
  * Otras acciones frecuentes
* [Problemas frecuentes](https://github.com/sedici/DSpace/wiki/Problemas-frecuentes)
