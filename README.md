# Coevaluación de exposiciones — COMMIT 1

**Evaluador:** Nixon Antonio Piguave Montaño.  
**Grupo:** 5 (MPSZ), Mensajería — PUB/SUB (MQTT, JMS y otro).  
**Equipo evaluado:** GGHL. **Tema:** T7 — Computación paralela.  
**Sesión:** 26-11-2026, 08:30–09:00 (30 minutos).

## Estructura

```text
COMMIT 1/
├── hojas_campo/
├── .gitignore
├── README.md
├── informe.pdf
└── informe.tex
```

`informe.tex` contiene todo el informe, sus datos y su formato. No depende de otros archivos `.tex`. La captura de apuntes se conserva en `hojas_campo/`.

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



