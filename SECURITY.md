# Política de seguridad

## Alcance

Este repositorio publica el portfolio estático de Santiago Monzón mediante GitHub Pages. No procesa pagos, no tiene cuentas de usuario, no almacena contraseñas y no mantiene una base de datos propia.

## Reportar una vulnerabilidad

Si encontrás una vulnerabilidad real, usá la opción **Private vulnerability reporting** de GitHub en lugar de abrir un issue público. También podés escribir a monzonsantiagodev@gmail.com si esa opción no está disponible.

Por favor, incluí:

- una descripción clara del problema;
- los pasos mínimos para reproducirlo;
- el impacto posible;
- capturas o pruebas reducidas, sin incluir datos personales ni secretos.

No publiques exploits ni compartas credenciales. Revisaremos los reportes de buena fe y responderemos cuando podamos confirmar el problema.

## Medidas activas

- HTTPS obligatorio en GitHub Pages;
- Content Security Policy con hashes para los scripts y estilos inline;
- protección contra contenido mixto, iframes, objetos y formularios externos;
- secret scanning y push protection de GitHub;
- Dependency Graph y alertas de Dependabot;
- actualizaciones de seguridad agrupadas y alertas de malware;
- recursos externos reducidos al mínimo y sin fuentes CDN en producción.

## Fuera de alcance

Los servicios externos enlazados desde el portfolio, como WhatsApp, LinkedIn y GitHub, tienen sus propias políticas y controles de seguridad.
