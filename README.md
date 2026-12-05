<p align="center"><img src="https://raw.githubusercontent.com/AECODE-ConstruThon/correo-assets/main/encabezado-construthon.jpg" alt="ConstruThon: un edificio dibujado con letras y símbolos de código" width="100%"></p>

# Ñawi · ¿Es segura mi casa ante un sismo?

> **ConstruThon 2026** · Equipo **CT-026** · _Ñawi_ («ojo» en quechua)
> Asistente de pre-diagnóstico sísmico que ayuda a familias y maestros de obra del Perú a detectar los riesgos de una vivienda autoconstruida, entender por qué y saber qué hacer **antes** de levantar otro piso.

## Antes de entregar

- [x] La solución abre y completa su caso de uso principal **sin errores** (bases, art. 6.5).
- [x] Hay un enlace para probarla y **seguirá disponible hasta el final del Demo Day** (6.2 y 6.4).
- [ ] Agregué como miembro de este repositorio la cuenta de AECODE `construthon-aecode` (6.3).
- [x] No hay claves, contraseñas ni datos personales en el repositorio **ni en su historial** (7.5).
- [x] Usé solo datos de prueba o públicos (2.7).
- [x] Declaré la IA que usé y los componentes reutilizados (secciones 3 y 5).
- [ ] Envié el formulario de entrega con el enlace de este repositorio.

## 1. Problema e impacto — criterio A (25 puntos)

- **El problema real:** en el Perú, la mayoría de las viviendas urbanas se autoconstruyen sin asesoría de un ingeniero, piso por piso, a medida que la familia tiene dinero. Los errores típicos (muros portantes de ladrillo pandereta, muros sin columnas ni viga de amarre, «piso blando» por una cochera abierta, un tercer piso sobre una base que no lo soporta, suelos blandos o en ladera) son los que convierten un sismo fuerte en un colapso. Todo el país está en zona sísmica y la costa, donde vive la mayoría, es Zona 4, la más alta. La información técnica existe (normas E.030 y E.070), pero no llega a quien decide en la obra.
- **Para quién es:** familias que viven en una vivienda autoconstruida o piensan ampliarla, y los maestros de obra que las construyen. En segundo plano, municipalidades, ONG y ferreterías que quieren orientarlas.
- **Qué cambia con ella:** antes, la familia decidía «subir un piso más» a ojo o por lo que dice el vecino. Con Ñawi, en 3 minutos obtiene un semáforo de riesgo, una lista de alertas que explican **qué respuesta las causó y qué norma las respalda**, qué hacer con cada una, un aviso claro de **no ampliar todavía** cuando la base tiene problemas, y un informe para llevarle al ingeniero con preguntas concretas.

## 2. Cómo probar la solución — criterio B (25 puntos)

- **Enlace de prueba abierto, sin cuenta:** https://m2605.github.io/nawi/ (ficha, semáforo, alzado, alertas con normas, densidad de muros e informe para copiar). Se publica desde el repositorio público [m2605/nawi](https://github.com/m2605/nawi), que contiene solo esta página. El código de entrega vive aquí.
- **Enlace con IA activada:** https://claude.ai/artifact/KrBzXwQ8f9ag5Xe2uXhyDS (el mismo `index.html`, más el análisis de fotos y el plan con Claude; pide iniciar sesión en Claude).
- **Acceso:** no requiere usuario ni clave. En el enlace abierto, las funciones con IA se desactivan solas con un aviso y todo lo demás funciona igual.
- **Caso de uso principal, paso a paso:**
  1. Abre el enlace y pulsa **«Probar caso de ejemplo: casa en riesgo»** (o llena tú la ficha de 13 preguntas).
  2. Mira el **alzado de la casa**: se dibuja con tus respuestas y marca con números cada punto de riesgo. A su lado aparece el **semáforo** y la lista de alertas, cada una con *Por qué*, *Fuente* y *Qué hacer*.
  3. Revisa el bloque **«Densidad de muros»**, que muestra el cálculo de la Norma E.070 paso a paso.
  4. (Opcional) Sube 1 o 2 fotos y pulsa **«Analizar fotos con IA»**. Confirma o descarta cada observación: solo lo que confirmas entra al diagnóstico.
  5. Pulsa **«Explicar y armar mi plan con IA»** y luego **«Copiar informe»** para enviarlo por WhatsApp al ingeniero o al maestro de obra.
  6. **Resultado esperado con el ejemplo de riesgo:** semáforo rojo, alertas por pandereta, muros sin confinar, piso blando, falta de muros en la fachada y la recomendación de **no construir el siguiente piso todavía**. Con «Ejemplo: casa bien construida» el semáforo sale verde y la densidad de muros cumple.
- **Qué hace la solución con la información:** **avisa** (semáforo y alertas priorizadas), **recomienda** (acción concreta por alerta y plan ordenado) y **guía la decisión** de ampliar o no, y de cuándo llamar a un ingeniero.
- **Ejecución local (opcional):** es un solo archivo, `index.html`, sin dependencias ni compilación. Se abre en cualquier navegador; fuera de Claude, la IA se desactiva sola y la ficha funciona igual. No requiere variables de entorno.

## 3. Uso de IA — criterio C (15 puntos)

| Herramienta o modelo | Para qué se usa | Dónde corre |
|---|---|---|
| Claude (Anthropic), con visión | Revisar fotos de la vivienda y proponer señales visibles de riesgo, con la parte de la foto donde las ve, la evidencia y su confianza | Parte de la solución: se llama desde la página publicada como artifact de Claude (capacidad `sample`), sin claves en el código |
| Claude (Anthropic) | Explicar el resultado en lenguaje sencillo y ordenar un plan de acción y preguntas para el ingeniero, **solo a partir de las alertas ya calculadas** | Parte de la solución (igual que arriba) |
| Claude Code (Claude Opus) | Apoyo para programar la página y redactar este README durante el hackathon | Apoyo para construirla |

- **Flujo de automatización:** ficha → **motor de reglas** (determinista, en el navegador) → alertas con fuente → semáforo y alzado dibujado. En paralelo: fotos → **IA de visión** → observaciones → **confirmación humana** → vuelven a entrar al motor como alertas. Al final: alertas → **IA explicadora** → plan y preguntas → informe para copiar y enviar.
- **Cómo se verifica el resultado:** el nivel de riesgo **no lo decide la IA**. Lo deciden reglas fijas y visibles (el color es el de la alerta más grave). Cada alerta muestra la respuesta que la causó y la norma que la respalda (E.030, E.070, E.050, E.060, E.080, Ley 29090). La densidad de muros se muestra con la fórmula Σ(L·t)/Ap ≥ Z·U·S·N/56 y cada valor, para recalcularla a mano. Las observaciones de la foto indican dónde y qué se ve, con su nivel de confianza.
- **Quién decide al final:** la persona. Las observaciones de la IA no cuentan hasta que la persona las confirma, el plan de IA no puede cambiar el nivel de riesgo, y la app repite que es un pre-diagnóstico que no reemplaza a un ingeniero civil colegiado. La herramienta prepara a la familia para conversar con el ingeniero, no lo sustituye.

## 4. Viabilidad — criterio D (10 puntos)

- **Costo de operación:** la ficha, el semáforo y el cálculo corren en el navegador, con costo cero. La IA es opcional: en un despliegue propio con la API de Claude, un análisis de 2 fotos más el plan cuesta del orden de céntimos de dólar por vivienda. Con 1 000 diagnósticos al mes serían unas decenas de dólares. El hosting es estático (por ejemplo, GitHub Pages), así que es gratis.
- **Límites:** es un pre-diagnóstico, no un cálculo estructural. Depende de la honestidad y del conocimiento de quien responde (por eso existe la opción «No sé», que genera una alerta de verificación). Las reglas simplifican las normas: por ejemplo, el cálculo de densidad asume U = 1 (vivienda) y usa la tabla de suelos de la E.030 de forma conservadora. La IA de fotos puede equivocarse, y por eso todo pasa por confirmación humana. En esta versión, la IA requiere abrir el enlace con una cuenta de Claude.
- **Datos necesarios:** solo los que da el usuario (respuestas y fotos opcionales) y normas públicas (RNE). Para un piloto real convendría sumar los mapas de microzonificación sísmica por distrito (públicos: CISMID, INDECI, municipalidades) y validar las reglas con ingenieros colegiados.
- **Qué falta para un piloto:**
  1. Validar las reglas y los textos con 2 o 3 ingenieros estructurales y probar con 20 familias reales de un distrito de Lima en Zona 4.
  2. Llevarlo a un canal que la gente ya usa (bot de WhatsApp) y desplegarlo con la API propia, para que no requiera cuenta.
  3. Aliarse con una municipalidad o un programa de vivienda (por ejemplo, Techo Propio) para derivar los casos en rojo a asistencia técnica.

## 5. Componentes reutilizados y licencias

| Componente | Origen y licencia | ¿Existía antes del 5 de diciembre? |
|---|---|---|
| Fuente Archivo | Google Fonts, SIL Open Font License | Sí (librería abierta) |
| Normas E.030, E.070, E.050, E.060, E.080 y Ley 29090 | Reglamento Nacional de Edificaciones del Perú, documento público. Solo se usan sus criterios, resumidos | Sí (información pública) |
| Plataforma de artifacts de Claude (capacidad `sample`) | Anthropic, servicio que aloja la página y conecta con Claude | Sí (servicio) |

Todo el código de `index.html` se escribió durante el hackathon. No usa librerías de JavaScript. Los casos de ejemplo son ficticios.

## 6. Equipo

| Nombre | Rol |
|---|---|
| María Magdalena Kcala Alvaro | Definición del problema, diseño de la solución, construcción con IA y presentación |
| Pablo Adrian Zuniga Guaman | Validación del problema, pruebas de la solución y apoyo en la presentación |

## 7. Demo (opcional)

No aplica por ahora.
