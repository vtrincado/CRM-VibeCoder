# NexusCRM · CRM VibeCoder

Plataforma CRM todo-en-uno con e-commerce de productos digitales, captación de leads desde redes sociales y automatizaciones con IA.

## Características principales

- **Gestión de Clientes 360°** — Pipeline visual, historial completo, scoring con IA y segmentación dinámica
- **E-commerce Digital** — Vende cursos, ebooks, membresías y software con checkout optimizado y sistema de afiliados
- **Social Media & Lead Capture** — Capta leads automáticamente desde Instagram, TikTok, LinkedIn, Facebook y X
- **Automatizaciones** — Constructor visual de flujos sin código con triggers por comportamiento
- **Email Marketing** — Campañas segmentadas, A/B testing y análisis en tiempo real
- **Facturación & Pagos** — Integración con Stripe, PayPal, SEPA y Bizum

## Tech stack

- HTML5 / CSS3 vanilla — sin dependencias de frontend
- [`serve`](https://github.com/vercel/serve) — servidor estático para producción

## Instalación local

```bash
git clone https://github.com/vtrincado/CRM-VibeCoder.git
cd CRM-VibeCoder
npm install
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en tu navegador.

## Deploy en Railway

1. Entra en [railway.app](https://railway.app) → **New Project**
2. Selecciona **Deploy from GitHub repo**
3. Elige `vtrincado/CRM-VibeCoder`
4. Railway detecta el `package.json` automáticamente
5. Pulsa **Deploy** — en 1-2 minutos tendrás tu URL pública

El comando de inicio `serve . --listen $PORT` ya está configurado en `package.json` y usa la variable de entorno `PORT` que Railway asigna automáticamente.

## Estructura del proyecto

```
CRM-VibeCoder/
├── index.html      # Landing page completa de NexusCRM
├── package.json    # Configuración del servidor y scripts
├── .gitignore
└── README.md
```

## Licencia

MIT © 2026 VibeCoder
