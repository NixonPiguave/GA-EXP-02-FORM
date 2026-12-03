# Coevaluación de exposiciones — COMMIT 2

**Evaluador:** Nixon Antonio Piguave Montaño.  
**Mi grupo:** Grupo 5 (MPSZ), Mensajería — PUB/SUB (MQTT, JMS y otro).

Este avance conserva las evaluaciones del 26 de noviembre y añade las del 3 de diciembre de 2026. Cada equipo o intervención complementaria tiene su sección, evidencias, niveles, cálculo y retroalimentación.

| Fecha | Equipo / intervención | Tema | Horario | Nota sugerida |
| --- | --- | --- | --- | --- |
| 26-11-2026 | GGHL | T7 — Computación paralela | 08:30–09:00 | 5,5/10 |
| 26-11-2026 | Grupo 2 (LMRT) | T1 RPC; T2 gRPC; T3 RMI | 09:05–09:30 | 5,25/10 ≈ 5,3/10 |
| 03-12-2026 | CCEG | T6 — SOAP/REST | 07:40–08:00 aproximadamente | 6,375/10 ≈ 6,4/10 |
| 03-12-2026 | EJPZ | T4 — TCP/UDP y WebSockets | 08:00–08:50 | 7,0/10 |
| 03-12-2026 | Grupo 2 (LMRT), Byron Loor | Llamadas bloqueantes y no bloqueantes | 09:30–09:40 | 5,875/10 ≈ 5,9/10 |

La valoración de Loor corresponde únicamente a su intervención complementaria. No reemplaza ni promedia automáticamente la cuenta del grupo 2 registrada el 26 de noviembre.

## Estructura

```text
COMMIT 2/
├── hojas_campo/
│   ├── captura_GGHL.png
│   ├── captura_LMRT.png
│   ├── captura_CCEG.png
│   ├── captura_EJPZ.png
│   └── captura_Loor.png
├── .gitignore
├── README.md
├── informe.pdf
└── informe.tex
```

`informe.tex` contiene el documento completo y su formato. No depende de otros archivos `.tex`. Las capturas se conservan sin alterar.

## Compilación después de clonar

Con TeX Live o MiKTeX, abra una terminal en la carpeta que contiene `informe.tex` y ejecute:

```sh
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
```

Se genera `informe.pdf`. Se utilizan los paquetes habituales `inputenc`, `fontenc`, `lmodern`, `geometry`, `array`, `tabularx`, `booktabs`, `xcolor`, `amsmath`, `fancyhdr` e `hyperref`.

Alternativa con Tectonic:

```sh
tectonic informe.tex
```

## Cálculo

La nota se obtiene como `(10·D1 + 20·D2 + 15·D3 + 20·D4 + 25·D5 + 10·D6) / 4 · 0,1`. El informe muestra la sustitución y la cuenta de cada sección.

| Sección nueva | D1 | D2 | D3 | D4 | D5 | D6 | Suma ponderada |
| --- | --- | --- | --- | --- | --- | --- | --- |
| CCEG | 3 | 2 | 3 | 3 | 2 | 3 | 255 |
| EJPZ | 3 | 2 | 3 | 3 | 3 | 3 | 280 |
| Byron Loor | 2 | 2 | 2 | 2 | 3 | 3 | 235 |

Observé referencias bibliográficas en las tres exposiciones del 3 de diciembre. La presencia de bibliografía no acredita por sí sola todos los requisitos del nivel 4 de D6.

Los soportes disponibles son capturas digitales de mis apuntes. Para el SGA corresponde un PDF aparte de una página con carátula y URL pública del repositorio en una sola línea. La declaración de uso de inteligencia artificial está al final del informe.
