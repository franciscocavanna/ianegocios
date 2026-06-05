# TP Churn de Clientes — IA Aplicada a Negocios

Modelo predictivo de churn para un e-commerce (5.630 clientes, ~17% churn anual). El foco no es el modelo más preciso, sino entender el problema, elegir la métrica correcta y comunicarlo a un gerente comercial.

## Estructura

```
.
├── data/
│   ├── raw/          # dataset original. NO se edita nunca.
│   └── processed/    # datos derivados (no versionados)
├── notebooks/
│   └── 00_carga_inicial.ipynb   # Semana 1: carga + verificación (checkpoint)
├── reports/
│   └── 00_contexto_negocio.md   # Semana 1: respuestas conceptuales
├── src/
├── decisions.md      # memoria del proyecto (para la defensa oral)
├── requirements.txt
└── README.md
```

## Setup

```bash
# entorno virtual
python -m venv .venv
source .venv/bin/activate        # Windows: .venv\Scripts\activate
pip install -r requirements.txt

# registrar el kernel para Jupyter / Cursor
python -m ipykernel install --user --name tp-churn

# congelar versiones exactas una vez instalado (reproducibilidad)
pip freeze > requirements.txt
```

Después poné el dataset en `data/raw/` y abrí `notebooks/00_carga_inicial.ipynb`.

## Skills / agentes (entregable obligatorio de la cátedra)

```bash
# gentle-ai (Engram + persona + subagentes SDD)
brew install gentleman-programming/tap/gentle-ai
gentle-ai install --agent cursor

# data-science-kit (subagentes ds-planner, ds-explorer) -> seguir el README del repo:
# https://github.com/agus-chaud/data-science-kit
# grill-me -> https://skills.sh/mattpocock/skills/grill-me
```

## Checkpoint Semana 1 (no avanzar sin esto)

- [ ] El dataset carga y `df.head()` muestra datos
- [ ] El entorno virtual está activo
- [ ] Primer commit hecho y pusheado
- [ ] Skills instaladas

## Instrucciones para el agente (Cursor)

Las reglas de cómo el asistente tiene que trabajar en este proyecto están en:
- `.cursor/rules/proyecto.mdc` — siempre activas en Cursor (rol, flujo, metodología, contexto del dataset).
- `AGENTS.md` — misma idea en formato portable, por si usás otro agente.

**Importante:** abrí la carpeta `tp-churn/` como raíz del proyecto en Cursor. Solo así se cargan las reglas automáticamente. No hace falta @-mencionarlas; se aplican solas. Si querés forzarlas en un chat, escribí `@proyecto`.

## Reproducibilidad

`random_state=42` en todo paso con azar. Datos crudos intocables en `data/raw/`.
