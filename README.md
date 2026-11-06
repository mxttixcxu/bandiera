# Bandiera di Cuba in CSS Puro

Progetto per il corso di **Tecnologie Web** (2° Anno).

Realizzazione della bandiera ufficiale di Cuba (*La Estrella Solitaria*) nel rispetto rigoroso di tutti i vincoli didattici e geometrici assegnati.

---

## 📋 Vincoli di Progetto Rispettati

1. **CSS Puro**: Nessun framework o libreria esterna.
2. **Solo `<div>`**: Struttura HTML composta unicamente da elementi `<div>`.
3. **Solo `position: absolute`**: Ogni elemento posizionato utilizza tassativamente `position: absolute`.
4. **Solo unità di misura `vh` e `vw`**: Ogni dimensione e coordinata (`width`, `height`, `top`, `left`, `margin`, `padding`, `clip-path`) è espressa in viewport units (`vh` e `vw`).
5. **Struttura dei file**:
   - `flag.html`: Pagina HTML principale.
   - `style/style.css`: Foglio di stile CSS esterno.
   - `screenshot.png` / `bandiera_cuba.png`: Screenshot della bandiera renderizzata.
   - `bandiera_cuba.zip`: Archivio pronto per la consegna.

---

## 📐 Proporzioni e Geometria Ufficiale (Legge n. 42)

La bandiera segue fedelmente i canoni geometrici e cromatici della Repubblica di Cuba:

- **Rapporto d'aspetto**: **1:2** (altezza : larghezza).
- **Strisce**: 5 strisce orizzontali di pari altezza ($10\text{vh}$ ciascuna, per un'altezza totale di $50\text{vh}$):
  - 3 strisce blu ufficiali Pantone 280 C (`#002590`).
  - 2 strisce bianche (`#ffffff`).
- **Triangolo Equilatero Rosso**: Posizionato sul lato dell'asta (Pantone 186 C, `#cb1515`), con base pari all'intera altezza ($50\text{vh}$) e altezza pari a $H \cdot \frac{\sqrt{3}}{2} \approx 24.3\text{vw}$.
- **Stella Solitaria (*La Estrella Solitaria*)**: Stella bianca regolare a 5 punte con una punta rivolta verso l'alto:
  - Centrata esattamente nel **baricentro** del triangolo equilatero:
    $$X_c = \frac{\sqrt{3}}{6} H \approx 8.1\text{vw}, \quad Y_c = \frac{H}{2} = 25\text{vh}$$
  - Diametro della circonferenza circoscritta pari a $\frac{1}{3}$ dell'altezza ($H/3$).

---

## 🚀 Istruzioni per la Consegna e GitHub

### 1. File ZIP
L'archivio `bandiera_cuba.zip` è già pronto per il caricamento sulla piattaforma del corso e include tutti i file necessari.

### 2. Pubblicazione su GitHub
Per creare e collegare la repository su GitHub:

```bash
# 1. Inizializza git e fai il commit
git init
git add .
git commit -m "Bandiera di Cuba in puro CSS con soli div, position absolute e vh/vw"

# 2. Crea un nuovo repository su GitHub (es. 'bandiera-cuba-css') e collegalo:
git branch -M main
git remote add origin https://github.com/<tuo-username>/bandiera-cuba-css.git
git push -u origin main
```
