# Open Service Broker Personal

Este proyecto implementa un broker de servicios basado en la especificación Open Service Broker API. Su objetivo es explorar, aprender y aplicar los principios de aprovisionamiento automatizado de servicios, integración con plataformas cloud y gestión estandarizada de recursos tecnológicos.

El broker permite publicar un catálogo de servicios, crear instancias, actualizar recursos, eliminar servicios y generar credenciales de acceso mediante endpoints compatibles con la especificación OSB API.

Inicialmente, el proyecto está orientado a la gestión de servicios tecnológicos como bases de datos, almacenamiento, APIs internas y recursos asociados a proyectos de consultoría o gestión geotécnica.

## Objetivo del proyecto

Desarrollar un broker funcional que permita comprender cómo una plataforma puede solicitar servicios externos de manera automática, controlada y estandarizada.

## Alcance inicial

- Publicar un catálogo de servicios.
- Definir planes de servicio.
- Crear instancias de servicio.
- Consultar el estado de las instancias.
- Crear credenciales de acceso mediante bindings.
- Eliminar instancias y bindings.
- Integrar progresivamente servicios reales como bases de datos, contenedores Docker o almacenamiento.

## Tecnologías previstas

- API REST
- Docker
- Base de datos relacional
- Open Service Broker API
- Rust / Python / Node.js, según la evolución del proyecto

## Caso de uso inicial

El proyecto puede utilizarse como base para automatizar la creación de recursos en una plataforma de gestión de proyectos, por ejemplo:

- Crear una base de datos para un nuevo proyecto.
- Registrar servicios asociados a proyectos geotécnicos.
- Generar credenciales de acceso para aplicaciones.
- Gestionar recursos de laboratorio, muestras, reportes o almacenamiento documental.

## Estado del proyecto

Proyecto en fase inicial de diseño y construcción.
