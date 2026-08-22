# Portafolio Freelance — Landing Pages & Web Apps

Este proyecto contiene todo lo necesario para arrancar tu negocio freelance vendiendo landing pages en Fiverr/Upwork: piezas de portafolio reales y funcionales, más el copy de tus perfiles.

## Estructura

```
freelance-portfolio/
├── showcase/index.html          ← Tu página de portafolio principal (el link que pones en Fiverr/Upwork)
├── landing-pages/
│   ├── saas-product/            ← Flowly (SaaS)
│   ├── local-business/          ← Bella Vista (restaurante)
│   ├── personal-brand/          ← Elena Cruz (consultora/freelancer)
│   └── event-launch/            ← Cumbre Growth 2026 (evento)
├── apps/
│   ├── task-tracker/            ← DailyFlow (tablero kanban en React)
│   └── budget-tracker/          ← PocketBudget (control de gastos en React)
└── profiles/
    ├── fiverr-profile-en.md     ← Copy de tu perfil de Fiverr (bio, skills, etc.)
    ├── fiverr-gigs-en.md        ← 3 gigs listos para publicar en Fiverr (inglés)
    ├── fiverr-gigs-es.md        ← Las mismas gigs en español (referencia/clientes hispanohablantes)
    ├── upwork-profile-en.md     ← Copy de tu perfil de Upwork
    └── upwork-proposal-templates-en.md ← Plantillas de propuestas para aplicar a trabajos
```

Todo el contenido de las landing pages y apps está en **español** por ahora. Cuando quieras, pídeme que las pase a inglés — ya tengo el contenido original en inglés guardado en el historial de esta conversación, así que es una traducción rápida de ida y vuelta.

## Cómo verlas en tu navegador

Las landing pages simples (SaaS, restaurante, marca personal, evento) puedes abrirlas directo haciendo doble clic en su `index.html` — no necesitan servidor.

**Las apps de React (task-tracker, budget-tracker) SÍ necesitan un servidor local** porque cargan React desde internet y los navegadores bloquean eso al abrir el archivo directo. Para probarlas:

```bash
cd freelance-portfolio
python -m http.server 8123
```

Y abre `http://localhost:8123/apps/task-tracker/index.html` (o la carpeta que quieras ver) en tu navegador.

## Cómo publicarlo (para tener un link real)

La forma más fácil y gratuita es **Netlify** o **Vercel**:

1. Crea una cuenta gratis en [netlify.com](https://netlify.com) o [vercel.com](https://vercel.com)
2. Arrastra la carpeta `freelance-portfolio` completa a Netlify Drop (netlify.com/drop) — así de simple, sin necesidad de Git
3. Netlify te da un link tipo `https://tu-proyecto.netlify.app`
4. Ese es el link que pones en tu perfil de Fiverr/Upwork, apuntando a `/showcase/index.html`

Si prefieres, también puedo ayudarte a configurar esto con GitHub Pages o conectarlo a un dominio propio más adelante.

## Antes de publicar tu perfil, personaliza:

- [ ] Reemplaza "Tu Nombre" en `showcase/index.html` por tu nombre real
- [ ] Agrega tu foto de perfil real (headshot) — ver `profiles/fiverr-profile-en.md` para la guía
- [ ] Ajusta los precios de los paquetes en `profiles/fiverr-gigs-en.md` según tu mercado
- [ ] Actualiza los links "Ver perfil en Fiverr / Upwork" en el showcase una vez tengas tus perfiles listos
- [ ] Toma screenshots de cada proyecto para las galerías de tus gigs (usa la función de captura de pantalla completa de tu navegador)

## Siguiente paso sugerido

Cuando quieras, seguimos con:
1. Traducir todo el contenido a inglés (versión internacional)
2. Tomar y preparar las capturas de pantalla para las galerías de Fiverr
3. Revisar/ajustar tus precios reales según tu experiencia y mercado
4. Desplegar el sitio y dejarlo con un link real
