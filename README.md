<div align="center">

# 💰 Cotizador de Criptomonedas

### Consulta valores de criptomonedas frente a monedas fiduciarias

[![React](https://img.shields.io/badge/React-18-61DAFB?style=for-the-badge&logo=react&logoColor=black)](https://react.dev/)
[![Vite](https://img.shields.io/badge/Vite-6-646CFF?style=for-the-badge&logo=vite&logoColor=white)](https://vite.dev/)
[![CryptoCompare](https://img.shields.io/badge/API-CryptoCompare-2F81F7?style=for-the-badge)](https://www.cryptocompare.com/)

**Aplicación web para consultar precios y variaciones de criptomonedas mediante la API de CryptoCompare.**

</div>

---

## Descripción

El cotizador permite seleccionar una moneda de referencia y una criptomoneda para consultar su cotización. La aplicación solicita los datos al servicio de CryptoCompare y muestra la información obtenida en una interfaz de React.

## Información consultada

- Precio de la criptomoneda en la moneda elegida.
- Precio máximo y mínimo del día, según la respuesta de la API.
- Variación porcentual de las últimas 24 horas.
- Datos de cotización devueltos por el proveedor.

Los datos dependen de la disponibilidad y las condiciones de la API externa. No constituyen asesoramiento ni una recomendación de inversión.

## Tecnologías

- **React 18:** interfaz y estado de la aplicación.
- **Vite 6:** servidor de desarrollo y build.
- **Emotion:** estilos mediante componentes.
- **CryptoCompare API:** fuente externa de precios.

## 🚀 Instalación

### Requisitos

- Node.js 18 o superior.
- npm.

### Ejecutar localmente

~~~bash
git clone https://github.com/KevPatterson/Cotizador-de-Criptomonedas-en-React.git
cd Cotizador-de-Criptomonedas-en-React
npm install
npm run dev
~~~

Abre la dirección que indique Vite en la terminal (normalmente `http://localhost:5173`).

### Scripts

~~~bash
npm run dev      # Servidor de desarrollo
npm run build    # Compilación de producción
npm run preview  # Vista previa del build
npm run lint     # Revisión con ESLint
~~~

## Funcionamiento

1. Selecciona la moneda de referencia.
2. Selecciona la criptomoneda que deseas consultar.
3. La aplicación realiza una solicitud a CryptoCompare.
4. Revisa el precio y los datos de variación devueltos.

## Consideraciones

- Requiere conexión a Internet para consultar los datos.
- Los valores pueden cambiar y pueden existir retrasos o límites en el servicio externo.
- Una respuesta de API no debe interpretarse como garantía de precio ejecutable en un mercado.

---

<div align="center">

Desarrollado por **[Kevin Reinaldo Patterson Forján](https://github.com/KevPatterson)**

[Repositorio](https://github.com/KevPatterson/Cotizador-de-Criptomonedas-en-React)

</div>
