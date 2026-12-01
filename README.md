# Coevaluación de exposiciones 

**Evaluador:** Nixon Antonio Piguave Montaño.  
**Grupo:** 5 (MPSZ), Mensajería — PUB/SUB (MQTT, JMS y otro).  
**Sesión:** 26-11-2026.

| Equipo evaluado | Temas | Horario | Duración | Nota sugerida |
| --- | --- | --- | --- | --- |
| GGHL | T7 — Computación paralela | 08:30–09:00 | 30 minutos | 5,5/10 |
| Grupo 2 (LMRT): Mera, Loor, Reinoso y Toaquiza | T1 RPC; T2 gRPC; T3 RMI | 09:05–09:30 | 25 minutos | 5,25/10 ≈ 5,3/10 |

## Estructura

```text
COMMIT 1/
├── hojas_campo/
├── .gitignore
├── README.md
├── informe.pdf
└── informe.tex
```

`informe.tex` contiene todo el informe, sus datos y su formato, con una sección por equipo observado el mismo día. No depende de otros archivos `.tex`. Las capturas originales de los apuntes se conservan en `hojas_campo/captura_GGHL.png` y `hojas_campo/captura_LMRT.png`.

## Compilación

Después de clonar el repositorio público, abra una terminal en la carpeta que contiene `informe.tex`. Con una distribución LaTeX actual (TeX Live o MiKTeX), ejecute:

```sh
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
pdflatex -interaction=nonstopmode -halt-on-error informe.tex
```

Se genera `informe.pdf`. Los paquetes utilizados son `inputenc`, `fontenc`, `lmodern`, `geometry`, `array`, `tabularx`, `booktabs`, `xcolor`, `amsmath`, `fancyhdr` e `hyperref`.

Alternativa con Tectonic:

```sh
tectonic informe.tex
```

## Contenido del informe

Cada sección incluye identificación del equipo y de la sesión, observaciones, niveles D1–D6 con justificación, cálculo de la nota, fortaleza y mejora accionable. Al final figura la declaración de uso de inteligencia artificial.

Los niveles de GGHL son 3, 2, 2, 2, 2 y 3; su suma ponderada es 220 y su nota sugerida es 5,5/10. Los niveles de LMRT son 2, 2, 2, 2, 2 y 3; su suma ponderada es 210 y su nota sugerida es 5,25/10, redondeada a 5,3/10. La valoración de LMRT comprende únicamente las intervenciones de esta sesión; Loor quedó para la siguiente clase.

La valoración se basa en mis apuntes : GGHL presentó siete referencias con DOI y URL; en el material de LMRT observé referencias visibles. Los soportes conservados en `hojas_campo/` son capturas digitales; la guía exige fotografías de las hojas manuscritas. La entrega por el SGA consiste en un PDF de una página con carátula y la URL pública del repositorio, y se gestiona por separado.

