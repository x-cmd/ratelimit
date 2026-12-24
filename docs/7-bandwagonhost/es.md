---
x-title: Rate limits de BandwagonHost — puertos, ancho de banda y conexiones del VPS
x-desc: "Equivalentes a un rate limit a nivel de VPS en BandwagonHost: puerto 25 (SMTP) de salida bloqueado por defecto, topes mensuales de ancho de banda, velocidad del puerto de red, límites flexibles de conexiones concurrentes y ausencia de una tabla pública de rate limits de API."
x-sidebar: Rate limits de BandwagonHost
x-keywords: bandwagonhost, vps, puerto 25, ancho de banda smtp, límite de conexiones, it7 networks
x-json-ld:
  '@context': https://schema.org
  '@graph':
    - '@type': TechArticle
      headline: 'Rate limits de BandwagonHost'
      inLanguage: 'es'
      about: 'Equivalentes a rate limits a nivel de VPS en BandwagonHost'
---

# Rate limits de BandwagonHost — puertos, ancho de banda y conexiones del VPS

BandwagonHost (ahora parte de IT7 Networks) es un **proveedor de hosting VPS**, no un servicio de API. El concepto de «rate limit» que sirve para Cloudflare / GitHub / Vercel no encaja del todo aquí; en su lugar hay restricciones de conexión y de tráfico saliente que *sí* se sienten como rate limits si tu carga de trabajo las pone a prueba.

## Puerto 25 (SMTP) de salida — la restricción principal

| Superficie | Límite | Notas |
| --- | --- | --- |
| TCP/25 (SMTP) de salida | **bloqueado por defecto** | Todos los planes VPS, según los TOS de BandwagonHost |

La salida SMTP es el motivo más habitual por el que alguien se encuentra con que «el servidor de correo no puede enviar correos» en las instancias VPS de BandwagonHost. El bloqueo existe para evitar que el espacio de IP se use como fuente de spam.

**Alternativas:**

1. **Solicita el desbloqueo al soporte.** Justifica el caso de uso (correo transaccional de una aplicación conocida, no envíos masivos). BandwagonHost lo revisa y desbloquea cliente por cliente. Es la vía más limpia.

2. **Usa un proveedor de correo transaccional.** SendGrid, Mailgun, Postmark, Amazon SES: todos ofrecen endpoints SMTP a los que tu VPS se conecta por el puerto 587 (o 465 con TLS), que **no** está bloqueado. Después, el proveedor se encarga de la entrega real a los destinatarios.

3. **Usa un proveedor basado en API.** Mailgun / Postmark / SendGrid / SES tienen API HTTP que no usan SMTP en absoluto. Tu VPS hace una llamada HTTPS y el proveedor entrega el correo.

Si de verdad necesitas SMTP saliente directo, **solicita el desbloqueo**: intentar esquivar el bloqueo con puertos personalizados o con un relay SMTP a través de Gmail es frágil y arriesgado respecto a los TOS.

## Topes de ancho de banda

| Nivel de plan | Tráfico saliente mensual | Puerto de red |
| --- | --- | --- |
| VPS básico (1 GB de RAM, SSD de 20 GB) | 1 TB / mes | 1 Gbps |
| VPS intermedio (2 GB de RAM, SSD de 40 GB) | 2 TB / mes | 1 Gbps |
| Planes especiales / mayores | variable | 10 Gbps (algunos) |

Son **topes flexibles**: BandwagonHost te avisará si te acercas al límite y puede cobrar el exceso en los planes grandes. No es habitual que aplique un throttling estricto.

Si sirves un tráfico considerable desde un VPS de BandwagonHost (un servicio público o alojamiento de archivos grandes), monitoriza la transferencia mensual y planifica en función del tope.

## Conexiones concurrentes

| Superficie | Límite | Notas |
| --- | --- | --- |
| Conexiones TCP concurrentes por VPS | variable, tope flexible | Depende del plan; no hay una cifra fija publicada |

BandwagonHost no publica un tope de conexiones por plan. En la práctica, el cuello de botella suele ser:

- La RAM del VPS (cada conexión consume algo de estado del kernel).
- La velocidad del puerto compartido (1 Gbps = ~10k peticiones concurrentes por segundo con keepalive de HTTP/1.1).

Si tu carga de trabajo topa con un cuello de botella de conexiones, **sube de plan de VPS** en lugar de esperar que te aumenten un tope concreto.

## API del panel de control

El área de cliente de BandwagonHost (donde gestionas las instancias VPS) tiene sus propios rate limits de API internos, pero **no están documentados** y **se desaconseja usarla para automatizar**. Sus TOS señalan expresamente que el acceso automatizado al área de cliente se revisa manualmente.

Para gestionar por programa instancias VPS de BandwagonHost, **usa la API de SolusVM** (el backend de su panel de control) si tu plan la incluye, o **usa SSH y herramientas de gestión de configuración** (Ansible, SaltStack o bash sin más) para hacer el trabajo en el propio VPS.

## De qué NO trata el rate limit de BandwagonHost

Este artículo no cubre:

- La protección DDoS (los TOS de BandwagonHost gestionan las denuncias de abuso caso por caso).
- El tráfico entrante (sin tope; es lo normal en un proveedor de hosting).
- Los límites de CPU / RAM (son especificaciones del plan VPS, no rate limits).
- Los límites de E/S de almacenamiento (dependen del plan).

Son cuestiones distintas; consulta los TOS y la comparativa de planes de BandwagonHost para más detalles.

## Fuentes

- Términos del servicio (bloqueo del puerto 25, topes de ancho de banda, aplicación de los TOS): <https://bandwagonhost.com/terms.php>
- Planes y precios (topes de ancho de banda y velocidad de puerto por nivel): <https://bandwagonhost.com/cart.php>
- Información de red y centros de datos: <https://bandwagonhost.com/>
- API de SolusVM (backend del panel de control) — documentación de terceros: <https://docs.solusvm.com/>
- IT7 Networks (empresa matriz): <https://www.it7.net/>

**Estado de verificación**: pendiente del scraper de CI. El bloqueo del puerto 25 y los topes de ancho de banda proceden de los TOS; las cifras por plan deben contrastarse con la página del carrito vigente.
