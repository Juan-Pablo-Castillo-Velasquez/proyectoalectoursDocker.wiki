# Arquitectura del Frontend

Aplicación web de una sola página (SPA) ubicada en `alecktourfrondend/`.

## Tecnologías

| Tecnología | Uso |
| --- | --- |
| React + TypeScript | Interfaz y componentes tipados |
| Vite | Servidor de desarrollo y empaquetado |
| pnpm | Gestor de paquetes (no mezclar con npm) |
| Tailwind CSS | Estilos con tokens de marca en `theme.css` |
| Radix / shadcn | Componentes base de interfaz |
| Recharts | Gráficas del dashboard administrativo |

## Estructura general

```
alecktourfrondend/src/app/
├── components/
│   ├── admin/      # Módulos del panel administrativo
│   ├── payment/    # Componentes del flujo de pago
│   └── ...         # Navbar, Hero, SearchBar, HotelCard, etc.
├── pages/          # Home, SearchResults, HotelDetail, PackageDetail, Checkout, Testimonios, TravelInfo
├── services/       # Llamadas a la API, un archivo por entidad
└── theme.css       # Colores y tipografía de la marca
```

## Capas

| Capa | Responsabilidad |
| --- | --- |
| Páginas | Cada ruta de la aplicación |
| Componentes | Piezas reutilizables de interfaz |
| Servicios | Comunicación con el backend, agrupados por entidad (por ejemplo `hotel.service.ts`, `cliente.service.ts`) |
| Contextos | Estado compartido, como `AuthModalContext` (ventanas de login/registro) y `FavoritosContext` (favoritos del cliente) |

## Sitio público

- Home con buscador, ofertas, beneficios y testimonios.
- Resultados de búsqueda con filtros y orden.
- Detalle de hotel y de paquete.
- Checkout con pago, perfil del cliente con sus reservas, favoritos y notificaciones.

## Panel administrativo (`/admin`)

Un dashboard principal que carga un módulo por sección: reservas, cancelaciones, clientes, empresas, hoteles, paquetes, pagos, usuarios y notificaciones. Los módulos comparten componentes comunes (tablas, tarjetas de indicadores, ventanas modales).

## Reglas del equipo

- Componentes tipados, sin `any`.
- Los datos que se muestran vienen del backend, sin valores inventados.
- Un solo gestor de paquetes: `pnpm`.