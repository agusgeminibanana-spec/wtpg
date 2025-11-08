# Fusion Starter

Un proyecto plantilla de aplicación full‑stack preparado para producción con React y Express. Incluye enrutamiento SPA con React Router 6, TypeScript, soporte de Vite con TailwindCSS 3, un servidor Express integrado con Vite en desarrollo y utilidades modernas.

## Tech Stack

- **PNPM**: Gestor de paquetes preferido
- **Frontend**: React 18 + React Router 6 (SPA) + TypeScript + Vite + TailwindCSS 3
- **Backend**: Servidor Express integrado con el dev server de Vite
- **Testing**: Vitest
- **UI**: Radix UI + TailwindCSS 3 + Iconos Lucide React

## Estructura del Proyecto

```
client/                   # Frontend React SPA
├── pages/                # Componentes de ruta (Index.tsx = home)
├── components/ui/        # Biblioteca de componentes UI preconstruidos
├── App.tsx               # Entrada de la app con configuración SPA
└── global.css            # Theming y estilos globales con TailwindCSS 3

server/                   # Backend API Express
├── index.ts              # Configuración principal de Express y rutas
└── routes/               # Manejadores de API

shared/                   # Tipos usados por cliente y servidor
└── api.ts                # Ejemplo de cómo compartir interfaces de API
```

## Características Clave

### Sistema de Routing SPA

Se implementa con React Router 6. Los archivos de ruta se colocan en `client/pages/` y se registran en `client/App.tsx`. Por ejemplo:

```typescript
import { BrowserRouter, Routes, Route } from "react-router-dom";

<Routes>
  <Route path="/" element={<Index />} />
  {/* Añade tus rutas antes de la ruta catch‑all "*" */}
  <Route path="*" element={<NotFound />} />
</Routes>;
```

### Sistema de Estilos

- **Primario**: Utilidades de TailwindCSS 3.
- **Tokens de tema**: Configurables en `client/global.css`.
- **Componentes UI**: Biblioteca preconstruida en `client/components/ui/`.
- **Utilidad**: La función `cn()` combina `clsx` + `tailwind-merge` para clases condicionales.

### Integración con el Servidor Express

- **Desarrollo**: Frontend y backend en un solo puerto con hot reload.
- **Endpoints API**: Prefijados con `/api/` y definidos en `server/index.ts`.

### Tipos Compartidos

Puedes importar tipos en ambos contextos:

```typescript
import { DemoResponse } from '@shared/api';
```

Alias de rutas:

- `@shared/*` → `shared`.
- `@/*` → `client`.

## Comandos de Desarrollo

```bash
pnpm dev        # Arrancar servidor de desarrollo (cliente + servidor)
pnpm build      # Compilación de producción
pnpm start      # Arrancar servidor en producción
pnpm typecheck  # Validar con TypeScript
pnpm test       # Ejecutar tests con Vitest
```

## Añadir Funcionalidades

### Nuevo Endpoint API
1. Opcional: define una interfaz en `shared/api.ts`:

   ```typescript
   export interface MyRouteResponse {
     message: string;
     // otras propiedades
   }
   ```

2. Crea un manejador en `server/routes/my-route.ts`:

   ```typescript
   import { RequestHandler } from 'express';
   import { MyRouteResponse } from '@shared/api';

   export const handleMyRoute: RequestHandler = (req, res) => {
     const response: MyRouteResponse = { message: '¡Hola desde mi endpoint!' };
     res.json(response);
   };
   ```

3. Registra la ruta en `server/index.ts`:

   ```typescript
   import { handleMyRoute } from './routes/my-route';
   // ...
   app.get('/api/my-endpoint', handleMyRoute);
   ```

4. Consúmelo en React con tipado seguro:

   ```typescript
   import { MyRouteResponse } from '@shared/api';
   const response = await fetch('/api/my-endpoint');
   const data: MyRouteResponse = await response.json();
   ```

### Nueva Página
1. Crea un componente en `client/pages/MiPagina.tsx`.
2. Añade una ruta en `client/App.tsx`:

   ```typescript
   <Route path="/mi-pagina" element={<MiPagina />} />
   ```

## Despliegue en Producción

- **Compilación estándar**: `pnpm build`.
- **Ejecutables binarios**: Posibilidad de generar ejecutables autocontenidos (Linux, macOS, Windows).
- **Despliegue en la nube**: Compatible con Netlify o Vercel mediante integraciones MCP.

## Notas de Arquitectura

El desarrollo se realiza con un único puerto utilizando la integración de Vite con Express. Se utiliza TypeScript en todo el stack para tipo seguro y recarga en caliente para productividad. Se incluye una biblioteca de componentes UI y se comparten tipos entre servidor y cliente para llamadas de API más fiables.