# PISCODEX · landing

Sitio estático (`index.html` + `assets/`) publicado en Vercel desde la raíz: https://pisco28.vercel.app/

- **Contacto:** el formulario no guarda datos; arma un mensaje y abre WhatsApp (`WHATSAPP_NUMBER` en `index.html`).
- **Casos que se nombran:** Café GAVE (Trilla), Fumi Espray (en construcción, piloto ene–feb 2027) y papedir
  (producto propio). Solo hechos verificados; cifras de papedir medidas en un restaurante piloto que no se nombra.
- **No se despliega** (`.vercelignore`): `.agents/`, `.claude/`, `.taste-skill/`, `shots/`, `skills-lock.json`.

## Skills de agentes (`.agents/skills/`, enlazadas en `.claude/skills/`)

Instaladas con `npx skills add` el 2026-12-11 tras revisar su código (fuentes en `skills-lock.json`). No se usa la
`frontend-design` de Anthropic: deja todas las landings iguales.

| Skill                   | Repo                             | Para qué                                                |
| ----------------------- | -------------------------------- | ------------------------------------------------------- |
| `design-taste-frontend` | `leonxlnx/taste-skill`           | Diseño, reparto de layout y paleta, checker y gate      |
| `copywriting`           | `coreyhaines31/marketingskills`  | Textos sin muletillas de IA y con afirmaciones probadas |
| `cro`                   | `coreyhaines31/marketingskills`  | Conversión: propuesta en 5 s, una acción, formulario    |
| `web-design-guidelines` | `vercel-labs/agent-skills`       | Auditoría de accesibilidad e interfaz (reglas incluidas) |

**Restricciones de `design-taste-frontend`** (revisión de seguridad del 2026-12-11):

- Declara un hook `Stop` que corre `scripts/gate.mjs` (Chrome headless, hasta 10 min) al terminar cada turno si se
  invoca como skill en Claude Code. Para no tenerlo, leer la skill y correr sus scripts a mano.
- Red: `icons.mjs` baja de jsDelivr; `photos.mjs` de Wikimedia y picsum (no usar picsum; toda foto CC lleva su
  crédito); `fx-map/bake.mjs` consulta Overpass. Ninguno lee secretos.
- Necesita Node 22+ y Chrome. No editar los archivos del kit; `npx skills update` los sobrescribe (revisar el diff).

Revisar antes de publicar un cambio:

```bash
node .agents/skills/design-taste-frontend/scripts/copy-lint.mjs index.html --kind software
node .agents/skills/design-taste-frontend/assets/layout/check.mjs --url index.html --profile .taste-skill/chrome-check --sizes 1440x900,820x1180,390x844 --shots shots/layout
node .agents/skills/design-taste-frontend/scripts/gate.mjs index.html
```
