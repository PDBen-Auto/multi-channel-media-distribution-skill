# Distribución coordinada de medios

<!-- product-guide:20261209:start -->

## Cuándo elegir este flujo

### `multi-channel-media-distribution`

Para editores de campañas: convierte un brief aprobado en borradores por canal, colas de revisión y estados de publicación verificables.

**Resultado y límites del caso.** Historial depurado de accesorio outdoor: borradores de unos 18 s y adaptación por canal. Solo tres canales tenían verificación histórica de cuenta; no prueba siete publicaciones. Acciones sujetas a autorización.

[Entrada oficial del Skill](https://github.com/PDBen-Auto/multi-channel-media-distribution-skill/blob/main/SKILL.md) · [Caso en inglés](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/en.html) · [Caso en chino](https://pdben-auto.github.io/skillhub-cases/multi-channel-media-distribution/zh-CN.html)

<!-- product-guide:20261209:end -->


[简体中文](README.zh-CN.md) | [English](README.en.md) | [日本語](README.ja.md) | [한국어](README.ko.md) | [Deutsch](README.de.md) | [Français](README.fr.md) | [Español](README.es.md) | [Português](README.pt.md)

Usa el idioma solicitado expresamente; si no se indica, sigue el de la petición. Conserva comandos, identificadores, claves JSON, valores enumerados, unidades y citas originales. Separa traducciones y originales. No deduzcas país, moneda ni jurisdicción por el idioma. Lee las referencias detalladas pertinentes y conserva todos los controles y permisos existentes.

## Instalación y uso

Descarga o clona el repositorio y copia el directorio del Skill indicado, con sus references, scripts, assets y demás dependencias existentes, al directorio de Skills del entorno. Conserva el nombre y SKILL.md. Cambiar el idioma de la documentación no requiere otra instalación. Los comandos son opciones, no pruebas de instalación ni activación.

```sh
git clone https://github.com/PDBen-Auto/multi-channel-media-distribution-skill.git
```

## Distribución coordinada de medios

`multi-channel-media-distribution`

Adaptar una campaña verificada a Facebook, Reddit, TikTok, YouTube, X, Instagram y LinkedIn según canales y orden del usuario.

Directorio del Skill: `.`

**Fundamento y dependencias**

Agente, pruebas, medios con derechos y escritura local. Python 3.10+ para utilidades; herramientas multimedia/FFmpeg y reglas actuales cuando corresponda. Operación en línea exige cuenta verificada, conexión y permiso concreto.

**Entradas**

Brief de público/objetivo/idioma/CTA/orden, derechos, permiso de edición/envío por canal, destino/visibilidad/reglas e historial. Sin escritura externa por defecto.

**Salidas**

En input/work/output: pruebas y medios reales compartidos, textos por canal, revisión/traspaso, registro de ejecución e informe transportable Markdown/HTML autónomo.

[Procedimiento · Límites y condiciones de parada · Ejemplo de solicitud](references/i18n/es.md)

> Usa `$multi-channel-media-distribution` — Preparar siete paquetes en inglés con datos verificados y dejar al usuario el envío final tras preparar editores en orden; responde en español y conserva pruebas, datos desconocidos y límites de autorización.

## Cobertura lingüística y validación

Esta guía localizada cubre objetivo, requisitos, entradas, salidas, pasos, ejemplos y límites; no traduce línea por línea todas las referencias. La documentación técnica detallada, los casos históricos, errores de scripts, interfaces de ejemplo e imágenes mantienen su idioma original y pueden explicarse a petición. Se comprueban estructura, enlaces y restricciones esenciales; no se afirma una revisión por hablantes nativos de cada idioma.

Antes de entregar, concilia entradas, pruebas, valores ausentes, archivos y criterios de finalización originales. Marca como no verificados los pasos no ejecutados; el éxito de un script no valida conclusiones comerciales.
