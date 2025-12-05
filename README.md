# 💰 Ganar Más - Frontend

Frontend de la plataforma Ganar Más construido con React, TypeScript y Tailwind CSS.

## 📋 Stack Tecnológico

### Core
- **Framework**: React 18
- **Build Tool**: Vite 5
- **Lenguaje**: TypeScript 5
- **Routing**: React Router v6

### Estilos
- **CSS Framework**: Tailwind CSS 3
- **PostCSS**: Para procesamiento de CSS
- **Autoprefixer**: Compatibilidad de navegadores

### Estado y Datos
- **Estado Global**: Zustand (ligero y simple)
- **HTTP Client**: Axios
- **Formularios**: React Hook Form + Zod (validación)

### UI/UX
- **Iconos**: Lucide React (iconos modernos y consistentes)
- **Tema**: Claro (expandible a oscuro en el futuro)

### Desarrollo
- **Linter**: ESLint
- **Formatter**: Prettier
- **Type Checking**: TypeScript strict mode

## 🏗️ Estructura del Proyecto

```
ganar-mas-frontend/
├── public/
│   ├── favicon.ico
│   └── index.html
├── src/
│   ├── assets/              # Recursos estáticos
│   │   ├── images/
│   │   └── icons/
│   ├── components/          # Componentes reutilizables
│   │   ├── common/         # Componentes comunes
│   │   │   ├── Button/
│   │   │   ├── Input/
│   │   │   ├── Card/
│   │   │   ├── Modal/
│   │   │   └── Toast/
│   │   ├── layout/         # Componentes de layout
│   │   │   ├── Header/
│   │   │   ├── Footer/
│   │   │   ├── Sidebar/
│   │   │   └── Container/
│   │   └── features/       # Componentes específicos de features
│   ├── features/           # Features organizadas por dominio
│   │   ├── auth/
│   │   │   ├── components/  # Componentes específicos de auth
│   │   │   ├── hooks/       # useAuth, useLogin, etc.
│   │   │   ├── services/   # auth.service.ts
│   │   │   └── types/       # auth.types.ts
│   │   ├── rate-calculation/
│   │   │   ├── components/
│   │   │   ├── hooks/       # useRateCalculation, etc.
│   │   │   ├── services/   # rate-calculation.service.ts
│   │   │   └── types/       # rate-calculation.types.ts
│   │   └── user/
│   │       ├── components/
│   │       ├── hooks/       # useUserProfile, etc.
│   │       ├── services/   # user.service.ts
│   │       └── types/       # user.types.ts
│   ├── hooks/              # Custom hooks globales
│   │   ├── useLocalStorage.ts
│   │   └── useDebounce.ts
│   ├── services/           # Servicios API y configuración
│   │   ├── api/
│   │   │   ├── auth.ts
│   │   │   ├── rateCalculation.ts
│   │   │   └── user.ts
│   │   └── axios.ts        # Configuración de axios
│   ├── store/              # Estado global con Zustand
│   │   ├── slices/
│   │   │   ├── authStore.ts
│   │   │   └── userStore.ts
│   │   └── index.ts
│   ├── styles/             # Estilos globales
│   │   ├── globals.css
│   │   └── tailwind.css
│   ├── types/              # TypeScript types globales
│   │   └── index.ts
│   ├── utils/              # Utilidades
│   │   ├── formatters.ts
│   │   └── validators.ts
│   ├── App.tsx
│   ├── main.tsx
│   └── vite-env.d.ts
├── .env
├── .env.example
├── .gitignore
├── .eslintrc.cjs
├── .prettierrc
├── index.html
├── package.json
├── postcss.config.js
├── tailwind.config.js
├── tsconfig.json
├── tsconfig.node.json
├── vite.config.ts
└── README.md
```

## 🚀 Quick Start

### Prerrequisitos

- **Node.js**: 18.0.0 o superior**
- **npm/yarn/pnpm**: Gestor de paquetes
- **Backend**: Debe estar corriendo en http://localhost:8000

### Instalación

```bash
# Navegar al directorio del frontend
cd ganar-mas-frontend

# Instalar dependencias
npm install

# Copiar variables de entorno
cp .env.example .env

# Editar .env con tus configuraciones (opcional)
# Los valores por defecto funcionan para desarrollo local
```

### Desarrollo

```bash
# Iniciar servidor de desarrollo
npm run dev
```

La aplicación estará disponible en **http://localhost:3000**

### Build de Producción

```bash
# Crear build optimizado
npm run build

# Preview del build localmente
npm run preview
```

## 📝 Variables de Entorno

Crear archivo `.env` en la raíz del proyecto:

```env
# API Backend
VITE_API_URL=http://localhost:8000/api

# App
VITE_APP_NAME=Ganar Más
VITE_APP_VERSION=1.0.0
```

### Variables Disponibles

- `VITE_API_URL`: URL base del backend API (requerido)
- `VITE_APP_NAME`: Nombre de la aplicación
- `VITE_APP_VERSION`: Versión de la aplicación

## 🎨 Sistema de Diseño

### Colores

El sistema de colores está basado en Tailwind CSS con personalizaciones:

```javascript
// Colores principales
primary: {
  50: '#f0f9ff',   // Muy claro
  100: '#e0f2fe',
  200: '#bae6fd',
  300: '#7dd3fc',
  400: '#38bdf8',
  500: '#0ea5e9',  // Color principal (azul)
  600: '#0284c7',
  700: '#0369a1',
  800: '#075985',
  900: '#0c4a6e',  // Muy oscuro
}

// Estados
success: '#10b981'  // Verde
warning: '#f59e0b'  // Amarillo
error: '#ef4444'    // Rojo
info: '#3b82f6'     // Azul información
```

### Tipografía

- **Fuente Principal**: Inter (sans-serif)
- **Tamaños**: Basados en escala de Tailwind
- **Pesos**: 400 (normal), 500 (medium), 600 (semibold), 700 (bold)

### Componentes Base

#### Button
```tsx
<Button variant="primary" size="md" disabled={false}>
  Click me
</Button>
```

Variantes: `primary`, `secondary`, `outline`, `ghost`, `danger`
Tamaños: `sm`, `md`, `lg`

#### Input
```tsx
<Input
  type="text"
  label="Nombre"
  placeholder="Ingresa tu nombre"
  error="Campo requerido"
/>
```

#### Card
```tsx
<Card>
  <CardHeader>
    <CardTitle>Título</CardTitle>
  </CardHeader>
  <CardContent>
    Contenido de la tarjeta
  </CardContent>
</Card>
```

#### Modal
```tsx
<Modal isOpen={isOpen} onClose={handleClose} title="Título">
  Contenido del modal
</Modal>
```

#### Toast
```tsx
toast.success("Operación exitosa")
toast.error("Error al procesar")
toast.warning("Advertencia")
toast.info("Información")
```

## 🧩 Features Principales

### 🔐 Autenticación

- **Login**: Autenticación con email/username y contraseña
- **Registro**: Creación de cuenta con validación
- **Gestión de Tokens**: Almacenamiento y renovación automática de JWT
- **Protección de Rutas**: Rutas privadas y públicas
- **Recuperación de Contraseña**: (Futuro)

**Componentes:**
- `LoginForm`
- `RegisterForm`
- `AuthGuard` (HOC para proteger rutas)

**Hooks:**
- `useAuth()`: Estado y funciones de autenticación
- `useLogin()`: Hook específico para login
- `useRegister()`: Hook específico para registro

### 💰 Cálculos de Tarifas

- **Crear Cálculo**: Formulario para nuevo cálculo de tarifa
- **Listar Cálculos**: Tabla/página con todos los cálculos del usuario
- **Editar Cálculo**: Modificar cálculos existentes
- **Eliminar Cálculo**: Eliminación con confirmación
- **Recalcular**: Recalcular con nuevos parámetros
- **Resumen Estadístico**: Dashboard con métricas

**Componentes:**
- `CalculationForm`
- `CalculationList`
- `CalculationCard`
- `CalculationSummary`

**Hooks:**
- `useRateCalculation()`: CRUD de cálculos
- `useCalculationSummary()`: Resumen estadístico

### 👤 Perfil de Usuario

- **Ver Perfil**: Visualización de datos del usuario
- **Editar Perfil**: Actualización de información
- **Configuración**: País, moneda, profesión

**Componentes:**
- `UserProfile`
- `UserProfileForm`
- `UserSettings`

**Hooks:**
- `useUserProfile()`: Gestión del perfil

## 📦 Dependencias Principales

### Producción

```json
{
  "react": "^18.2.0",
  "react-dom": "^18.2.0",
  "react-router-dom": "^6.20.0",
  "axios": "^1.6.2",
  "zustand": "^4.4.7",
  "react-hook-form": "^7.48.2",
  "zod": "^3.22.4",
  "@hookform/resolvers": "^3.3.2",
  "lucide-react": "^0.294.0",
  "tailwindcss": "^3.3.6"
}
```

### Desarrollo

```json
{
  "@types/react": "^18.2.43",
  "@types/react-dom": "^18.2.17",
  "@typescript-eslint/eslint-plugin": "^6.13.1",
  "@typescript-eslint/parser": "^6.13.1",
  "@vitejs/plugin-react": "^4.2.1",
  "autoprefixer": "^10.4.16",
  "eslint": "^8.54.0",
  "eslint-plugin-react-hooks": "^4.6.0",
  "eslint-plugin-react-refresh": "^0.4.4",
  "postcss": "^8.4.32",
  "prettier": "^3.1.0",
  "typescript": "^5.3.2",
  "vite": "^5.0.5"
}
```

## 📜 Scripts Disponibles

```bash
# Desarrollo
npm run dev          # Inicia servidor de desarrollo (Vite)

# Build
npm run build        # Crea build de producción optimizado
npm run preview      # Preview del build localmente

# Calidad de Código
npm run lint         # Ejecuta ESLint
npm run lint:fix     # Ejecuta ESLint y corrige automáticamente
npm run format       # Formatea código con Prettier
npm run type-check   # Verifica tipos TypeScript sin compilar

# Testing (cuando se implemente)
npm run test         # Ejecuta tests
npm run test:watch   # Tests en modo watch
npm run test:coverage # Tests con cobertura
```

## 🧪 Testing

### Estrategia de Testing

- **Unit Tests**: Componentes y utilidades con Vitest
- **Integration Tests**: Flujos completos de features
- **E2E Tests**: (Futuro) Con Playwright o Cypress

### Ejecutar Tests

```bash
npm run test
```

## 🔗 Integración con Backend

### Configuración de API

El frontend se comunica con el backend a través de Axios configurado en `src/services/axios.ts`:

```typescript
// Configuración base
baseURL: import.meta.env.VITE_API_URL
headers: {
  'Content-Type': 'application/json'
}

// Interceptores
- Request: Agrega token JWT automáticamente
- Response: Maneja errores y renovación de tokens
```

### Autenticación

1. **Login**: `POST /api/auth/login/` → Recibe `access` y `refresh` tokens
2. **Almacenamiento**: Tokens guardados en localStorage (o cookies)
3. **Headers**: Token incluido automáticamente en cada request
4. **Renovación**: Refresh token usado automáticamente cuando expira

### Endpoints Principales

#### Autenticación
- `POST /api/auth/register/` - Registro
- `POST /api/auth/login/` - Login
- `POST /api/auth/refresh/` - Renovar token

#### Usuario
- `GET /api/profile/me/` - Obtener perfil
- `PATCH /api/profile/me/` - Actualizar perfil

#### Cálculos
- `GET /api/calculations/` - Listar cálculos
- `POST /api/calculations/` - Crear cálculo
- `GET /api/calculations/{id}/` - Detalle
- `PUT /api/calculations/{id}/` - Actualizar
- `DELETE /api/calculations/{id}/` - Eliminar
- `POST /api/calculations/{id}/recalculate/` - Recalcular
- `GET /api/calculations/summary/` - Resumen

#### Configuraciones
- `GET /api/tax-configs/` - Listar configuraciones
- `GET /api/tax-configs/by_country/?country=Chile` - Por país

## 📚 Convenciones de Código

### Nombres de Archivos

- **Componentes**: PascalCase - `UserProfile.tsx`
- **Hooks**: camelCase con prefijo `use` - `useAuth.ts`
- **Servicios**: kebab-case - `auth.service.ts`
- **Utilidades**: camelCase - `formatters.ts`
- **Types**: camelCase con sufijo `.types.ts` - `user.types.ts`

### Estructura de Componentes

```tsx
// 1. Imports
import React from 'react'
import { Button } from '@/components/common'

// 2. Types/Interfaces
interface ComponentProps {
  title: string
  onClick: () => void
}

// 3. Component
export const Component: React.FC<ComponentProps> = ({ title, onClick }) => {
  // 4. Hooks
  const [state, setState] = React.useState()
  
  // 5. Handlers
  const handleClick = () => {
    // ...
  }
  
  // 6. Render
  return (
    <div>
      <h1>{title}</h1>
      <Button onClick={handleClick}>Click</Button>
    </div>
  )
}
```

### Imports

Usar alias `@/` para imports desde `src/`:

```tsx
// ✅ Correcto
import { Button } from '@/components/common'
import { useAuth } } from '@/features/auth/hooks'

// ❌ Evitar
import { Button } from '../../../components/common'
```

### Estado Global (Zustand)

```typescript
// store/slices/authStore.ts
import { create } from 'zustand'

interface AuthState {
  user: User | null
  token: string | null
  login: (email: string, password: string) => Promise<void>
  logout: () => void
}

export const useAuthStore = create<AuthState>((set) => ({
  user: null,
  token: null,
  login: async (email, password) => {
    // Lógica de login
  },
  logout: () => set({ user: null, token: null }),
}))
```

### Formularios (React Hook Form + Zod)

```typescript
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

const schema = z.object({
  email: z.string().email('Email inválido'),
  password: z.string().min(6, 'Mínimo 6 caracteres'),
})

type FormData = z.infer<typeof schema>

const MyForm = () => {
  const { register, handleSubmit, formState: { errors } } = useForm<FormData>({
    resolver: zodResolver(schema),
  })
  
  // ...
}
```

## 🎯 Roadmap

### Fase 1: MVP (Actual)
- ✅ Estructura del proyecto
- ✅ Configuración base
- ⏳ Autenticación
- ⏳ Cálculos de tarifas básicos
- ⏳ Perfil de usuario

### Fase 2: Mejoras
- [ ] Dashboard con gráficos
- [ ] Exportar cálculos (PDF, Excel)
- [ ] Comparativas de tarifas
- [ ] Historial de cambios

### Fase 3: Avanzado
- [ ] Tema oscuro
- [ ] Modo offline
- [ ] Notificaciones push
- [ ] Integración con herramientas de tracking

## 🐛 Troubleshooting

### El frontend no se conecta al backend

**Solución**: Verificar que:
1. El backend esté corriendo en `http://localhost:8000`
2. `VITE_API_URL` en `.env` apunte correctamente
3. No haya problemas de CORS (verificar configuración del backend)

### Error de tipos TypeScript

**Solución**: 
```bash
npm run type-check
```

### Estilos de Tailwind no se aplican

**Solución**: Verificar que:
1. `tailwind.config.js` tenga los paths correctos
2. `globals.css` importe Tailwind
3. Reiniciar el servidor de desarrollo

## 📄 Licencia

MIT License

## 👥 Contribuir

1. Fork el proyecto
2. Crea una rama feature: `git checkout -b feature/nueva-funcionalidad`
3. Commit tus cambios: `git commit -m 'feat: agrega nueva funcionalidad'`
4. Push a la rama: `git push origin feature/nueva-funcionalidad`
5. Abre un Pull Request

---

**Desarrollado con ❤️ para freelancers y profesionales independientes**

