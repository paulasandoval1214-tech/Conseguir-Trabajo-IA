# Hashtags para encontrar vacantes

Buscar por hashtag trae publicaciones que no salen con palabras clave. Muchas empresas
y reclutadoras ponen el cargo y el correo **en un afiche** y en el texto solo dejan
`#VacantesBogotá #OfertaLaboral`. Esta página es la lista curada de qué hashtags usar
por línea de búsqueda. Se afina con evidencia, no a ojo.

## Cómo se usan

En `config/perfil.yaml`:

```yaml
busqueda:
  hashtags_generales: ["#vacantesbogota", "#ofertalaboral", "#empleobogota", "#trabajosihay"]
lineas:
  datos:
    hashtags: ["#analistadedatos", "#powerbi", "#dataanalytics", "#peopleanalytics"]
  gestion_humana:
    hashtags: ["#talentohumano", "#gestionhumana", "#recursoshumanos", "#seleccion"]
```

- `python -m buscador_empleo consultas --tipo hashtag` muestra las URLs.
  Un hashtag se busca como una palabra: `keywords=%23vacantesbogota`, última semana, orden
  por relevancia.
- `python -m buscador_empleo consultas --hoy 6` elige las 6 de hoy **en rotación**: la
  siguiente sesión sigue donde quedó esta. Así no se gastan siempre las mismas búsquedas.
- Los hashtags generales traen de todo (meseros, conductores, otras ciudades). Eso está
  bien: `importar` filtra por línea, ciudad, país, inglés y experiencia.

## Cómo se afina (con datos)

```bash
python -m buscador_empleo -p config/perfil.yaml hashtags                    # ranking en datos/hashtags_ranking.md
python -m buscador_empleo -p config/perfil.yaml hashtags --actualizar-doc   # además reescribe la tabla de abajo
```

El comando lee todo lo ya extraído (`datos/crudo/*.json` y `datos/vacantes_*.json`) y pasa
cada post por las mismas reglas de `importar`. Por hashtag cuenta:

- **Posts vistos**: cuántos posts lo traían.
- **Con correo**: cuántos traían un correo de postulación.
- **Útiles**: cuántos dejaron al menos una vacante que pasa los filtros. Se cuentan
  también las ya postuladas, porque prueban que el hashtag sirve.
- Una columna por línea, y la **tasa útil** (útiles / posts).

Reglas para mover un hashtag de lista:

| Situación (después de 2 semanas usándolo) | Acción |
|---|---|
| ≥ 2 útiles y tasa ≥ 30 % | **Usar**: dejarlo en el perfil. |
| Útiles en una sola línea | Moverlo a `hashtags:` de esa línea, no a los generales. |
| ≥ 10 posts y 0 útiles | **Evitar**: quitarlo del perfil y anotarlo abajo. |
| Lo usan sobre todo otros países | **Evitar** (ya lo filtra el país, pero gasta búsquedas). |

## Lista curada

Estado: ✅ probado con datos propios · 🧪 por probar · ⛔ evitar.

### Generales (cualquier línea, Bogotá / Colombia)

| Hashtag | Estado | Nota |
|---|---|---|
| #vacantesbogota | ✅ | Útil en gestión humana (2/2 al 16-nov). |
| #ofertalaboral | ✅ | 3/3 útiles al 16-nov. Muy usado por empresas medianas. |
| #empleo | ✅ | Amplio. 4 de 5 útiles, pero mezcla países. |
| #bogota | ✅ | Igual que #empleo: sirve para confirmar ciudad. |
| #empleobogota | 🧪 | |
| #trabajosihay | 🧪 | Lo propuso Miguel; medir en las próximas sesiones. |
| #vacante | 🧪 | 2 de 3 útiles al 16-nov. |
| #estamoscontratando / #hiring | 🧪 | Mucho en inglés y de otros países. |
| #trabajoenbogota | 🧪 | |

### Datos / Power BI

| Hashtag | Estado | Nota |
|---|---|---|
| #analistadedatos | ✅ | 2/2 útiles al 16-nov. |
| #powerbi | ✅ | 2/2. También trae cursos y tutoriales: el filtro los descarta (no traen correo). |
| #dataanalytics | ✅ | 2/2. |
| #peopleanalytics | 🧪 | Mezcla datos y gestión humana: justo el perfil híbrido. |
| #businessintelligence | 🧪 | |
| #analisisdedatos | 🧪 | |

### Gestión humana

| Hashtag | Estado | Nota |
|---|---|---|
| #talentohumano | ✅ | 3 de 5 útiles. |
| #recursoshumanos | ✅ | 2/2. |
| #seleccion | ✅ | 2/2. |
| #gestionhumana | ✅ | 2 de 4. |
| #auxiliardetalentohumano | ✅ | Cargos técnicos (por debajo del perfil, pero responden). |
| #reclutamiento | 🧪 | |
| #psicologia | 🧪 | Trae mucha clínica. Probar combinado con "selección". |

### Evitar

| Hashtag | Por qué |
|---|---|
| #empleoecuador, #trabajoenatlantico, #empleomedellin | Otros países o ciudades. |
| #globalrecruiting, #internationalrecruiting, #talentacquisition | Reclutamiento internacional en inglés: 0 útiles. |
| #opentowork, #buscoempleo | Son personas buscando empleo, no vacantes. |
| #somos<empresa> (p. ej. de un banco) | Hashtag de marca: sirve una vez, no como búsqueda. |

## Ranking actual (generado)

Esta tabla la escribe `hashtags --actualizar-doc`; no la edites a mano. Solo trae
conteos, no correos ni nombres.

<!-- ranking:inicio -->
_Actualizado 2026-12-02 con 851 posts extraídos._

| Hashtag | Posts vistos | Con correo | Útiles | datos | gestion_humana | riesgo_operacional | Tasa útil |
|---|---|---|---|---|---|---|---|
| #talentohumano | 108 | 107 | 38 | 5 | 33 | 0 | 35 % |
| #bogotá | 91 | 91 | 26 | 10 | 15 | 1 | 28 % |
| #empleobogotá | 61 | 61 | 23 | 4 | 16 | 3 | 38 % |
| #ofertalaboral | 64 | 64 | 23 | 9 | 14 | 0 | 36 % |
| #empleo | 80 | 79 | 23 | 7 | 15 | 1 | 28 % |
| #recursoshumanos | 50 | 49 | 22 | 1 | 21 | 0 | 44 % |
| #oportunidadlaboral | 82 | 82 | 20 | 6 | 14 | 0 | 24 % |
| #powerbi | 35 | 35 | 19 | 16 | 0 | 3 | 54 % |
| #businessintelligence | 17 | 17 | 13 | 13 | 0 | 0 | 76 % |
| #estamoscontratando | 50 | 50 | 13 | 3 | 10 | 0 | 26 % |
| #gestiónhumana | 26 | 25 | 12 | 0 | 12 | 0 | 46 % |
| #empleocolombia | 40 | 40 | 10 | 2 | 7 | 1 | 25 % |
| #dataanalytics | 15 | 15 | 9 | 9 | 0 | 0 | 60 % |
| #sql | 15 | 15 | 8 | 8 | 0 | 0 | 53 % |
| #analíticadedatos | 6 | 6 | 6 | 6 | 0 | 0 | 100 % |
| #python | 8 | 8 | 6 | 6 | 0 | 0 | 75 % |
| #analistadedatos | 11 | 11 | 6 | 6 | 0 | 0 | 55 % |
| #trabajosihay | 41 | 41 | 6 | 0 | 5 | 1 | 15 % |
| #excelavanzado | 6 | 6 | 5 | 4 | 1 | 0 | 83 % |
| #selección | 9 | 8 | 5 | 0 | 5 | 0 | 56 % |
| #vacantesbogota | 15 | 15 | 5 | 0 | 5 | 0 | 33 % |
| #rrhh | 16 | 15 | 5 | 0 | 5 | 0 | 31 % |
| #seleccióndepersonal | 16 | 16 | 5 | 0 | 5 | 0 | 31 % |
| #hiring | 21 | 21 | 5 | 0 | 4 | 1 | 24 % |
| #reclutamiento | 29 | 28 | 5 | 0 | 5 | 0 | 17 % |
| #vacantes | 31 | 31 | 5 | 1 | 4 | 0 | 16 % |
| #dataanalyst | 4 | 4 | 4 | 4 | 0 | 0 | 100 % |
| #psicología | 9 | 9 | 4 | 0 | 4 | 0 | 44 % |
| #opentowork | 10 | 10 | 4 | 3 | 1 | 0 | 40 % |
| #medellín | 16 | 16 | 4 | 1 | 2 | 1 | 25 % |
| #oportunidadeslaborales | 20 | 20 | 4 | 0 | 4 | 0 | 20 % |
| #vacante | 38 | 38 | 4 | 2 | 2 | 0 | 11 % |
| #automatización | 3 | 3 | 3 | 1 | 2 | 0 | 100 % |
| #auxiliardetalentohumano | 3 | 3 | 3 | 0 | 3 | 0 | 100 % |
| #datascience | 3 | 3 | 3 | 3 | 0 | 0 | 100 % |
| #capacitacion | 4 | 4 | 3 | 0 | 3 | 0 | 75 % |
| #contratacion | 4 | 4 | 3 | 0 | 3 | 0 | 75 % |
| #hiringnow | 6 | 6 | 3 | 1 | 1 | 1 | 50 % |
| #excel | 7 | 7 | 3 | 2 | 1 | 0 | 43 % |
| #analista | 9 | 9 | 3 | 1 | 2 | 0 | 33 % |
<!-- ranking:fin -->
