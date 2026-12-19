# CASANO Digital QR Menu

Web menu for a frozen yogurt and protein food shop. Customers open it by scanning a QR code on the table, and the owner updates prices and products instantly from an admin panel.

[English](#english) | [Español](#español)

> **Client project.** The code and the business data are private. This repository explains the work that was done.
>
> **Proyecto de cliente.** El código y los datos del negocio son privados. Este repositorio explica el trabajo realizado.

<p align="center">
  <img src="screenshots/desktop.png" alt="CASANO menu on desktop" width="72%">
  <img src="screenshots/mobile.png" alt="CASANO menu on mobile" width="24%">
</p>

---

## English

### What was built

- **Fast, mobile-first menu**: categories, photos, prices, a step-by-step "build your bowl" flow, a notice banner, a welcome promo pop-up and promotions at the end of each category.
- **Admin panel**:
  - Mark products as **sold out** or **hidden** with one click.
  - Edit prices, names, descriptions and photos.
  - Reorder, add or delete categories and products.
  - Customers see the changes instantly.
- **Security**: keys live only on the server, temporary lockout after several failed attempts, sessions that expire, requests from other sites blocked and validation of everything that is saved.
- **Free, fixed link**: published on Cloudflare, so the printed QR never changes and nothing depends on a computer being on.
- **Printed material**: generator for table cards with the QR (A6) and A4 sheets ready to print.

### How it is built

- **React 19 + TypeScript + Vite**, styled with **Tailwind CSS** and animated with **Framer Motion**.
- **Cloudflare Workers** as API and file server, with **Workers KV** to store the edited menu.
- **Python** to generate the QR cards.

**Stack:** React, TypeScript, Vite, Tailwind CSS, Framer Motion, Cloudflare Workers + KV, Python

---

## Español

### Qué se hizo

- **Menú rápido y pensado para el celular**: categorías, fotos, precios, un flujo paso a paso de "arma tu bowl", un aviso superior, una ventana de promoción al entrar y promociones al final de cada categoría.
- **Panel admin**:
  - Marcar productos como **agotados** u **ocultos** con un clic.
  - Editar precios, nombres, descripciones y fotos.
  - Ordenar, agregar o borrar categorías y productos.
  - Los clientes ven los cambios al instante.
- **Seguridad**: las claves viven solo en el servidor, bloqueo temporal tras varios intentos fallidos, sesiones que caducan, bloqueo de peticiones de otros sitios y validación de todo lo que se guarda.
- **Link fijo y gratis**: publicado en Cloudflare, así el QR impreso nunca cambia y no depende de ninguna PC encendida.
- **Material impreso**: generador de carteles con el QR para mesa (A6) y hojas A4 listas para imprimir.

### Cómo está hecho

- **React 19 + TypeScript + Vite**, estilos con **Tailwind CSS** y animaciones con **Framer Motion**.
- **Cloudflare Workers** como API y servidor de archivos, con **Workers KV** para guardar el menú editado.
- **Python** para generar los carteles con QR.

**Tecnologías:** React, TypeScript, Vite, Tailwind CSS, Framer Motion, Cloudflare Workers + KV, Python
