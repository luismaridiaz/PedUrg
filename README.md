# PedURG · Urgencias Pediátricas

PWA de escalas clínicas para Urgencias Pediátricas (Hospital Valle del Nalón, HVN). 22 escalas en 7 categorías. Funciona offline una vez instalada.

**v2.3.20 (08/12/2026)**: modo oscuro/claro (botón en la cabecera; por defecto sigue el del dispositivo y recuerda la elección), siglas con globo explicativo (al pasar el ratón o al tocar) y glosario de siglas (botón 📖). Se corrigen cuatro `calc()` mal escritos que dejaban sin margen de seguridad la cabecera y la hoja inferior en iPhone con muesca. Sin cambios clínicos.

**v2.3.19 (08/12/2026)**: el rótulo del hospital pasa de «H. Regional Málaga» a «HVN». Sin otros cambios.

**v2.3.18 (08/12/2026)**: decisiones del autor: bandas de Wong-Baker según SEUP (0 sin dolor, 2 leve, 4–6 moderado, 8–10 intenso); en FLACC intenso, fentanilo intranasal 1–2 µg/kg en lugar de morfina intranasal; texto de shock descompensado ampliado con SEUP 2024 y ERC 2021. Todas las referencias de la tabla quedan contrastadas.

**v2.3.17 (08/12/2026)**: solo notas y referencias, sin cambios de resultado. TEP contrastado con SEUP 2024 (estabilización inicial y shock) y ERC 2021; bandas de FLACC y morfina IV/SC y fentanilo intranasal contrastados con el algoritmo SEUP de dolor agudo. Pendiente de decisión: bandas de Wong-Baker (SEUP difiere de Tsze) y morfina intranasal (sin fuente).

**v2.3.16 (08/12/2026)**: decisión del autor: ibuprofeno 7–10 mg/kg por toma cada 6–8 h, máximo 30 mg/kg/día, no en <3 meses (AGAPap 2022), en FLACC, Wong-Baker y EVA leve; antes 10 mg/kg sin intervalo. Morfina y fentanilo siguen sin fuente.

**v2.3.15 (08/12/2026)**: solo notas y referencias, sin cambios de resultado. Las bandas del GCS (13–15 / 9–12 / ≤8) quedan contrastadas con NICE NG232 (2023). Paracetamol 15 mg/kg contrastado con AGAPap 2022. Discrepancia abierta: AGAPap da ibuprofeno 20–30 mg/kg/día cada 6–8 h (≈7 mg/kg por toma), la app usa 10 mg/kg. Morfina y fentanilo siguen sin fuente.

**v2.3.14 (08/12/2026)**: decisión del autor: bandas del dolor según Tsze (escala numérica verbal 2022: 0–1 sin dolor, 2–5 leve, 6–7 moderado, 8–10 intenso; caras 2018: 0 y 2 sin dolor, 4 leve, 6 moderado, 8 y 10 intenso) y GCS leve = 13–15 (Holmes 2005), moderado 9–12, grave ≤8. Cambia el nivel o el texto de resultado del GCS con 13 puntos, de las caras 2 y 4 de Wong-Baker y de la EVA con 1, 4, 5 y 7 puntos (detalle en VERIFICACION.md).

**v2.3.13 (08/12/2026)**: abiertos Holmes 2005 (tabla 2, escala pediátrica de James), Tsze 2018 (FPS-R) y Tsze 2022 (escala numérica verbal). GCS pediátrico: etiquetas verbales alineadas con la tabla 2 y retirada la regla «llanto fuerte = verbal 5», que contradecía la fuente. Dolor: Wong-Baker y EVA declaran que las bandas empíricas de Tsze difieren de las de la pantalla. No cambia ningún valor ni cálculo.

**v2.3.12 (08/12/2026)**: abierto el texto completo de Nuttall 2018 (BMJ Open 8:e023216). AVPU: medianas de GCS por edad contrastadas (A 15; V 14 en <5 años y 13 en ≥5; P 8 y 11; U 3), con los RIC y los demás estudios de su tabla 4. «V ≈13, P ≈8» procede de adultos (Kelly: intoxicaciones; McNarry: neurocirugía). Solo cambia la nota; ningún cálculo.

**v2.3.11 (08/12/2026)**: AVPU: la equivalencia «V ≈13, P ≈8» se sustituye por datos pediátricos que dependen de la edad (V mediana 14 en <5 años y 13 en ≥5; P mediana 8 y 11; rangos muy amplios) y se declara su origen adulto. Solo cambian textos; ningún cálculo. La referencia sigue sin contrastar: solo se leyeron resúmenes.

**v2.3.10 (08/12/2026)**: TEP: las pautas de shock compensado (bolos de 10–20 mL/kg de cristaloide isotónico con reevaluación; solo shock séptico o hipovolémico) y de fallo cardiopulmonar (RCP si FC <60/min con mala perfusión pese a oxigenación y ventilación eficaces) siguen las guías AHA 2020 de SVA pediátrico. Las demás pautas del TEP siguen sin fuente. Cambian solo esos dos textos; ningún cálculo.

**v2.3.9 (08/12/2026)**: abiertos Reilly 1988 (GCS pediátrico de Adelaida) y las guías AHA 2020 de SVA pediátrico (Topjian). Reilly describe otra escala distinta de la adaptación de la pantalla; la AHA no contiene el TEP y respalda solo en parte sus textos de actuación. Las notas de GCS pediátrico y TEP lo declaran. Solo cambian textos; ningún cálculo.

**v2.3.8 (08/12/2026)**: abierto Teasdale y Jennett 1976 (Acta Neurochir 34:45-55). La figura 1 confirma la numeración del GCS de la app (ojos 4–1, verbal 5–1, motor 6–1 con retirada y flexión anormal separadas, total 3–15). El artículo no da bandas de gravedad ni trata población pediátrica. Solo cambian textos; ningún cálculo.

**v2.3.7 (08/12/2026)**: abierto Teasdale y Jennett 1974 (Lancet 2:81-4). La pantalla del GCS declara que el artículo define ojos (4 niveles) y verbal (5 niveles), pero el motor tiene 5 niveles sin separar flexión normal y anormal, no hay números ni suma total, y no define coma en términos absolutos: la numeración motora 1–6 y el total 3–15 son de la revisión de 1976 (no abierta). Solo cambian textos; ningún cálculo.

**v2.3.6 (08/12/2026)**: PEWS aplica la regla de la columna roja de Monaghan 2005 (figura 1 comprobada en el PDF): un ítem con 3 puntos sube el nivel a alto aunque el total sea menor (rótulo «Columna roja — Actuar»). Solo cambia PEWS cuando hay un ítem en 3 y el total es ≤4.

**v2.3.5 (08/12/2026)**: PEWS: las puntuaciones 5–6 pasan a nivel alto (rojo) para respetar el umbral «mayor de 4 = llamar al equipo completo» de Monaghan 2005. Cierra el único hallazgo abierto. Sin otros cambios de cálculo.

**v2.3.4 (08/12/2026)**: Pulmonary Score alineado con GEMA 5.0 (Pellegrini 2021): ítem de esternocleidomastoideo, bandas con SpO₂ (>94 / 91–94 / <91; manda la más grave), regla de sibilancias=3 declarada y errata del «31-35» anotada. Nueva escala: Tal modificada para bronquiolitis (Ridao 2021, tabla IV); la fuente es incoherente en las bandas (tabla: leve <5, moderada 6–8, grave >8; algoritmo: 0–3 / 4–7 / >8) y la app trata 5 y 8 como moderada.

**v2.3.3 (08/12/2026)**: Wood-Downes-Ferrés alineada con la tabla de Ferrés 1987 tal como la reproducen Rivas-Juesas 2018, Crit Care Sci 2025 y González Caballero 2001 (el original no se abrió): 6 ítems, total 0–14, leve 1–3, moderada 4–7, grave 8–14. Se retiran el nivel de consciencia, la cianosis de valor 4 y la banda «muy grave».

**v2.3.2 (08/12/2026)**: abierto el original de Wong y Baker 1988 (6 caras de 0 a 5): la pantalla declara que 0–10 es conversión y que la edad 3–12 no figura en la fuente (el estudio incluyó 3–18). Sin cambios de cálculo.

**v2.3.1 (08/12/2026)**: abiertos los originales de Monaghan 2005 (PEWS) y Ruuska y Vesikari 1990. PEWS declara que las bandas son propias de la app y recoge la regla del original (>4 = llamar al equipo completo); Vesikari y Yale con notas de qué bandas no están en el original. Sin cambios de cálculo.

**v2.3 (08/12/2026)**: Ross pasa a los 8 ítems de la tabla 2 de Ross 2012 (lactantes) y el TEP sigue la tabla 4 de Dieckmann 2010 (fallo respiratorio y fallo cardiopulmonar corregidos; combinación ausente de la tabla declarada «no contemplada»). Contrastados con el original: Phoenix, Ross, TEP, Westley, Pulmonary Score y CDS. Ver `VERIFICACION.md`.

**v2.2 (08/12/2026)**: correcciones tras la auditoría contra las fuentes originales (PedCom 2023, PECARN, NEXUS, Rochester, PEWS Brighton, Westley, Vesikari, Pulmonary Score, Ross), Gorelick marcada como versión adaptada, qSOFA pediátrico sustituido por los criterios Phoenix 2024, Alvarado y Barthel (escalas de adultos) retirados y avisos de «sin fuente contrastada» en pantalla. Ver `VERIFICACION.md`.

**v2.1 (08/12/2026)**: motor de cálculo separado de la interfaz (`Engine`), autotest con semáforo visible en la cabecera (casos con fuente, propiedades, mutantes, tabla de referencias). Sin cambios en cálculos ni textos clínicos.

**v2.0 (02/11/2026)**: PedCom reescrita con los ítems de la versión validada 2023, validación de campos, copiar resultado, aviso de apoyo a la decisión.

Herramienta de apoyo a la decisión clínica. Las dosis mostradas son orientativas y NO están verificadas.
