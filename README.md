# uniformpro-crm.vercel.app
B2B CRM and technical quoting tool for corporate uniform &amp; workwear manufacturers. Features a 7-stage Kanban pipeline, XS–3XL size curves, artwork approval tracking, and renewal alerts.

# UniformPro CRM

![CI](https://github.com/FJLOPEZMAESTRE/uniformpro-crm-c/actions/workflows/ci.yml/badge.svg)
![Next.js](https://img.shields.io/badge/Next.js-14.2-000000?logo=next.js&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-3.4-06B6D4?logo=tailwind-css&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-PostgreSQL-3ECF8E?logo=supabase&logoColor=white)
![License: MIT](https://img.shields.io/badge/License-MIT-F59E0B)

Aplicación web para la gestión comercial B2B y cotización técnica de uniformes corporativos, dotación industrial, línea táctica, médica y de rescate. Centraliza el embudo de ventas, el cálculo por volumen con curva de tallas (`XS`–`3XL`), la aprobación de artes y las alertas de renovación por ciclo de dotación.

> **Demo en vivo:** Agrega aquí tu URL pública de Vercel (https://uniformpro-crm-c.vercel.app/).  
> La vista de demostración funciona directamente en el navegador con datos de ejemplo guardados en `localStorage`, por lo que cada visitante puede mover tarjetas, crear cotizaciones y registrar empresas sin afectar los datos de otros usuarios.

---

## Tabla de contenidos

- [Funcionalidades principales](#funcionalidades-principales)
- [Flujo comercial (Embudo Kanban)](#flujo-comercial-embudo-kanban)
- [Lógica del cotizador técnico](#lógica-del-cotizador-técnico)
- [Stack tecnológico](#stack-tecnológico)
- [Estructura del proyecto](#estructura-del-proyecto)
- [Instalación y ejecución local](#instalación-y-ejecución-local)
- [Variables de entorno y base de datos (Supabase)](#variables-de-entorno-y-base-de-datos-supabase)
- [Integración continua (CI)](#integración-continua-ci)
- [Hoja de ruta](#hoja-de-ruta)
- [Licencia](#licencia)

---

## Funcionalidades principales

- **Panel superior de indicadores (KPIs) en tiempo real:** oportunidades activas, total de piezas en embudo, monto total cotizado y pipeline ponderado por probabilidad de cierre.
- **Modo multimoneda opcional:** interruptor para visualizar montos únicamente en `USD` o junto con su equivalente en moneda local usando una tasa de cambio editable en pantalla.
- **Embudo Kanban de 7 etapas:** movimiento de oportunidades mediante arrastrar y soltar (*drag & drop*) o selector rápido, búsqueda por razón social/ID fiscal/código y filtro por línea de producto.
- **Control técnico en cada oportunidad (modal de detalle):** estado de muestra física, aprobación de arte/personalización, tabla de desglose por talla, bitácora comercial (`WhatsApp`, `Llamada`, `Visita`, `Muestra`), enlace directo a WhatsApp y pase a producción.
- **Cotizador multiprenda por volumen y curva de tallas (`XS`–`3XL`):** catálogo base con 7 modelos técnicos, selección de tela/gramaje, color, técnica y ubicación de logo, cálculo automático de descuentos y recargos, opción de impuesto (`16%`) y copia de resumen formateado para WhatsApp.
- **Directorio de clientes y motor de renovaciones:** registro de empresas B2B (ID fiscal/RIF, sector, condición de pago, ciclo de dotación) y alertas automáticas cuando faltan **45 días o menos** para la próxima renovación, con botón para abrir una oportunidad nueva en un clic.
- **Exportación a CSV:** descarga del pipeline completo (`UniformPro_Pipeline_AAAA-MM-DD.csv`) con codificación UTF-8 compatible con Excel y Google Sheets.

---

## Flujo comercial (Embudo Kanban)

| Etapa | Probabilidad | Regla / Propósito |
| --- | :---: | --- |
| `1. Solicitud / Lead` | 10% | Ingreso de requerimiento comercial o renovación. |
| `2. Levantamiento / Muestra` | 30% | Definición de especificaciones y seguimiento de muestra física. |
| `3. Cotización Enviada` | 50% | Oferta formal generada desde el cotizador técnico. |
| `4. Negociación` | 70% | Ajustes de volumen, precios y condiciones de entrega. |
| `5. Aprobación Arte y Tallas` | 90% | Validación de mockup/bordado y curva definitiva de tallas. |
| `6. Ganada - A Producción` | 100% | Cierre confirmado y pase de la orden a taller. |
| `7. Perdida` | 0% | Registro obligatorio de motivo (`Precio`, `Tiempo de entrega`, `Especificación técnica`, `Competencia` o `Proyecto cancelado`). |

---

## Lógica del cotizador técnico

- **Escala automática de descuento por volumen** (calculada sobre la suma total de unidades de todos los ítems de la cotización):
  - `12 – 49 uds`: **-8%**
  - `50 – 199 uds`: **-15%**
  - `200+ uds`: **-22%**
- **Tallas especiales:** las unidades en **`2XL` y `3XL`** aplican un recargo automático de **+15%** sobre el precio base ya descontado.
- **Personalización:** permite sumar un costo unitario por prenda y seleccionar la técnica (`Bordado 1-2 colores`, `Bordado 3+ colores`, `Bordado ignífugo`, `Serigrafía / Estampado`, `Cinta Reflectiva 3M` o `Sin Personalización`).
- **Impuesto:** casilla activable para sumar `16%` sobre el subtotal neto.
- **Integración con WhatsApp:** genera un bloque de texto estructurado con detalle de prendas, curva de tallas, descuento aplicado y total en `USD` (más referencia local si está activo el modo multimoneda).

---

## Stack tecnológico

- **Framework:** [Next.js 14](https://nextjs.org/) (`14.2.15`, App Router)
- **Lenguaje:** [TypeScript 5](https://www.typescriptlang.org/)
- **Estilos:** [Tailwind CSS 3.4](https://tailwindcss.com/) + PostCSS + Autoprefixer
- **Iconos:** [Lucide React](https://lucide.dev/) (`0.454.0`)
- **Base de datos / Esquema relacional:** PostgreSQL con cliente [Supabase JS](https://supabase.com/) (`@supabase/supabase-js` `2.45.0`)
- **Calidad y despliegue:** ESLint (`next/core-web-vitals`), GitHub Actions y Vercel

---

## Estructura del proyecto

```text
├── .github/workflows/ci.yml      # Pipeline de validación (lint, tipos y build)
├── supabase/
│   └── schema.sql                # Esquema relacional PostgreSQL (8 tablas + índices)
├── src/
│   ├── app/
│   │   ├── globals.css           # Estilos base y directivas Tailwind
│   │   ├── layout.tsx            # Layout raíz y metadatos
│   │   └── page.tsx              # Estado principal, localStorage y exportación CSV
│   ├── components/
│   │   ├── NavbarKPIs.tsx        # Navegación, multimoneda, indicador de modo y KPIs
│   │   ├── KanbanBoard.tsx       # Tablero drag & drop de 7 etapas y filtros
│   │   ├── QuoteCalculator.tsx   # Cotizador técnico por volumen y curva de tallas
│   │   ├── ClientsRenewals.tsx   # Alertas a 45 días, alta y directorio de empresas
│   │   └── OpportunityModal.tsx  # Detalle, aprobación de arte, bitácora y WhatsApp
│   ├── data/
│   │   └── seedData.ts           # Catálogo de 7 prendas y datos de demostración
│   ├── lib/
│   │   └── supabase.ts           # Cliente Supabase y detección de configuración
│   └── types/
│       └── crm.ts                # Tipos TypeScript y configuración de etapas
├── .env.example                  # Plantilla de variables de entorno
├── .eslintrc.json                # Reglas de ESLint
├── next.config.mjs               # Configuración de Next.js
├── package.json                  # Dependencias y scripts
├── tailwind.config.ts            # Tema y colores personalizados
└── tsconfig.json                 # Configuración de TypeScript
```

---

## Instalación y ejecución local

**Requisitos previos:** Node.js 18 o superior (el flujo CI utiliza Node.js 20) y `npm`.

```bash
# 1. Clonar el repositorio
git clone [https://github.com/FJLOPEZMAESTRE/uniformpro-crm-c.git](https://github.com/FJLOPEZMAESTRE/uniformpro-crm-c.git)
cd uniformpro-crm-c

# 2. Instalar dependencias
npm install

# 3. Iniciar servidor de desarrollo
npm run dev
```

Abre `http://localhost:3000` en tu navegador.

### Scripts disponibles

| Comando | Descripción |
| --- | --- |
| `npm run dev` | Inicia el entorno de desarrollo local con recarga en caliente. |
| `npm run lint` | Ejecuta el análisis estático con ESLint (`next/core-web-vitals`). |
| `npx tsc --noEmit` | Verifica tipos de TypeScript sin emitir archivos compilados. |
| `npm run build` | Genera la compilación optimizada de producción. |
| `npm start` | Sirve la compilación de producción localmente. |

---

## Variables de entorno y base de datos (Supabase)

De forma predeterminada, la interfaz persiste los cambios en `localStorage` bajo las claves `uniformpro_crm_opps_v1` y `uniformpro_crm_emps_v1`, lo que permite usarla sin servidor ni base de datos externa.

El repositorio incluye el esquema relacional listo para PostgreSQL en [`supabase/schema.sql`](supabase/schema.sql) con **8 tablas** e índices sobre `etapa`, `empresa_id` y `cotizacion_id`:

- `empresas` — cuentas corporativas, ID fiscal, sector, condición de pago y ciclo de dotación.
- `contactos` — personas de contacto vinculadas por empresa.
- `oportunidades` — registro del embudo, probabilidad, muestra y motivo de pérdida.
- `cotizaciones` — correlativos, tasa de cambio, subtotal, impuesto, total y validez.
- `cotizacion_items` — detalle de prenda, tela, color, personalización y precio unitario.
- `curva_tallas` — distribución `XS` a `3XL` por ítem.
- `artes_aprobacion` — control de mockups, técnica, ubicación y estado de aprobación.
- `actividades_seguimiento` — bitácora de llamadas, mensajes, visitas y muestras.

Para inicializar la configuración de Supabase:

1. Crea un proyecto en Supabase y ejecuta `supabase/schema.sql` en el editor SQL.
2. Copia `.env.example` a `.env.local` y completa tus credenciales (o agrégalas en *Settings → Environment Variables* de Vercel):

```env
NEXT_PUBLIC_SUPABASE_URL=[https://tu-proyecto.supabase.co](https://tu-proyecto.supabase.co)
NEXT_PUBLIC_SUPABASE_ANON_KEY=tu-clave-anonima-publica
```

> **Nota de estado actual:** al definir estas variables, `src/lib/supabase.ts` inicializa el cliente de Supabase y la barra superior cambia el indicador a **Supabase Cloud**. La capa de lectura/escritura automática de las pantallas (`CRUD`) sobre las tablas SQL se mantiene en la hoja de ruta; actualmente el estado interactivo de la demo opera sobre `localStorage`.

---

## Integración continua (CI)

El flujo definido en [`.github/workflows/ci.yml`](.github/workflows/ci.yml) se ejecuta automáticamente en cada `push` a `main` o `develop` y en cada `pull_request` hacia `main`:

1. Instala las dependencias (`npm install --no-audit --no-fund`).
2. Valida reglas de estilo con `npm run lint`.
3. Comprueba tipos con `npx tsc --noEmit`.
4. Ejecuta la compilación de producción con `npm run build` (usando secretos opcionales `NEXT_PUBLIC_SUPABASE_URL` y `NEXT_PUBLIC_SUPABASE_ANON_KEY` si están configurados en GitHub Actions).

---

## Hoja de ruta

- Conectar las operaciones de lectura y escritura del frontend directamente a Supabase PostgreSQL con políticas RLS.
- Agregar autenticación y roles por usuario (ejecutivo comercial, compras, taller).
- Incorporar generación de cotizaciones en PDF descargable y carga de mockups vectorizados (`.ai`, `.pdf`, `.dst`) en almacenamiento en nube.
- Añadir botón de restablecimiento rápido de datos de demostración y capturas de pantalla de la interfaz en vivo.

---

## Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [`LICENSE`](LICENSE) para más detalles.
