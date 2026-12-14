# Avatar en video en vivo para el cotizador: investigación (opción C)

**Fecha:** diciembre de 2026 · **Para:** Click Control

## Qué se busca

Un avatar en video que entrevista al cliente en tiempo real: lo escucha, le responde y va llenando el cotizador. Al final sale la misma cotización de siempre. **Los precios los calcula el cotizador, no la inteligencia artificial**, así que la cotización sale exacta aunque la conversación sea libre.

## Cómo se arma

1. **Avatar (cara y video):** un servicio especializado pone la cara y el movimiento de los labios en tiempo real.
2. **Oídos y voz:** reconocimiento de voz (lo que dice el cliente → texto) y voz sintética (la respuesta → audio). Algunos servicios lo traen incluido.
3. **Cerebro (Claude):** entiende al cliente, decide qué preguntar y llena el cotizador con «herramientas» (vivienda, espacios, sistemas, niveles). Es el mismo tipo de agente que ya es Ari.
4. **Cotizador:** calcula y muestra el resultado, como hoy.

## Proveedores y costos

Los precios vienen de comparativas de terceros publicadas en 2026 y **no coinciden entre sí**. Hay que confirmarlos en la página oficial de cada proveedor antes de contratar.

| Proveedor | Qué incluye | Costo aproximado por minuto (USD) | Notas |
|---|---|---|---|
| **HeyGen LiveAvatar** | FULL: avatar + voz + escucha + IA propia. LITE: solo avatar, uno pone la voz y la IA | FULL ≈ $0.16–0.19 · LITE ≈ $0.08–0.095 | Planes reportados de $19, $99 y $475/mes. LITE permite usar Claude como cerebro |
| **Anam** | Todo incluido | ≈ $0.11–0.16 en excedente; ≈ $0.24 en planes pequeños | Cobra también el tiempo en silencio |
| **Tavus (CVI)** | Todo incluido, muy realista | ≈ $0.30–0.37 | Starter ≈ $59/mes con 100 min (reportado); mínimo 30 s por conversación |
| **D-ID Agents** | Todo incluido | ≈ $0.35–0.56 | Uso comercial desde ≈ $50/mes con 90 min; más de 600 min/mes es plan empresarial |
| **Simli** | Solo la cara (render) | ≈ $0.01 | Hay que sumar aparte la voz, la escucha y la IA. El más barato, pero el que más trabajo de integración exige |

A esto se suma el costo de Claude por conversación, que es de **centavos de dólar** por entrevista.

**Idioma:** las fuentes no confirman el español colombiano en todos los proveedores. Hay que probar la voz y el reconocimiento con acento colombiano en una prueba gratuita antes de decidir.

## Cuánto costaría por cotización

Supuesto: **una entrevista dura unos 6 minutos**.

| Proveedor | Por cotización | 300 cotizaciones al mes (1.800 min) |
|---|---|---|
| HeyGen FULL | ≈ US$1,0–1,1 | ≈ US$290–340 |
| HeyGen LITE + Claude | ≈ US$0,5–0,6 + voz | ≈ US$150–170 + voz |
| Anam | ≈ US$0,7–1,4 | ≈ US$200–430 |
| Tavus | ≈ US$1,8–2,2 | ≈ US$550–670 |
| D-ID | ≈ US$2,1–3,4 | Plan empresarial |
| Simli + voz + Claude | ≈ US$0,06 de avatar + voz | ≈ US$18 de avatar + voz |

## Cuidados

- **Que el avatar arranque solo cuando el cliente lo pida** («Hablar con Ari en vivo»), con un **tiempo máximo** por conversación. Así se controla el gasto.
- **Que siempre se pueda pasar a los botones:** mucha gente no quiere hablarle a una cámara o no tiene micrófono a mano.
- **Datos personales:** si se graba voz, hay que mencionarlo en la política de tratamiento de datos.
- **Cara del avatar:** puede ser un personaje del catálogo del proveedor, o un avatar propio grabado (por ejemplo, Ariel), con su autorización.

## Recomendación

1. **Ahora, opción A (ya está en el demo):** Ari acompaña cada paso. En la versión real, cada paso lleva un **video corto pregrabado** con el avatar. Esos videos se generan una sola vez (unos 15 clips de 10 a 15 segundos), así que el costo por cliente es prácticamente cero.
2. **Piloto de la opción C:** probar **HeyGen LiveAvatar** (LITE con Claude como cerebro, o FULL) y **Anam** en sus pruebas gratuitas, con el guion real del cotizador y acento colombiano. Medir el realismo, la demora en responder y el costo real por conversación.
3. Si el piloto convence, activarlo como experiencia premium, «Habla con Ari en vivo», con un límite mensual de minutos.

## Opción gratuita probada: avatar 3D en el navegador

- **Demo:** `demo-cotizador/ari-3d.html` (el personaje va incluido dentro de la página).
- **Personaje:** «mpfb.glb» de TalkingHead, hecho con MakeHuman/MPFB y con **licencia CC0** (uso libre, también comercial). Se comprimió de 37 MB a 8,8 MB: texturas WebP de 1024 px y sin normales en las formas de la cara.
- **Animación:** librería **TalkingHead** (licencia MIT, Three.js), que corre en el navegador del cliente y no tiene costo por minuto.
- **Voz:** la del navegador (gratis). Los labios siguen un ritmo estimado por palabra; la sincronía es aproximada.
- **Para producción:** un personaje propio con la imagen de Click Control (MPFB o Avaturn, revisando la licencia), una voz natural en español colombiano (servicio de voz pago por uso) y Claude como cerebro para la conversación en vivo.

## Fuentes

- https://www.liveavatar.com/
- https://talking-avatar.dev/compare/heygen-liveavatar
- https://talking-avatar.dev/blog/cheapest-ai-avatar-api-pricing-2026
- https://selviaai.com/heygen-pricing-explained
- https://twistavo.com/ai-tool-pricing/tavus
- https://www.spatius.ai/blog/tavus-pricing-2026/
- https://www.usagepricing.com/tools/pricing-calculator/tavus
- https://heyfish.ai/d-id-review
- https://realtimeavatar.ai/blog/realtime-ai-avatar-apis-compared-2026
- https://waterr.ai/blog/real-time-avatar-api-pricing
- https://www.toughtongueai.com/blog/best-virtual-avatar-solutions-2026
- https://spatialreal.ai/blog/best-real-time-ai-avatar-apis
- https://meetcody.ai/blog/real-time-ai-avatar-models-compared/
- https://unpkg.com/@met4citizen/talkinghead@1.7.0/README.md
- https://github.com/met4citizen/TalkingHead
