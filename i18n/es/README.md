# Core

Un producto para organizaciones políticas —movimientos comunitarios, sindicatos, partidos y alianzas de partidos— construido sobre una infraestructura compartida: un producto central (Core) sin interfaz propia, que toda instancia tiene, y un catálogo de módulos que cada cliente activa individualmente. Cada cliente corre su propia instancia, con sus propios datos y sus propias cuentas. El Core es un arnés de agentes por organización, y el chat es su interfaz principal: actúa como las manos de la persona.

Este repositorio guarda **Core**, la especificación independiente de ese producto tal como está hoy, en veinticuatro documentos cortos, uno por tema. La barra lateral los lista en orden de lectura.

- **[Cómo leer esta especificación](spec/00-how-to-read.md)** abre la serie; el resto cubre qué es el producto, la postura bajo la que trabaja cada parte, el Core, las superficies, los módulos, el modelo de confianza entre organizaciones, la identidad, el modelo de datos, el trabajo sin conexión y la sincronización, la seguridad, el cumplimiento, los servicios centrales, el flujo de contenido, los conectores, el comercio y los precios, la pila tecnológica, los roles, el MVP, las preguntas abiertas, dónde discrepan las fuentes y lo que está construido hoy.

Dice qué está decidido, qué está propuesto, qué sigue abierto y, en su última sección, qué está construido; nada más. La historia, el razonamiento y los registros detrás de cada afirmación viven en el [corpus de especificaciones](https://onda-corta.github.io/Greengrass-Spec/es/): dieciocho especificaciones, veintiocho registros de decisiones de arquitectura, el diseño de UX y el diario del proyecto. Ese corpus responde al *por qué*; este documento responde al *qué*.

## El sitio

Esta documentación se publica como sitio web en español e inglés, con modo claro y oscuro, búsqueda en el texto completo y un índice por página. El botón **EN / ES**, arriba a la derecha, cambia de idioma en cualquier página.

Los archivos Markdown son la fuente; `docs/` es la versión generada. Las fuentes en inglés viven en la raíz del repositorio; las españolas, en `i18n/es/`, con la misma ruta. `i18n/GLOSSARY.md` fija la terminología en español, compartida con el corpus.
