# Simulación de materiales no metálicos: revisión de los fundamentos químicos y matemáticos de 650 casos de laboratorio

**Carlos Eduardo Mesa Mesa** (ORCID 0000-0001-8068-3654), **Camilo Ernesto Muñoz López**, **Mariana Sofía Acevedo Arias**

Universidad Agustiniana, Bogotá D. C., Colombia. Correspondencia: carlos.mesa@uniagustiniana.edu.co

## Resumen

Se revisan 650 simulaciones obtenidas con el Laboratorio de Materiales No Metálicos, un archivo HTML con trece bancos virtuales (polímeros y elastómeros, cerámicos, vidrio y compuestos), cincuenta casos por banco. Cada caso se ejecutó moviendo los controles del laboratorio y leyendo sus indicadores, sin reimplementar sus resultados. Este artículo reúne las ecuaciones que sustentan cada banco, recalcula de forma independiente los valores clave y señala las limitaciones del modelo que conviene conocer al interpretar los datos. Se verificaron diez valores de referencia, con diferencias menores o iguales al 0,5 %. Se identifican además cuatro inconsistencias de clasificación del laboratorio (estructuras cerámicas y síntesis de LDPE) que deben corregirse antes de usarlo con fines docentes.

**Palabras clave:** polímeros; elastómeros; curado; sinterizado; mecánica de fractura; regla de mezclas; hormigón; simulación educativa.

## 1. Introducción

Los materiales no metálicos gobiernan buena parte del diseño de ingeniería, desde envases de polietileno hasta hormigón estructural. Su comportamiento depende de tres niveles de descripción: la química de la cadena o del enlace (grado de polimerización, entrecruzamiento, radio iónico), los procesos de conformado (viscosidad, cinética de curado, sinterizado) y la respuesta mecánica (módulo, rotura, fractura). Un laboratorio virtual permite recorrer estos tres niveles con controles que serían costosos o lentos en el laboratorio físico. Su valor docente, sin embargo, depende de que las ecuaciones sean explícitas y de que sus resultados sean reproducibles, algo que esta revisión comprueba.

## 2. Método

El laboratorio se ejecutó en un navegador sin interfaz (Chromium controlado con Playwright). Para cada caso, un programa seleccionó el material, ajustó deslizadores y botones y leyó los indicadores, el veredicto y el desarrollo del cálculo que muestra la aplicación. Por eso las tablas reproducen valores del laboratorio. Las curvas continuas de las figuras se calcularon con las mismas ecuaciones y se contrastaron con los puntos del laboratorio.

Los valores de referencia se recalcularon de forma independiente con los datos de entrada reportados (Tabla 1).

**Tabla 1.** Verificación independiente de valores de referencia.

| Magnitud | Ecuación | Recalculado | Informe |
|---|---|---|---|
| Masa molar LDPE, DP = 158 | M = DP · M₀, M₀ = 28,05 g/mol | 4,43 kg/mol | 4,4 kg/mol |
| Cristalinidad LDPE, ρ = 0,886 g/cm³ | X = ρc(ρ − ρa) / [ρ(ρc − ρa)] | 24,1 % | 24 % |
| Módulo G, 2 phr, −80 °C | G = νRT, ν = 150 mol/m³ por phr | 0,48 MPa | 0,48 MPa |
| Módulo G, 2 phr, 100 °C | idem | 0,93 MPa | 0,93 MPa |
| Resistencia Abrams a/c = 0,30 | f′c = 96,5 / 7^(a/c) | 53,8 MPa | 53,8 MPa |
| Resistencia Abrams a/c = 0,50 | idem | 36,5 MPa | 36,5 MPa |
| Resistencia a 1 día, a/c = 0,50 | f(t) = f′c · t / (4 + 0,85 t) | 7,5 MPa | 7,5 MPa |
| Tracción del hormigón | f_t = 0,62 √f(t) | 3,75 MPa | 3,76 MPa |
| Acero para M = 120 kN·m | As = M / (0,9 · d · fy), d = 0,55 m, fy = 420 MPa | 5,8 cm² | 5,8 cm² |
| Longitud crítica de fibra | lc = σf d / (2τ) = 3 400 · 0,013 / (2 · 30) | 0,74 mm | 0,74 mm |

## 3. Fundamentos químicos

### 3.1 Polímeros: masa molar, cristalinidad y clasificación

La masa molar promedio de un polímero de grado de polimerización DP es M = DP · M₀, donde M₀ es la masa de la unidad repetitiva. Para polietileno de DP = 158, M = 4,4 kg/mol.

La cristalinidad másica se estima a partir de la densidad medida ρ con las densidades de referencia de la fase cristalina (ρc = 1,00 g/cm³) y amorfa (ρa = 0,855 g/cm³):

X = ρc(ρ − ρa) / [ρ(ρc − ρa)]

Con ρ = 0,886 g/cm³ se obtiene X = 24 %, valor coherente con un polietileno de baja densidad.

La clasificación del laboratorio depende solo del entrecruzamiento: 0 % corresponde a un termoplástico (las cadenas se separan al calentar); hasta 5 % a un elastómero; por encima de 5 % a un termoestable. Esta regla es la que separa, de forma cualitativa, un material que puede refundirse de uno que no puede hacerlo sin degradarse. La longitud de cadena y la cristalinidad modulan rigidez y resistencia, pero no deciden la reprocesabilidad.

### 3.2 Síntesis: adición y condensación

En la polimerización por adición (polietileno, polipropileno, PVC, poliestireno, PMMA) no se libera subproducto. En la polimerización por condensación, cada enlace formado libera una molécula pequeña, generalmente agua, cuya masa por kilogramo de polímero es aproximadamente n · 18,015 · (DP / M), con n = 2 para el nylon 6,6 y n = 1 en los demás condensados.

**Observación.** El laboratorio asigna el mecanismo por condensación a algunos casos de LDPE, y en esos casos calcula unos 642 g de agua por kilogramo de polímero. Esto es físicamente incorrecto, porque el LDPE se obtiene por adición vía radicales libres. El propio laboratorio advierte la inconsistencia en el texto, pero el indicador numérico sigue mostrando el valor. Recomendamos bloquear esa combinación.

### 3.3 Cinética de curado de resinas termoestables

El grado de curado α evoluciona como

dα/dt = k(1 − α)^f, con k = A e^(−Ea/RT)

La temperatura de transición vítrea se describe con la ecuación de DiBenedetto,

Tg = Tg0 + (Tg∞ − Tg0) λα / [1 − (1 − λ)α], con λ = 0,4

Cuando Tg supera la temperatura de curado, la reacción se frena por vitrificación. El laboratorio modela este efecto con un factor f = e^(−(Tg − T)/2,5) cuando Tg > T. Este mecanismo explica el resultado central del banco: en la epoxi a 80 °C el curado pasa de 77 % a 78 % al ir de 12 h a 24 h, porque el material ya está vitrificado. El tiempo no compensa una temperatura insuficiente; se requiere un poscurado a mayor temperatura.

De las 46 corridas de curado, solo diez alcanzaron curado completo: epoxi a 160 °C (cuatro tiempos) y poliéster a 120 °C (cuatro) y 160 °C (dos). La fenólica no pasó de 93 % en toda la cuadrícula, lo que es consistente con que su temperatura de curado de referencia (cerca de 250 °C) queda fuera del rango del control.

### 3.4 Estructuras cerámicas y regla de radios

El número de coordinación NC se asigna con la razón de radios rc/ra del catión y el anión. Los rangos usados por el laboratorio son NC = 8 si la razón supera 0,732; NC = 6 entre 0,414 y 0,732; NC = 4 entre 0,225 y 0,414; y NC = 3 o 2 para razones menores. La estructura se asigna a partir del NC y de la fórmula.

Este modelo describe bien la tendencia general, pero el propio análisis del banco detecta tres errores de clasificación: Al₂S₃ se rotula como corindón por error de comprobación de la fórmula; CaCl₂ se rotula como fluorita cuando su NC es 6; y el ZnO real es wurtzita, no NaCl. Recomendamos corregir la rutina de asignación de tipo estructural para que compare la fórmula completa y no solo su prefijo.

## 4. Fundamentos matemáticos y mecánicos

### 4.1 Viscosidad y ventanas de procesado

La viscosidad se describe con una ley de tipo Arrhenius sobre la temperatura de fusión Tm en semicristalinos, y con una ley de tipo WLF sobre Tg en amorfos. Para la inyección, la ventana de temperatura de cada polímero es el intervalo en que la viscosidad cae dentro del rango admisible para el proceso.

Los resultados muestran un contraste claro entre procesos. En los semicristalinos, la ventana de soplado es muy estrecha, de 6 a 12 °C (por ejemplo, 255 a 261 °C para PET y nylon 6,6), frente a 40 a 80 °C en inyección. La inyección a 380 °C degrada a ocho de diez polímeros.

El laboratorio marca degradación a partir de Tm + 120 °C. Esta regla es una aproximación de primer orden, no una cinética de degradación, y debe interpretarse como criterio docente.

### 4.2 Sinterizado de cerámicos

La densidad evoluciona como ρ(t) = 1 − (1 − ρ₀)e^(−kt), con k = 2,4 × 10¹² e^(−450 000/RT)/d₀. El tamaño de grano sigue d = d₀² + K t (0,3 + ρ), con K = 2,5 × 10¹⁵ e^(−520 000/RT).

El resultado más relevante es la dependencia con el tamaño de partícula. A 1 550 °C y 2 h, polvo de 0,2 µm alcanza 98 % de densidad y 410 a 420 MPa de resistencia, mientras que con 1 µm solo se llega a 76 a 79 % y con 5 µm a 60 a 66 %. El mejor caso del banco es la simulación 36 (prensado isostático, 0,2 µm, 1 550 °C, 2 h), con 420 MPa.

A 1 700 °C, la resistencia baja de su máximo a 393 MPa a las 12 h, por crecimiento de grano; el informe lo atribuye al efecto Hall–Petch, es decir, a que un grano más grande reduce la resistencia.

### 4.3 Fractura frágil y choque térmico

La resistencia de un material frágil con defecto de tamaño a es

σf = K_Ic / (Y √(πa)), con Y = 1,12

y el salto térmico tolerado es ΔTc = σf(1 − ν)/(Eα). Como σf ∝ 1/√a, un defecto cuatro veces mayor reduce la resistencia a la mitad. Para alcanzar 500 MPa, el defecto admisible es de unos 9 µm en alúmina y SiC, 36 µm en nitruro de silicio y 82 µm en circonia, cuya tenacidad tolera defectos casi diez veces mayores.

Con defectos de 100 µm, el choque térmico tolerado es 222 °C para el nitruro de silicio, 149 °C para la circonia, 74 °C para el SiC y 38 °C para la alúmina.

**Limitación.** La fórmula de ΔTc no incluye la conductividad térmica. Con la conductividad de la circonia (2,5 W/m·K), el modelo produce valores de ΔTc (1 490 °C) y σf (4 534 MPa) que superan lo físicamente admisible para una cerámica. Las cifras de choque térmico deben tomarse como cotas superiores.

### 4.4 Vidrio templado

El vidrio templado se modela con la viscosidad log η = A + B/(T − T₀) (Vogel–Fulcher–Tammann), ajustada en tres puntos característicos, con número de Biot Bi = h(e/2)/k y compresión superficial

σs = [0,6 E α (T_abl − T_def) / (1 − ν)] · 1 / (1 + Bi)

El criterio de seguridad es σs ≥ 69 MPa. Para el vidrio sodocálcico, σs crece con Bi y se satura cerca de 108 MPa; con k = 1 W/m·K se requiere Bi ≥ 1,8, es decir h·e ≳ 3 500 (por ejemplo, h = 500 con e ≥ 7,1 mm). El borosilicato tiene un techo de unos 48 MPa por su baja dilatación, y la sílice fundida de unos 18 MPa. Por tanto, ninguna combinación de borosilicato alcanza la categoría de seguridad (máximo 44 MPa).

## 5. Fundamentos de elastómeros

Según la teoría de la elasticidad entrópica, el módulo de corte de una red de caucho es

G = νRT, con ν = 150 mol/m³ por phr de azufre (mínimo 5 phr en el laboratorio)

La densidad de entrecruzamientos ν crece con el azufre. Para E = 3G y un estiramiento λ en tracción uniaxial, el esfuerzo nominal es σ = G(λ − 1/λ²). La masa entre entrecruzamientos es Mc = ρ/ν.

Con 2 phr, G va de 0,48 MPa a −80 °C a 0,93 MPa a 100 °C, lo que confirma la dependencia lineal con T. El laboratorio aplica además un refuerzo de la forma 1 + 0,6(λ − 4)² para λ > 4 en caucho natural y neopreno, por cristalización inducida por estiramiento.

Con 2 phr y λ = 2, el esfuerzo es σ ≈ 1,3 MPa a 25 °C, valor recalculado con las ecuaciones anteriores. El neopreno tiene el Mc más alto por su mayor densidad, y el laboratorio no distingue mecánicamente entre elastómeros a igual azufre, temperatura y estiramiento, salvo por la cristalización y Mc.

## 6. Compuestos

### 6.1 Fibras y regla de mezclas

Para fibra y matriz con fracciones ff y fm = 1 − ff − fv, las propiedades longitudinales se estiman por isodeformación y las transversales por isoesfuerzo:

E₁ = E_f f_f + E_m f_m, E₂ = [f_f/E_f + f_m/E_m]⁻¹ (1 − 1,5 f_v)

La carga de la fibra en la dirección longitudinal es F_f / (F_f + F_m), con F_f / F_m = E_f f_f / (E_m f_m). La rigidez a un ángulo θ sigue la expresión clásica de la teoría de laminados (Jones, 1999); el laboratorio la aplica con coeficientes de Poisson νf = 0,22 y νm = 0,35.

Los resultados muestran anisotropía marcada. Un compuesto con fibra de carbono da 37,4 GPa a 0° y 5,8 GPa a 90°, una relación de 6,4. Con 20° de desviación, la rigidez cae más de la mitad (de 27,1 a 11,3 GPa en la simulación 25). La fibra de carbono da la mayor rigidez longitudinal (161 GPa con 70 % en PP), y el vidrio S la mayor resistencia longitudinal.

Para fibra corta, la eficiencia de longitud η_l = 1 − l_c/(2l) (0 si l ≤ l_c/2; 1 en fibra continua) y la longitud crítica l_c = σf d / (2τ) determinan la fracción de carga transmitida. Con fibras de 0,3 mm o menos, η_l = 0 y el módulo se reduce al de la matriz (2,1 GPa).

**Limitación.** La fórmula E₂ = (1 − 1,5 f_v) solo reduce la densidad y el módulo transversal; no afecta a E₁ ni a σ₁. Las cavidades, por tanto, no modifican la resistencia longitudinal en el modelo, lo que puede ser inadecuado en laminados con porosidad alta.

### 6.2 Hormigón

La resistencia a compresión a 28 días sigue la ley de Abrams, f′c28 = 96,5 / 7^(a/c) MPa. A la edad t en días, f(t) = f′c28 · t / (4 + 0,85 t), y la resistencia a tracción es f_t = 0,62 √f(t). Con a/c = 0,30, f′c = 53,8 MPa; con a/c = 0,50, 36,5 MPa.

Para vigas, el momento es M = qL²/8. Sin refuerzo, una viga de 8 m con carga distribuida exige unos 11,1 MPa de tracción, y el hormigón solo resiste de 2,8 a 4,6 MPa, por lo que se agrieta en todos los casos (simulaciones 1 a 17). Con barras, el acero necesario es As = M / (0,9 · d · fy). Con M = 120 kN·m se obtiene As = 5,8 cm²; con M = 214 kN·m, 10,3 cm².

Para pretensado con excentricidad e = 0,20 m, A = 0,18 m² y S = 0,018 m³, las tensiones en fibra inferior y superior son σinf = −P/A − Pe/S + M/S y σsup = −P/A + Pe/S − M/S. Con 400 kN, la viga de 8 m mantiene forma uniforme; a partir de 2 000 kN, la compresión supera 0,45 f′(t).

**Limitación.** El informe indica que la revisión de tracción no se aplica en todos los escenarios. Con la viga de 12 m y 40 kN/m, ni 2 000 kN bastan para evitar la tracción en la fibra inferior, y el veredicto no lo señala con claridad.

## 7. Discusión

Las simulaciones reproducen el comportamiento esperado en cada banco, con dos resultados especialmente pedagógicos: la diferencia entre reprocesabilidad y entrecruzamiento en polímeros, y la dependencia del sinterizado con el tamaño de partícula en cerámicos. Las ecuaciones son explícitas, y los valores de referencia se reproducen con diferencias menores o iguales al 0,5 %.

El modelo tiene limitaciones que deben declararse en cualquier uso docente: (i) clasificaciones estructurales y de síntesis incorrectas en algunos casos; (ii) ausencia de conductividad térmica en el choque térmico; (iii) falta de un mecanismo explícito de crecimiento de grano en el sinterizado; (iv) reglas de degradación heurísticas; y (v) cavidades sin efecto sobre la resistencia longitudinal.

Además, el laboratorio asigna la misma viscosidad a PVC, PS, PMMA y policarbonato a igual distancia sobre su Tg, y la misma ventana de procesado a PET y nylon 6,6, porque comparten Tm. Esta simplificación debe reconocerse al presentar los resultados.

## 8. Conclusiones

Los trece bancos del laboratorio reúnen ecuaciones clásicas de la química de polímeros, la cinética de curado, la mecánica de fractura, la teoría de elastómeros y la mecánica de compuestos y de hormigón. Los diez valores de referencia se reproducen de forma independiente. Antes de un uso docente generalizado se recomienda corregir los errores de clasificación (LDPE por condensación, Al₂S₃, CaCl₂ y ZnO), incorporar la conductividad térmica en el choque térmico y declarar explícitamente las simplificaciones de viscosidad y de degradación.

## Agradecimientos

Los autores agradecen a los estudiantes que ejecutaron las simulaciones en el curso de Ciencia de Materiales de la Universidad Agustiniana.

## Referencias

- Jones, R. M. (1999). *Mechanics of composite materials* (2.ª ed.). Taylor & Francis.
- Callister, W. D., & Rethwisch, D. G. (2018). *Materials science and engineering: An introduction* (10.ª ed.). Wiley.
- DiBenedetto, A. T. (1987). Prediction of the glass transition temperature of polymers: A model based on the principle of corresponding states. *Journal of Polymer Science Part B*, 25(9), 1949–1969.
- Flory, P. J. (1953). *Principles of polymer chemistry*. Cornell University Press.
- Kingery, W. D., Bowen, H. K., & Uhlmann, D. R. (1976). *Introduction to ceramics* (2.ª ed.). Wiley.
- Rubinstein, M., & Colby, R. H. (2003). *Polymer physics*. Oxford University Press.
- Shackelford, J. F. (2015). *Introduction to materials science for engineers* (8.ª ed.). Pearson.
- Abrams, D. A. (1918). *Design of concrete mixtures* (Bulletin 1). Lewis Institute.
- Hertzberg, R. W., Vinci, R. P., & Hertzberg, J. L. (2012). *Deformation and fracture mechanics of engineering materials* (5.ª ed.). Wiley.

*Nota de revisión:* las referencias se tomaron de la bibliografía clásica de la asignatura; deben verificarse con su DOI antes de publicar la versión final.
