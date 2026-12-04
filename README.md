# GA-EXP-02 – FORM: Coevaluación de la exposición del Primer Corte

**Asignatura:** Aplicaciones Distribuidas (ISR-701) · UTEQ
**Docente:** Prof. Gleiston C. Guerrero-Ulloa, PhD
**Estudiante:** Sánchez Vera Darwin Joel · Grupo 5 – LSZ

Este repositorio contiene mi coevaluación individual de las exposiciones de
los **Grupos 1, 2, 3 y 4**. No evalúo al Grupo 5 porque es mi equipo.

| Equipo | Tema | Fecha | Nota sugerida |
|---|---|---|---|
| Grupo 1 – BMRZ | T6 Servicios SOAP/REST | 26/11/2026 | 8,1 |
| Grupo 2 – LPQZ | T2 gRPC | 26/11/2026 | 4,4 |
| Grupo 3 – BCM | T4 Sockets TCP/UDP y WebSockets | 26/11/2026 | 7,4 |
| Grupo 4 – CMM | Computación en la nube (caso Spotify) | 03/12/2026 | 8,8 |

## Contenido

```
.
├── informe/
│   ├── informe.tex        # Fuente LaTeX del informe completo
│   └── informe.pdf        # Informe compilado
├── sga/
│   ├── caratula_sga.tex   # Fuente del PDF de una página para el SGA
│   └── caratula_sga.pdf   # PDF de una página (carátula + URL del repositorio)
├── hojas_campo/
│   ├── equipo_01.jpg      # Hoja de campo del Grupo 1 – BMRZ
│   ├── equipo_02.jpg      # Hoja de campo del Grupo 2 – LPQZ
│   ├── equipo_03.jpg      # Hoja de campo del Grupo 3 – BCM
│   └── equipo_04.jpg      # Hoja de campo del Grupo 4 – CMM
└── README.md
```

* **Informe:** `informe/informe.tex` genera `informe/informe.pdf`. Tiene una
  sección por equipo con identificación, niveles D1–D6 con su evidencia y
  justificación, cálculo de la nota, fortaleza y mejora. Al final se anexan
  las fotografías de las hojas.
* **Hojas de campo:** en `hojas_campo/` están las fotos sin editar de las hojas
  que llené durante cada exposición.
* **PDF para el SGA:** `sga/caratula_sga.pdf` es el único archivo que se sube
  al SGA. Tiene una sola página, con la carátula y la URL del repositorio.

## Requisitos

Necesitas una distribución de LaTeX que incluya `pdflatex` y `latexmk`:

* **Windows:** [MiKTeX](https://miktex.org/download). Instala automáticamente
  los paquetes que falten la primera vez que compilas. `latexmk` necesita Perl;
  MiKTeX lo pide si no está instalado (por ejemplo,
  [Strawberry Perl](https://strawberryperl.com/)).
* **Linux (Debian/Ubuntu):**
  `sudo apt install texlive-latex-extra texlive-lang-spanish latexmk`
* **macOS:** [MacTeX](https://www.tug.org/mactex/).

El documento usa paquetes estándar: `babel` (español), `lmodern`, `geometry`,
`graphicx`, `tabularx`, `booktabs`, `xcolor`, `enumitem`, `titlesec`,
`fancyhdr`, `needspace`, `caption`, `xurl` y `hyperref`. No necesita BibTeX ni
Biber, porque la bibliografía está escrita dentro del `.tex`.

## Cómo clonar y compilar

```bash
git clone https://github.com/DarwinDevCode/GA-EXP-02--FORM.git
cd GA-EXP-02--FORM
```

### Informe completo

```bash
cd informe
latexmk -pdf informe.tex
```

Si no tienes `latexmk`, ejecuta `pdflatex` **dos veces** para que se generen
el índice y las referencias:

```bash
cd informe
pdflatex informe.tex
pdflatex informe.tex
```

El resultado queda en `informe/informe.pdf`. Compila siempre desde la carpeta
`informe/`, porque las imágenes se cargan con la ruta relativa
`../hojas_campo/`.

### PDF de una página para el SGA

```bash
cd sga
latexmk -pdf caratula_sga.tex
```

También puedes usar `pdflatex caratula_sga.tex`. El resultado queda en
`sga/caratula_sga.pdf`.

### Limpiar archivos auxiliares

```bash
latexmk -c
```

Ejecútalo dentro de `informe/` o de `sga/`. Borra los auxiliares y conserva
el PDF.
