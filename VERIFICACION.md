# Verificación PedURG v2.3.20 (08/12/2026)

Cambios de interfaz; ningún resultado, nivel, rótulo ni texto de actuación cambia (comparación Node v2.3.19 → v2.3.20: idénticos).

- Tema oscuro/claro: botón en la cabecera. Sin elección guardada sigue `prefers-color-scheme`; la elección se guarda en el navegador (`localStorage`, con `try/catch`).
- Siglas: unas 70 siglas del glosario se subrayan con puntos en tarjetas, formularios, resultados y notas; globo con el significado al pasar el ratón o al tocar (en las tarjetas solo con ratón, para no interferir con abrir la escala). Si el navegador no admite `lookbehind` en expresiones regulares, la función se desactiva y la app sigue igual.
- Glosario: botón 📖 con buscador y cinco grupos (escalas y criterios; mediciones y clínica; vías y fármacos; unidades asistenciales; organizaciones y fuentes). Las definiciones se redactaron para esta versión y no proceden de una fuente citada.
- Corrección: `calc(var(--st)+14px)` y otras tres expresiones `calc()` sin espacios alrededor del `+` eran inválidas y se ignoraban; ahora la cabecera respeta el área segura superior en iPhone con muesca y la hoja inferior, la inferior.

## Qué se verificó
- Autotest 460/460; mutantes 468/541, 0 reales.
- Chromium con ancho de móvil (390 px), modo claro y oscuro: 18 siglas subrayadas en la pantalla de inicio y 15 en el formulario del PEWS; globo, botón de tema, persistencia y buscador del glosario sin errores de consola. No probado en Safari de iPhone.

---

# Verificación PedURG v2.3.19 (08/12/2026)

Solo cambia el rótulo de la cabecera («H. Regional Málaga» → «HVN») y las menciones en README y manifest. Puntuaciones, niveles, rótulos y textos de actuación idénticos (comparación Node v2.3.18 → v2.3.19). Autotest 460/460; mutantes 468/541, 0 reales.

---

# Verificación PedURG v2.3.18 (08/12/2026)

Decisiones del autor: 1a bandas de Wong-Baker de SEUP; 2a fentanilo intranasal en lugar de morfina intranasal; 3 texto de shock descompensado mejorado con fuentes.

## Cambios de resultado
- Wong-Baker (caras 0, 2, 4, 6, 8, 10): cara 2 de «sin dolor» a «leve»; cara 4 de «leve» a «moderado»; cara 6 sigue «moderado»; 0 sin dolor; 8 y 10 intenso. Fuente: algoritmo SEUP «Manejo del dolor agudo en SUP», que las da para estas caras; las instrucciones oficiales describen la cara 2 como «duele un poco». Con la cara 4 el nivel pasa de bajo a medio.
- FLACC intenso: «morfina 0.1 mg/kg IV/SC o intranasal 0.1–0.2 mg/kg» pasa a «morfina 0.1 mg/kg IV/SC o fentanilo intranasal 1–2 µg/kg (>10 kg; máx. 100 µg o 3 µg/kg)» (SEUP).
- TEP, shock descompensado: «Acceso IV/IO (IO si no se logra IV en ≤5 min). Bolos de 10–20 mL/kg de cristaloide isotónico en ≤20 min, reevaluando tras cada bolo. Si no responde, inotrópico precoz por vía periférica: adrenalina en shock frío, noradrenalina en shock caliente. RCP si no hay pulso central o la FC es <60/min con mala perfusión pese a oxigenación y ventilación eficaces. Si se sospecha shock cardiogénico, valorar antes de dar líquidos.» Fuentes: SEUP 2024 (estabilización inicial y shock) y ERC 2021. La cautela ante el shock cardiogénico es la ya usada en shock compensado (AHA 2020).

## Qué se verificó
- Autotest: 460 pruebas, 460 correctas (2 nuevas; las de Wong-Baker se actualizaron a SEUP). Mutantes 468/541, 0 reales.
- Comparación v2.3.17 → v2.3.18 en Node: solo cambia el texto del TEP shock descompensado (puntuación, nivel y rótulo iguales). Wong-Baker y FLACC se comprobaron con las pruebas de cada valor.
- Tabla de referencias: 0 sin contrastar.

---

# Verificación PedURG v2.3.17 (08/12/2026)

Fuentes aportadas: SEUP, Protocolos de urgencias de pediatría 4.ª ed. 2024 («Aproximación y estabilización inicial… TEP. ABCDE», Fernández Arribas; «Shock», Velasco Zúñiga); algoritmo SEUP «Manejo del dolor agudo en SUP»; ERC 2021 Paediatric Life Support; instrucciones oficiales Wong-Baker FACES; OMS 2016 ETAT; Unidad 1 de patología crítica (AEPap); taller de urgencias pediátricas AEPap 2014. Solo cambian notas y la tabla de referencias; ningún resultado ni texto de actuación cambia.

## TEP: contrastado
SEUP 2024 da las mismas 7 categorías (tabla 1) y respalda: oxígeno a alta concentración con reservorio y titulación a SpO₂ 94–98%; broncodilatadores en broncoespasmo; bolsa y mascarilla antes de la intubación; glucemia y convulsiones en el lado de apariencia; acceso IV o intraóseo en ≤5 min; bolos de 10–20 mL/kg (máx. 20 min) con reevaluación; inotrópicos precoces si no responde (adrenalina en shock frío, noradrenalina en caliente). ERC 2021 recoge la RCP en bradicardia <60/min con mala perfusión. El texto de shock descompensado de la app es más escueto (no menciona líquidos ni inotrópicos): mejora opcional pendiente de decisión.

## Dolor
- FLACC: bandas 0 / 1–3 / 4–6 / 7–10 confirmadas por SEUP.
- Morfina 0,1 mg/kg IV/SC y fentanilo intranasal 1,5 µg/kg: dentro de rango SEUP (morfina IV 0,05–0,1; SC 0,1–0,2 mg/kg; fentanilo IN 1–2 µg/kg en >10 kg, máx. 100 µg o 3 µg/kg). La app no da dosis máximas.
- Morfina intranasal 0,1–0,2 mg/kg (FLACC intenso): SEUP no la incluye. Pendiente de decisión.
- Wong-Baker: SEUP interpreta estas caras como 0 sin dolor, 2 leve, 4–6 moderado, 8–10 intenso; la app aplica las de Tsze (FPS-R): 0 y 2 sin dolor, 4 leve, 6 moderado, 8–10 intenso. Las instrucciones oficiales de Wong-Baker describen la cara 2 como «duele un poco». Pendiente de decisión. SEUP también difiere de Tsze 2022 en la escala numérica; se mantiene Tsze.
- ETAT 2016 (OMS), PECARN y OMS dolor crónico no aportan bandas ni dosis para esto.

## Qué se verificó
- Autotest: 458 pruebas, 458 correctas. Mutantes 468/541, 0 reales.
- Comparación v2.3.16 → v2.3.17: sin cambios de puntuación, nivel, rótulo ni texto de actuación.
- Semáforo amarillo; 2 referencias sin contrastar (bandas Wong-Baker, morfina intranasal).

---

# Verificación PedURG v2.3.16 (08/12/2026)

Decisión del autor: ibuprofeno según AGAPap 2022 (opción 1).

## Cambios de resultado (solo texto de actuación)
- FLACC dolor moderado (4–6), Wong-Baker dolor leve (caras 4) y moderado (cara 6) y EVA leve (2–5): «ibuprofeno 10 mg/kg» pasa a «ibuprofeno 7–10 mg/kg por toma cada 6–8 h (máx. 30 mg/kg/día; no en <3 meses)». Puntuaciones y niveles no cambian.
- FLACC: la nota declara paracetamol e ibuprofeno según AGAPap y morfina y bandas sin fuente.

## Qué se verificó
- Autotest: 457 pruebas, 457 correctas (1 nueva sobre la pauta). Mutantes 468/541, 0 reales.
- Comparación v2.3.15 → v2.3.16: sin cambios de puntuación, nivel ni rótulo.
- Referencia del ibuprofeno contrastada. Semáforo amarillo; 3 referencias sin contrastar (textos del TEP, caras Wong-Baker, opioides).

---

# Verificación PedURG v2.3.15 (08/12/2026)

Fuentes aportadas: NICE NG232 (2023), AGAPap/SPAR 2022, PECARN (Kuppermann, Lancet 2009), OMS 2020 sobre dolor crónico en niños (resumen en español y versión inglesa). Solo cambian notas y la tabla de referencias; ningún resultado ni dosis cambia.

## GCS: bandas contrastadas (NICE NG232)
Definiciones de la guía: TCE leve GCS 13–15, moderado 9–12, grave ≤8. Coinciden con las de la app (desde v2.3.14). NICE las define para el traumatismo craneoencefálico (niños incluidos, con la versión pediátrica de la escala y «mueca» en el verbal para niños sin lenguaje). Su uso fuera del trauma sigue sin fuente. PECARN 2009 usa GCS 14–15 como criterio de inclusión y no define bandas.

## Analgesia
- Paracetamol 15 mg/kg: contrastado con AGAPap 2022 (60 mg/kg/día, 1 toma cada 6 h; 10 kg = 150 mg).
- Ibuprofeno 10 mg/kg: DISCREPANCIA. AGAPap da 20–30 mg/kg/día cada 6–8 h; su tabla equivale a unos 7 mg/kg por toma (6 kg: 40 mg; 15 kg: 100 mg). 10 mg/kg por toma solo cabe si se da cada 8 h (30 mg/kg/día). Sin cambiar; pendiente de decisión del autor.
- Morfina 0,1 mg/kg IV y fentanilo intranasal 1,5 µg/kg: sin fuente. AGAPap no los incluye y las directrices OMS 2020 tratan dolor crónico, sin dosis de opioides para dolor agudo.

## No cerradas por estas fuentes
Textos del TEP y bandas de las caras Wong-Baker: ninguna de las cinco fuentes las trata.

## Qué se verificó
- Autotest: 456 pruebas, 456 correctas (2 nuevas sobre las notas); mutantes 468/541, 0 reales.
- Comparación v2.3.14 → v2.3.15: sin cambios de puntuación, nivel ni rótulo.
- Semáforo amarillo; 4 referencias sin contrastar (pautas del TEP, caras Wong-Baker, ibuprofeno, opioides).

---

# Verificación PedURG v2.3.14 (08/12/2026)

Decisión del autor: bandas de dolor según Tsze y GCS leve = 13–15 según Holmes.

## Cambios de resultado
- GCS pediátrico: 13 puntos pasa de «moderado» a «leve» (13–15); moderado 9–12; grave ≤8. Cambian 6 de 120 combinaciones (las de suma 13).
- Wong-Baker (caras 0, 2, 4, 6, 8, 10; Tsze 2018, FPS-R): cara 2 de «leve» a «sin dolor»; cara 4 de «moderado» a «leve»; cara 6 sigue «moderado»; 8 y 10 «intenso». Las bandas se derivaron para las caras FPS-R y se aplican por analogía.
- EVA/NRS (Tsze 2022, escala numérica verbal, 6–17 años): 1 de «leve» a «sin dolor»; 2 y 3 siguen «leve»; 4 y 5 de «moderado» a «leve»; 6 sigue «moderado»; 7 de «intenso» a «moderado»; 8–10 «intenso».
- Los textos de actuación (analgésicos) siguen a la banda: por ejemplo, con EVA 7 la app sugería morfina/fentanilo y ahora sugiere la pauta de dolor moderado. Esas pautas no tienen fuente (fila nueva «analg» sin contrastar). Tsze 2022 no apoya decidir la analgesia con la puntuación aislada.

## Qué se verificó
- Node v2.3.13 → v2.3.14: solo cambia GCS pediátrico (6 combinaciones). Wong-Baker y EVA no se enumeran en esa comparación; se comprobaron con las pruebas de cada valor y en Chromium.
- Autotest: 454 pruebas, 454 correctas; mutantes 468/541, 0 reales (5 solo por la instantánea: valores imposibles de Yale y Wong-Baker).
- Semáforo amarillo; 4 referencias sin contrastar (bandas del GCS: solo leve respaldado por mención de pasada; pautas del TEP; bandas de Wong-Baker por analogía con la FPS-R; pautas analgésicas).

---

# Verificación PedURG v2.3.13 (08/12/2026)

## GCS pediátrico: Holmes 2005 (escala de James)
Tabla 2 de Holmes et al., Acad Emerg Med 2005;12:814-819, que reproduce la escala pediátrica de James (Pediatr Ann 1986;15:16-22): ojos como en el adulto; verbal 5 «coos, babbles», 4 «irritable, cries», 3 «cries to pain», 2 «moans to pain», 1 ninguna; motor 6 movimiento espontáneo normal, 5 retirada al tacto, 4 retirada al dolor, 3 flexión anormal, 2 extensión anormal, 1 ninguna. Holmes la aplicó a niños de ≤2 años (AUC 0,97 para lesión que requiere intervención). El capítulo de James y Trauner (1985) no se ha abierto: se cita por Holmes.
Cambios: etiquetas verbales («arrullos, balbuceo», «irritable, llora», «llora al dolor», «gime al dolor»; la 4 ya no repite «palabras inapropiadas»); se retira «llanto fuerte = verbal 5 en <1 año», que contradecía la fuente (llorar puntúa 4). Valores y cálculo idénticos. La extensión a <5 años sigue sin fuente. Holmes menciona de pasada lesión leve como GCS ≥13, frente a 14–15 de la app (bandas sin cambiar).

## Dolor: Tsze 2018 y Tsze 2022
- Tsze et al., Pediatr Emerg Care 2018;34:537-544 (doi 10.1097/PEC.0000000000000791; PDF aportado). FPS-R, 4–17 años, urgencias: caras 0 y 2 = sin dolor; 4 = leve; 6 = moderado; 8 y 10 = intenso. Bandas de la app para las caras: 0 sin dolor, 2 leve, 4 moderado, 6 moderado, 8 y 10 intenso (difieren en 2 y 4; además son caras de Wong-Baker, no FPS-R).
- Tsze et al., J Pediatr 2022;240:192-198 (doi 10.1016/j.jpeds.2021.08.071; PDF aportado). Escala numérica verbal, 548 niños de 6–17 años: 0–1 sin dolor, 2–5 leve, 6–7 moderado, 8–10 intenso; mediana de «necesidad percibida de medicación» 6. Señalan que los rangos convencionales 0 / 1–3 / 4–6 / 7–10 se asignaron arbitrariamente y que la puntuación aislada no debe decidir el tratamiento. Bandas de la app (convencionales) sin cambiar; pendiente de decisión del autor.
- Nota: el archivo «dbd12590-tsze2022.pdf» era otro documento (Cacciari, «Nomes de lugar», Revista de Letras 2005); no se usó.

## Qué se verificó
- Node v2.3.12 → v2.3.13: puntuaciones, niveles y rótulos idénticos; cambian etiquetas de opciones del GCS y notas.
- Autotest: 451 pruebas, 451 correctas; mutantes 466/539, 0 reales.
- Semáforo amarillo; 4 referencias sin contrastar (GCS bandas, TEP textos, Wong-Baker, EVA).

---

# Verificación PedURG v2.3.12 (08/12/2026)

## AVPU: Nuttall 2018, texto completo
Abierto el PDF (7 páginas). 5700 niños <15 años con traumatismo craneal; 2300 con AVPU y GCS en el mismo momento (A 91,4 %, V 4 %, P 2 %, U 2,6 %). Medianas de GCS (RIC): <5 años (n=1137) A 15 (0), V 14 (13–15), P 8 (6–9), U 3 (3–6); ≥5 años (n=1163) A 15 (0), V 13 (12–14), P 11 (8–12), U 3 (3–5). Concluyen que A se corresponde con GCS 15 y U con 3, que V y P cubren un rango amplio que depende de la edad y que AVPU sirve en la valoración inicial pero no para seguir la evolución.
Tabla 4 (otros estudios, mediana): Mackay (ambulancias; V 12, P 8), McNarry (neurocirugía, >5 años; V 13, P 8), Kelly (adultos intoxicados, todas las edades; V 13 [12–14], P 8 [7–9]), Raman (UCIP pediátrica 2 meses–12 años; V 11, P 6), Hoffmann (prehospitalario <10 años; V 12 [10–13], P 8,5 [6–10]). Queda confirmado que «V ≈13, P ≈8» procede de estudios en adultos. La nota de la pantalla recoge estos datos; la fila de referencias pasa a «contrastada» para la equivalencia; las pautas de actuación por nivel siguen sin fuente. No cambia ningún cálculo ni texto de resultado. Corrección de v2.3.11: se dijo que el origen adulto era «según fuente secundaria»; ya está contrastado.

## Qué se verificó
- Node v2.3.11 → v2.3.12: todas las escalas, idénticas.
- Autotest: 451 pruebas, 451 correctas; mutantes 466/539, 0 reales.
- Semáforo amarillo; 5 referencias sin contrastar (GCS adaptación pediátrica, GCS bandas, TEP textos, Wong-Baker, EVA).

---

# Verificación PedURG v2.3.11 (08/12/2026)

## AVPU: equivalencia con el GCS
La app decía «V equivale a GCS ~13, P a ~8» sin fuente. Se consultaron (solo resúmenes y un resumen automático del PDF de Nuttall; ningún texto completo leído):
- Nuttall, Paton, Kemp. BMJ Open 2018;8:e023216 (doi 10.1136/bmjopen-2018-023216). Traumatismo craneal <15 años. Medianas de GCS: <5 años A 15, V 14, P 8, U 3; ≥5 años A 15, V 13, P 11, U 3. Concluyen que la equivalencia varía con la edad y que AVPU no sirve para seguir la evolución.
- Hoffmann et al. Prehosp Emerg Care 2016;20(4):493-498 (PMID 26954262). 302 niños <10 años, prehospitalario. GCS pediátrico: A 11–15, V 5–15, P 4–12, U 3–5; V identifica pGCS ≥8.
- Ramgopal et al. Pediatrics 2024;154(2):e2024066168 (doi 10.1542/peds.2024-066168). Datos NEMSIS 2019-2022. Cortes óptimos del resumen: A 14–15, V 11–13, P 7–10, U 3–6 (cifras leídas en una nota secundaria de UMEM).
- Origen de «V=13, P=8»: Kelly, Upex, Bateman 2004, Ann Emerg Med 44(2):108-113, adultos intoxicados (según Wikipedia; no abierto).
Cambios: los textos de V y P ahora dan la mediana por edad y el rango amplio; la nota dice que P≈8 solo vale en <5 años. La fila de referencias sigue «sin contrastar» (no se han leído textos completos). Ninguna puntuación, nivel ni rótulo cambia.

## Qué se verificó
- Node v2.3.10 → v2.3.11: puntuaciones, niveles y rótulos idénticos; cambian solo dos textos de AVPU.
- Autotest: 451 pruebas, 451 correctas; mutantes 466/539, 0 reales.
- Semáforo amarillo; 6 referencias sin contrastar.

---

# Verificación PedURG v2.3.10 (08/12/2026)

## TEP: dos pautas alineadas con la AHA 2020
- Shock compensado: antes «Bolo SF 20 mL/kg»; ahora bolos de 10–20 mL/kg de cristaloide isotónico con reevaluación tras cada bolo (perfusión y sobrecarga de volumen), si el shock es séptico o hipovolémico; si se sospecha cardiogénico, valorar antes de dar líquidos. Fuente: recomendación 2a, C-LD (bolos de 10 o 20 mL/kg con reevaluación frecuente) y recomendación 1, C-LD (reevaluar tras cada bolo).
- Fallo cardiopulmonar: antes «RCP pediátrica inmediata»; ahora oxigenación, ventilación y soporte circulatorio inmediatos, y RCP si FC <60/min con mala perfusión pese a oxigenación y ventilación eficaces.
- La AHA no incluye el TEP: las demás pautas (disfunción SNC, dificultad y fallo respiratorio, shock descompensado, combinación no contemplada) siguen sin fuente. La fila de referencias del TEP sigue «sin contrastar».

## Qué se verificó
- Node v2.3.9 → v2.3.10: puntuaciones, niveles y rótulos de todas las escalas, idénticos; cambian solo los dos textos del TEP (comprobados en Chromium).
- Autotest: 450 pruebas, 450 correctas (1 nueva, sobre los dos textos); mutantes 466/539, 0 reales.
- Semáforo amarillo; 6 referencias sin contrastar.

---

# Verificación PedURG v2.3.9 (08/12/2026)

## GCS pediátrico: Reilly 1988
Abierto el PDF (4 páginas). La escala de Adelaida: ojos como en el adulto; verbal según lo esperable por edad (cries 2 en 0–26 semanas, vocal sounds 3 en 26–52 semanas, words 4 en 1–5 años, orientada 5 a partir de 5 años); motor de 5 niveles del GCS original (sin separar retirada y flexión anormal); total normal 9 al nacer, 11 a 6–12 meses, 12 a 12–24 meses, 13 a 2–5 años y 14 a más de 5 años. Los autores señalan menor sensibilidad que la escala adulta. No coincide con las opciones de la pantalla («balbuceo social», «llanto consolable», 5 puntos verbales y 6 motores para todas las edades) ni con la regla «llanto fuerte = verbal 5 en <1 año». La adaptación sigue sin fuente: fila nueva en la tabla de referencias.

## TEP: AHA 2020 SVA pediátrico
Abierto Topjian et al., Circulation 2020;142(suppl 2):S469-S523 (55 páginas). No incluye el Triángulo de Evaluación Pediátrica. Respalda en parte los textos de actuación: shock séptico, bolos de 10 o 20 mL/kg con reevaluación tras cada uno (clase 2a, LOE C-LD; la pantalla dice solo 20 mL/kg); RCP si FC <60/min con mala perfusión pese a oxigenación y ventilación eficaces; ventilación asistida cuando la respiración es inadecuada. No trata broncodilatadores ni preparar la intubación. Cambios de texto propuestos, pendientes de decisión del autor: bolo «10–20 mL/kg con reevaluación» y RCP condicionada a FC <60 con mala perfusión.

## Qué se verificó
- Node v2.3.8 → v2.3.9: todas las escalas, idénticas.
- Autotest: 449 pruebas, 449 correctas; mutantes 466/539, 0 reales.
- Semáforo amarillo; 6 referencias sin contrastar (GCS adaptación pediátrica, GCS bandas, TEP textos, AVPU, Wong-Baker, EVA).

---

# Verificación PedURG v2.3.8 (08/12/2026)

## GCS pediátrico: Teasdale y Jennett 1976
Abierto el PDF (11 páginas, figura 1 comprobada en imagen). Coinciden con la app: ojos 4 (espontánea, al sonido, al dolor, nunca), verbal 5 (orientada, conversación confusa, palabras inapropiadas, sonidos incomprensibles, ninguna), motor 6 (obedece, localiza el dolor, flexión-retirada 4, flexión anormal 3, extensión, ninguna) y total 3–15. Define coma como sin apertura ocular, sin obedecer órdenes y sin palabras comprensibles. No da bandas leve/moderada/grave y no incluye la adaptación pediátrica. Queda confirmado que la numeración motora 1–6 viene de 1976 (en 1974 el motor tenía 5 niveles y no había números).

Referencias sin contrastar: 5 (GCS bandas, TEP textos, AVPU, Wong-Baker, EVA). No cambia ningún cálculo.

## Qué se verificó
- Node v2.3.7 → v2.3.8: todas las escalas, idénticas.
- Autotest: 449 pruebas, 449 correctas; mutantes 466/539, 0 reales.

---

# Verificación PedURG v2.3.7 (08/12/2026)

## GCS pediátrico: Teasdale y Jennett 1974
Abierto el PDF (4 páginas; figura con la gráfica de registro). Coinciden: apertura ocular (espontánea, a la voz, al dolor, ninguna) y respuesta verbal (orientada, confusa, inapropiada, incomprensible, ninguna). No coinciden con lo que la ficha de referencias decía hasta ahora («motor 6 niveles; suma 3–15, contrastado»):
- Motor: 5 niveles (obedece, localiza, flexión, extensión, ninguna). El artículo dice que «es suficiente registrar solo que la respuesta es flexora»; separar flexión normal y anormal se menciona como posible para observadores expertos.
- No hay números en la gráfica ni suma total.
- Afirma que no se define coma ni consciencia en términos absolutos (no hay «bandas»).
- No trata población pediátrica.
La numeración motora 1–6 y el total 3–15 proceden de la revisión de 1976 (no abierta). La ficha se divide: ojos y verbal contrastados; motor/suma sin contrastar; bandas sin contrastar. Referencias sin contrastar: 6 (antes 5). No cambia ningún cálculo; solo la nota de la pantalla y la tabla de referencias.

## Qué se verificó
- Node v2.3.6 → v2.3.7: todas las escalas, idénticas.
- Autotest: 449 pruebas, 449 correctas; mutantes 466/539, 0 reales.
- Semáforo amarillo; 6 referencias sin contrastar (GCS motor/suma, GCS bandas, TEP textos, AVPU, Wong-Baker, EVA).

---

# Verificación PedURG v2.3.6 (08/12/2026)

## PEWS: columna roja
Figura 1 de Monaghan 2005 (página 3 del PDF): la columna de 3 puntos está en rojo en los tres apartados. El texto dice «si la puntuación estaba en la columna roja, o era mayor de 4, el protocolo recomienda llamar al equipo médico completo». Ahora, cualquier ítem (comportamiento, cardiovascular o respiratorio) con 3 puntos da nivel alto y rótulo «Columna roja — Actuar» cuando el total es ≤4; con total ≥5 no cambia nada. Los +2 por nebulizaciones o vómitos no cuentan como columna roja.

## Qué se verificó
- Node v2.3.5 → v2.3.6: cambian 9 de 256 combinaciones de PEWS (ítem en 3 con total ≤4), solo el nivel y el rótulo; ninguna puntuación cambia. Las demás escalas, idénticas.
- Autotest: 449 pruebas, 449 correctas; 0 hallazgos abiertos. Mutantes: 466/539; 73 sin detectar, todos equivalentes (indistinguibles en entradas alcanzables); 0 reales. Detectados solo por la instantánea (S): 4, antes 21.
- Pruebas añadidas para los mutantes: valores por opción de TEP (t1–t3), AVPU y grupo de edad de Phoenix; cada casilla de coagulación de Phoenix sola = 1; rótulo del primer valor ALTO de PEWS (7); límites de banda de Yale y Wong-Baker. Los 4 restantes (Yale 10→11 y <=→<; Wong-Baker 2→3 y 6→7) solo difieren en puntuaciones imposibles: la suma de Yale es siempre par y las caras valen 0, 2, 4, 6, 8, 10.
- Chromium: comportamiento 3 con el resto en 0 → «Columna roja — Actuar», nivel alto.
- Semáforo amarillo solo por 5 referencias sin contrastar.

---

# Verificación PedURG v2.3.5 (08/12/2026)

## PEWS
Monaghan 2005 no da bandas de riesgo; solo indica que una puntuación mayor de 4, o la columna roja, exige llamar al equipo médico completo y al de críticos. Hasta v2.3.4 los 5–6 puntos se mostraban en nivel medio (ámbar) con ese texto. Decisión del autor (opción 1): 5–6 pasan a nivel alto, ≥7 sigue alto; las bandas ≤2 y 3–4 siguen siendo propias de la app. La regla de la columna roja (un ítem en 3) no se aplica automáticamente.

## Qué se verificó
- Node v2.3.4 → v2.3.5: solo cambia el nivel de PEWS con 5 y 6 puntos (75 de 256 combinaciones; rótulos y puntuaciones idénticos). Las demás escalas, idénticas.
- Autotest: 436 pruebas, 436 correctas; 0 hallazgos abiertos. Mutantes: 458/530; 72 sin detectar, todos equivalentes; 0 reales.
- Semáforo amarillo solo por 5 referencias sin contrastar (GCS bandas, TEP textos, AVPU, Wong-Baker, EVA).

---

# Verificación PedURG v2.3.4 (08/12/2026)

## Pulmonary Score
Abiertos Smith 2002 (tabla 2) y Pellegrini 2021 (GEMA 5.0, tablas I y II). Ítems y FR coinciden. La nota anterior («bandas propias de la app») era errónea: GEMA 5.0 da leve 0–3 (SpO₂ >94 %), moderada 4–6 (91–94 %), grave 7–9 (<91 %), y manda la categoría más grave. Cambios: ítem «uso de accesorios» → esternocleidomastoideo (No / incremento leve / aumentado / actividad máxima); la SpO₂ y la regla «sin sibilancias y ECM aumentado → sibilancias 3» se declaran en la pantalla (no se aplican automáticamente). Errata del artículo de Pellegrini: «31-35» en <6 años; se mantiene 31–45 (Smith). La puntuación de cada combinación no cambia.

## Tal modificada (nueva)
Fuente: Ridao Redondo, Pediatr Integral 2021;XXV(1):21-28, tabla IV (atribuida a Golan-Tripto 2018; el original no se abrió). FR por edad, sibilancias, retracciones y SpO₂, 0–3 cada una, total 0–12. Incoherencias de la fuente: tabla leve <5 / moderada 6–8 / grave >8 (el 5 sin banda); algoritmo 0–3 / 4–7 / >8 (el 8 sin banda). Decisión de la app: leve ≤4, moderada 5–8, grave ≥9. FR 70 (<6 m) y 60 (>6 m) figuran en dos categorías: se asignan a la más alta. Pautas por banda: generales del artículo, sin umbral propio.

## Qué se verificó
- Node v2.3.3 → v2.3.4: ninguna escala existente cambia de puntuación, nivel o rótulo; solo textos de Pulmonary Score y la escala nueva.
- Autotest: 436 pruebas; 435 correctas; 1 hallazgo abierto (PEWS 5–6). Mutantes: 458/530; 72 sin detectar, todos equivalentes; 0 reales.
- Chromium: Tal máx. = 12 «grave», 5 = «moderada», 0 = «leve»; Pulmonary Score con las nuevas etiquetas.
- Semáforo amarillo; 5 referencias sin contrastar (GCS bandas, TEP textos, AVPU, Wong-Baker, EVA).

---

# Verificación PedURG v2.3.3 (08/12/2026)

## Wood-Downes-Ferrés
Cuatro fuentes aportadas reproducen la misma tabla: Rivas-Juesas 2018 (anexo 1), el suplemento 1S de Critical Care Science 2025 (que la atribuye a Ferrés 1987, An Esp Pediatr 27:37-40), González Caballero 2001 (tabla 1, sin ventilación, cianosis ni FC) y una diapositiva docente. El original de 1987 no se abrió.
- Antes (v2.3.2, 4 hallazgos abiertos): sibilancias con el valor 3 en «sin estetoscopio»; entrada de aire máx. 2; cianosis hasta 4; nivel de consciencia en lugar de FC; banda «grave» desde 7; rango 0–16.
- Ahora: sibilancias 0–3 (final de espiración, toda la espiración, inspiración y espiración), tiraje 0–3, entrada de aire 0–3 (tórax silente), cianosis 0–1, FC 0–1 (>120 lpm), FR 0–3; total 0–14; leve 1–3, moderada 4–7, grave 8–14. Con 0 puntos la fuente no define banda.
- Observación: Ferrés la publicó en crisis asmática infantil; su uso en bronquiolitis es posterior. Las pautas de actuación siguen sin fuente.

## Qué se verificó
- Node v2.3.2 → v2.3.3: solo cambia Wood-Downes-Ferrés (las demás escalas, idénticas).
- Autotest: 415 pruebas; 414 correctas; 1 hallazgo abierto (PEWS 5–6); 0 fallos de otro tipo. Mutantes: 434/506; 72 sin detectar, todos equivalentes; 0 reales.
- Chromium: máximo de WDF = 14, «Grave».
- Semáforo amarillo; 5 referencias sin contrastar (GCS bandas, TEP textos, AVPU, Wong-Baker, EVA).

## Pendiente
- PEWS 5–6. Originales sin abrir: McCarthy 1982 (solo resumen), Ferrés 1987/1988.

---

## Versión anterior — Verificación PedURG v2.3.2 (08/12/2026)

Solo texto de pantalla, referencia y una prueba nueva; sin cambios de cálculo.

- **Wong-Baker** (Wong y Baker 1988, PMID 3344163; escaneo leído por OCR): 6 caras puntuadas de 0 a 5; la app usa 0, 2, 4, 6, 8, 10 (conversión usada en Miró 2016, doi 10.1002/ejp.704). El estudio incluyó 3–18 años; el 3–12 de la app no figura. Las bandas de intensidad y las pautas analgésicas siguen sin fuente.
- Node v2.3.1 → v2.3.2: 32.987 entradas, salida idéntica.
- Autotest: 411 pruebas; 406 correctas; 5 hallazgos abiertos (4 Wood-Downes-Ferrés y PEWS 5–6); 0 fallos de otro tipo. Semáforo amarillo; 5 referencias sin contrastar (GCS bandas, TEP textos, AVPU, Wong-Baker, EVA).

---

## Versión anterior — Verificación PedURG v2.3.1 (08/12/2026)

Sin cambios de cálculo respecto a v2.3: solo textos de pantalla, referencias y una prueba nueva.

## Contraste con el original
- **PEWS (Monaghan 2005, Paediatr Nurs 17(1):32-35)**: ítems y niveles 0–3 coinciden con la figura 1 (falta en la app el flujo de O₂ del nivel respiratorio). El artículo no da bandas de riesgo: solo «mayor de 4 o columna roja = llamar al equipo completo». Las bandas ≤2 / 3–4 / 5–6 / ≥7 son propias de la app. **Hallazgo abierto**: 5–6 puntos se rotula «riesgo elevado» y en el original ya implican llamar al equipo completo.
- **Vesikari (Ruuska y Vesikari 1990)**: ítems y niveles de la columna de 20 puntos coinciden (la duración de los vómitos salió ilegible en la extracción del PDF). El artículo no define leve/moderada/grave (vienen de anexos de ensayos). Deshidratación: tabla ≥6 %, texto «≥5 %».
- **Yale (McCarthy 1982, DOI 10.1542/peds.70.5.802, PMID 7133831)**: solo el resumen. Respalda ≤10 (2,7 %) y ≥16 (92,3 %). La banda 11–15 (~26 %) procede de una guía secundaria que da límites distintos (11 y 10); sin confirmar.

## Qué se verificó
- Node, v2.3 → v2.3.1: 32.987 entradas; puntuación, nivel y rótulo idénticos en todas las escalas. Solo cambia el texto de acción del PEWS desde 5 puntos.
- Autotest: 410 pruebas; 405 correctas; 5 hallazgos abiertos (4 de Wood-Downes-Ferrés y el PEWS); 0 fallos de otro tipo. Mutantes: 436/508; 72 sin detectar, todos equivalentes; 0 reales.
- Semáforo: amarillo (5 hallazgos abiertos y 5 referencias sin contrastar: GCS (bandas), TEP (textos de actuación), AVPU, Wong-Baker, EVA).

## Pendiente
- Wood-Downes-Ferrés (4 hallazgos) y PEWS 5–6.
- Originales sin abrir: McCarthy 1982 (solo resumen), Ferrés 1987/1988.

---

## Versión anterior — Verificación PedURG v2.3 (08/12/2026)

Añadido sobre v2.2 tras abrir seis originales aportados (Schlapbach 2024, Ross 2012, Dieckmann 2010, Westley 1978, Smith 2002, Friedman 2004).

## Contraste con el original
- **Phoenix 2024**: coincide con la tabla maquetada (respiratorio, PAM por edad, vasoactivos, lactato, coagulación máx. 2, neurológico, sepsis ≥2, shock).
- **Westley**: ítems y puntos coinciden. El artículo no define bandas de gravedad.
- **Pulmonary Score**: FR por edad, sibilancias y esternocleidomastoideo coinciden con la tabla 2. El artículo no da bandas de gravedad.
- **CDS**: los 4 ítems coinciden. Las bandas 0 / 1–4 / 5–8 no figuran en Friedman 2004 (vienen del BMJ 2013).
- **Ross**: las bandas coincidían, los ítems de v2.2 no figuraban en ninguna tabla del artículo.
- **TEP**: dos errores frente a la tabla 4.

## Cambios (decisión del responsable)
- **Ross (lactantes)**: 8 ítems de la tabla 2 (volumen por toma, tiempo por toma, FR, FC, patrón respiratorio, perfusión, S3, hígado), máx. 12; bandas 0–2 / 3–6 / 7–9 / 10–12. Los símbolos «<» y «>» del PDF salen corruptos al extraer el texto y se leyeron por contexto numérico.
- **TEP**: apariencia + trabajo respiratorio anormales con circulación normal = fallo respiratorio (antes «cardiopulmonar»); los tres anormales = fallo cardiopulmonar; apariencia normal con trabajo respiratorio y circulación anormales = «no contemplado en la tabla 4» (antes «fallo respiratorio»). Los textos de actuación siguen sin fuente.

## Qué se verificó
- Node, v2.2 → v2.3: 32.987 entradas; las 20 escalas distintas de Ross y TEP dan salida idéntica; el TEP cambia exactamente en 5 de 8 combinaciones (las previstas).
- Clics en Chromium: TEP (dos combinaciones) y Ross (máximo = 12, IC grave) dan lo esperado; sin errores de consola de la app (solo un fallo de red del entorno).
- Autotest: 408 pruebas; 404 correctas; 4 hallazgos abiertos, todos de Wood-Downes-Ferrés; 0 fallos de otro tipo. Mutantes: 436/508 detectados; 72 sin detectar, todos equivalentes; 0 reales.
- Semáforo: amarillo (4 hallazgos abiertos y 5 referencias sin contrastar: GCS (bandas), TEP (textos de actuación), AVPU, Wong-Baker, EVA).

## Pendiente
- Wood-Downes-Ferrés: 4 hallazgos (banda 7, máximos de ventilación y cianosis, ítems).
- Originales sin abrir: McCarthy 1982, Ferrés 1987/1988, Monaghan 2005, Ruuska & Vesikari 1990.

---

## Versión anterior — Verificación PedURG v2.2 (08/12/2026)

Navegador: Chromium (Playwright), viewport 414×860, sin red. Línea base: v2.0 (02/11/2026).

## Qué cambió respecto a v2.1 (decisiones del responsable)
- **PedCom** según la Tabla 1 de 2023: traqueostomía (3) pasa a casilla propia y la ventilación (0 / 3 permite desconexiones / 4 no permite) queda como desplegable; monitorización y aspiración se suman siempre (la tabla solo declara excluyentes los apartados 1 y 2); nota a: la hemodiálisis suma además +1 de tratamiento hospitalario (se separó «hemodiálisis» de «diálisis peritoneal», porque la nota nombra solo la primera); nota d: con nutrición parenteral no se suma el punto de dieta especial; textos de marcapasos/DAI, medicación y fisioterapia/estimulación psicomotriz.
- **PECARN** según Kuppermann 2009: «no actúa con normalidad según los padres» pasa de alto a riesgo intermedio (casilla nueva en <2 años); definición de mecanismo grave; población de aplicación (TCE <24 h, GCS 14–15, sin mecanismo trivial).
- **NEXUS**: rango de edad y sensibilidad pediátrica (100 %, IC95 % 87,8–100) en el texto.
- **Rochester**: orina ≤10 leucocitos/campo (antes <10).
- **PEWS** (Brighton): niveles 0–3 y textos de la tabla; el sumando «O₂ para SpO₂ >95 %» pasa a «nebulizaciones cada 15 min».
- **Westley**: consciencia 0 / 5.
- **Vesikari**: sin ítem «carácter de las deposiciones»; niveles de diarrea, deposiciones, vómitos, deshidratación (0/2/3) y tratamiento (0/1/2) de la fuente; leve <7. Rango declarado 2–20.
- **Pulmonary Score**: frecuencia respiratoria con 4 niveles (0–3).
- **Wood-Downes-Ferrés**: solo el rango declarado (0–16) y el aviso de fuente parcial.
- **Ross**: 7–9 = moderada (antes grave); 3–6 se rotula «IC leve» (antes «leve-moderada»).
- **CDS**: sin cambios de cálculo; nota en pantalla sobre «moderada/grave».
- **Gorelick**: sin cambios de cálculo; la pantalla declara que es una versión ADAPTADA y enumera las 4 diferencias con la fuente.
- **qSOFA pediátrico → Phoenix 2024** (JAMA 2024;331:665). **Alvarado y Barthel**: retiradas.
- **Sin fuente contrastada**, avisado en pantalla: textos de acción del TEP, bandas del GCS, AVPU, Wong-Baker, EVA/NRS; porcentajes y bandas de Yale (fuentes secundarias).

## Qué se verificó
- Consola: 0 errores ni avisos en v2.2 y en v2.0.
- Escalas sin cambio de cálculo (13: TEP, GCS, AVPU, Rochester, Yale, Gorelick, Wood-Downes-Ferrés, NEXUS, PECARN ≥2, CDS, FLACC, Wong-Baker, EVA): el código de `sc` e `in` es idéntico al de v2.0 (13/13) y la salida es idéntica en 1.950 entradas aleatorias en Chromium (150 por escala; 229 con datos faltantes) y en el recorrido completo de combinaciones en Node.
- Escalas con cambio, comparadas con v2.0 en Node sobre 276.659 entradas (exhaustivo o muestreo) con un criterio de diferencia previsto para cada una; 0 diferencias imprevistas:
  - PEWS, Westley, Pulmonary Score, PECARN <2 (sin la casilla nueva): idénticas.
  - Vesikari: difiere solo en las puntuaciones 5 y 6 (192 de 5.184 entradas).
  - Ross: difiere solo en 3–6 (rótulo) y 7–9 (banda).
  - PedCom (266.480 entradas): la diferencia de puntuación coincide con la que prevén las reglas decididas (monitorización con ventilación, aspiración con traqueostomía, +1 de hemodiálisis, −1 de dieta con parenteral). No se comparó el texto de «Ajustes».
- Clics reales: las 21 escalas dan resultado; las 13 sin cambio dan el mismo texto que en v2.0; Phoenix por clics (respiratorio 1, 2–<5 años, PAM 40, un vasoactivo, 2 de coagulación) da 5 puntos y «shock séptico»; sin datos avisa de los 4 campos obligatorios.
- Autotest: 405 pruebas; 400 correctas; 5 son hallazgos abiertos (abajo); 0 fallos de otro tipo. Mutantes: 432/504 detectados (403 por casos con fuente o propiedades; 29 solo por la instantánea, que no valida); 72 indistinguibles del original (equivalentes probables); 0 no equivalentes sin detectar.
- Mutantes inyectados en la página real (peso de TEP 4→5; `N` sin coma): 2/2 ponen el semáforo en rojo.
- Semáforo: amarillo (5 hallazgos abiertos y 6 referencias sin contrastar).

## Corrección de la v2.1
La v2.1 contaba 15 referencias «sin contrastar»; 6 de ellas (Wood-Downes-Ferrés, Pulmonary Score, PECARN ×2, NEXUS, GCS) sí tenían fuente, pero la tabla las buscaba con otro identificador. En v2.2 son 6, las que de verdad no la tienen.
Además, la auditoría de v2.1 comparó los puntos de cada opción de Vesikari, no los umbrales escritos en sus etiquetas; al alinear los niveles se vieron diferencias de umbral que no constaban en el informe de v2.1 (duración de diarrea 5 d / ≥6 d, deposiciones ≥6, vómitos 2 d / ≥3 d, vómitos/día 2–4 / ≥5, deshidratación 1–5 % / ≥6 %).

## Textos nuevos o reescritos que conviene revisar (no proceden literalmente de una fuente abierta)
- PEWS: nivel 3 de comportamiento («Letárgico / confuso, o respuesta reducida al dolor») y los tres niveles respiratorios sin flujos de O₂ (las versiones difieren).
- Ross: indicación de la banda «IC moderada» («Valorar ingreso y ajuste del tratamiento con cardiología pediátrica»).
- Phoenix: textos de resultado e indicaciones; redondeo de la PAM al entero (regla de la app; la fuente no lo dice).
- Pulmonary Score: umbrales de FR de fuentes secundarias.
- PedCom: separar hemodiálisis y diálisis peritoneal es decisión de implementación (la tabla las pone en una fila); si se marcan ambas, cuenta una sola fila.
- PedCom, lectura literal: traqueostomía y ventilación suman por separado (3+3 = 6, 3+4 = 7) porque la tabla no declara excluyentes esas filas.

## Hallazgos abiertos (5; la app no coincide con la fuente y no se ha decidido)
- TEP: patrón apariencia + trabajo respiratorio anormales con circulación normal: la app rotula «Fallo cardiopulmonar»; la fuente, «Fallo respiratorio».
- Wood-Downes-Ferrés (Rodríguez-Martínez 2018; secundaria): 7 puntos = «grave» en la app, moderada (4–7) en la fuente; ventilación 0–3 (la app, 0–2); cianosis 0–1 (la app llega a 4); la fuente tiene frecuencia cardiaca y no consciencia, al revés que la app. Decisión del responsable: solo se corrigió el rango declarado.

## Diferencias aceptadas y declaradas
- Gorelick (1997): versión adaptada (fontanela en lugar de pulso radial; taquipnea por frecuencia en lugar de patrón respiratorio; FC con >150 y >120; rótulos 5–10 % y >10 % frente a 5–9 % y ≥10 %).
- CDS: 5–8 «grave» en la app; «moderada/grave» en Friedman 2004; «moderada» en Jauregui 2014.

## Qué NO se verificó
- Sin fuente contrastada (6 filas): bandas del GCS, combinación de patrones del TEP y sus textos, AVPU, Wong-Baker, EVA/NRS.
- Fuentes sin abrir en su original: McCarthy 1982 (Yale; bandas y porcentajes solo por fuentes secundarias), Ferrés Mataró 1987 y Ferrés 1988 (Wood-Downes-Ferrés), Monaghan 2005 (PEWS; fragmentos y calculadoras), Ruuska y Vesikari 1990 (anexos de protocolos), Smith 2002 (Pulmonary Score; solo el resumen), PDF maquetado de Phoenix 2024 (tabla leída del texto de la página).
- Dosis y pautas de tratamiento del texto de cada escala: no verificadas.
- No se probó en iPhone/Safari, ni el service worker (se probó con `file://`), ni la instalación como PWA.
- Las pruebas comprueban que el código coincide con lo escrito en la fuente; no validan la utilidad clínica ni el marcado como producto sanitario.
- Otras diferencias menores de redacción de PedCom con la Tabla 1 (p. ej. estimuladores, sondaje vesical) no se han corregido.
- Pendientes de revisión: edad de Rochester (<3 meses; la fuente, ≤60 días) y su casilla de heces (no está en Dagan 1985).
