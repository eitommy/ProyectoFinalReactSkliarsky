# SkliarskySport | E-commerce con React y Firebase

Proyecto final académico de React: aplicación SPA de comercio electrónico de ropa deportiva.

## Funcionalidades

- Catálogo dinámico de productos desde Firestore, filtros por categoría y detalle de producto.
- Carrito global con Context API y persistencia mediante localStorage.
- Selección de cantidades y validación de stock.
- Checkout y generación de órdenes en Firestore.
- Diseño responsive y alertas con SweetAlert2.

## Tecnologías

React 19, JavaScript, Vite, React Router, Firebase Firestore, Context API, CSS y SweetAlert2.

## Instalación

```bash
git clone https://github.com/eitommy/ProyectoFinalReactSkliarsky.git
cd ProyectoFinalReactSkliarsky
npm install
```

Crear un archivo `.env` con los datos de una aplicación Firebase propia:

```dotenv
VITE_FIREBASE_API_KEY=
VITE_FIREBASE_AUTH_DOMAIN=
VITE_FIREBASE_PROJECT_ID=
VITE_FIREBASE_STORAGE_BUCKET=
VITE_FIREBASE_MESSAGING_SENDER_ID=
VITE_FIREBASE_APP_ID=
```

Configurar Firestore y sus reglas de acceso, y cargar productos de prueba en la colección `products`. La colección `orders` almacena las órdenes de compra. No utilizar datos personales reales para una demostración.

```bash
npm run dev
```

Abrir la URL indicada por Vite. Para generar una compilación de producción, ejecutar `npm run build`; para revisar el código, `npm run lint`.

## Modelo de producto de ejemplo

```json
{
  "title": "Remera Deportiva",
  "category": "remeras",
  "price": 15000,
  "description": "Tela deportiva",
  "image": "URL",
  "size": "L",
  "stock": 10
}
```

## Autor

Eithan Skliarsky — proyecto final del curso de React.
