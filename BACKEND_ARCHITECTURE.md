# 🏗️ Arquitectura del Backend

Documentación técnica de la estructura y componentes del backend para el proyecto Fusion Starter. Este backend está diseñado para integrarse con WhatsApp mediante la biblioteca Baileys (no incluida por defecto) y servir APIs a la SPA de React.

## 📁 Estructura de Carpetas

```
server/
├── index.ts                    # Servidor Express principal
├── whatsapp/
│   ├── index.js               # Exportador del módulo WhatsApp
│   ├── connection.js          # Conexión a WhatsApp (Baileys)
│   └── routes.js              # Rutas API de WhatsApp
└── routes/
    └── demo.ts                # Rutas de ejemplo

functions/                       # Cloud Functions de Firebase (si se configura)
├── src/
│   └── index.ts               # Punto de entrada de funciones
├── package.json
└── tsconfig.json

auth/
├── [sesion-name]/
│   ├── creds.json             # Credenciales de WhatsApp (NO comitear)
│   ├── keys/
│   │   ├── pre_key_*.json
│   │   └── sender_*.json
│   └── app_state.json
```

## 🔧 Componentes del Backend

### 1. **Servidor Principal** (`server/index.ts`)

Responsabilidades:

- Crear la aplicación Express y arrancarla
- Configurar middlewares (CORS, parseo JSON)
- Registrar rutas API, tanto de demo como de WhatsApp
- Manejo global de errores
- Inicializar el módulo WhatsApp (que gestiona la conexión con Baileys)

Ejemplo de configuración:

```typescript
import express from 'express';
import cors from 'cors';
import { registerWhatsAppRoutes } from './whatsapp';
import { handleDemo } from './routes/demo';

export function createServer() {
  const app = express();
  app.use(cors());
  app.use(express.json());

  app.get('/api/health', (req, res) => res.json({ ok: true }));
  app.get('/api/demo', handleDemo);

  // Rutas de WhatsApp
  registerWhatsAppRoutes(app);

  return app;
}

if (require.main === module) {
  const port = process.env.PORT || 8080;
  createServer().listen(port, () => {
    console.log(`Servidor escuchando en puerto ${port}`);
  });
}
```

### 2. **Módulo WhatsApp** (`server/whatsapp/`)

Este módulo encapsula la conexión y las operaciones de WhatsApp utilizando Baileys. Consta de:

#### `connection.js`

Maneja la conexión a WhatsApp con Baileys. Debería exponer funciones como:

```javascript
initializeWhatsApp(); // Iniciar la conexión (cargar credenciales, mostrar QR…)
getSocket();          // Obtener el socket activo
isConnected();        // Verificar si hay conexión
closeConnection();    // Cerrar la sesión
```

Además, debe escuchar eventos de conexión y mensajes (`connection.update`, `creds.update`, `messages.upsert`) para reaccionar en tiempo real. La documentación oficial de Baileys indica que al conectarse se imprime un código QR que debe escanearse con WhatsApp【845863459380909†L23-L26】【667384275532716†L70-L105】.

#### `routes.js`

Define las rutas API para interactuar con WhatsApp. Por ejemplo:

| Método | Path                    | Descripción            |
|-------|-------------------------|------------------------|
| GET   | `/status`               | Devuelve estado        |
| POST  | `/send-message`         | Envía un texto         |
| POST  | `/send-image`           | Envía una imagen       |
| POST  | `/create-group`         | Crea un grupo          |
| POST  | `/block-contact`        | Bloquea un contacto    |

Cada ruta valida la petición, interactúa con el socket de Baileys y devuelve una respuesta JSON acorde.

### 3. **Rutas de Demo** (`server/routes/demo.ts`)

Sirven como ejemplo para probar que el servidor Express funciona. Un handler típico:

```typescript
import { RequestHandler } from 'express';

export const handleDemo: RequestHandler = (req, res) => {
  res.json({ message: 'Demo OK' });
};
```

## 📡 Flujo de Datos

**Recepción de mensajes:** WhatsApp envía eventos a través del socket de Baileys, se procesan en el backend y se pueden propagar al frontend mediante WebSockets o WebHooks. 

**Envío de mensajes:** El usuario en la SPA realiza una llamada `POST /api/whatsapp/send-message`. El servidor valida y utiliza `sock.sendMessage()` para enviar vía Baileys, respondiendo con JSON.

## 🔐 Credenciales

Las credenciales de WhatsApp se almacenan en `auth/[session-name]`. NO deben versionarse. Se recomienda añadir `auth/` y `.env.local` a `.gitignore`. El ciclo de vida consiste en escanear un QR inicial, guardar las credenciales con `saveCreds()`, reutilizarlas en reconexiones y renovarlas cuando Baileys lo indique.【845863459380909†L33-L40】

## ⚙️ Configuración por Entorno

Variables de entorno como `WHATSAPP_SESSION`, `NODE_ENV` y `PORT` se gestionan mediante archivos `.env.local` y `.env.production.local`. En producción se reducen los logs y se incrementan los timeouts.

## 🚀 Escalabilidad

Actualmente WhatsApp solo permite una sesión por instancia. Para escalar horizontalmente, se puede almacenar el estado en Redis y sincronizar credenciales entre instancias. También hay límites de almacenamiento y tamaño de mensajes a tener en cuenta.

## 📊 Monitoreo y Logs

Se recomienda estructurar los logs por nivel (`OK`, `WARN`, `INFO`, `ERROR`, `DEBUG`) y utilizar herramientas de monitoreo como las integradas en Firebase (`firebase functions:log`).

## ✅ Checklist de Producción

- Configurar variables de entorno y secretos
- Añadir `auth/` y archivos locales a `.gitignore`
- Implementar rate limiting y CORS adecuado
- Manejar errores globalmente
- Configurar timeouts y backups de credenciales

## Contacto y Soporte

Ante problemas, revisa los logs (`firebase functions:log`), verifica las credenciales y consulta la documentación oficial de Baileys y Firebase.