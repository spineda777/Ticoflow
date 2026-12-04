# 🐦 TicoFlow

**Open-source booking and operations platform for small tourism businesses in Costa Rica.**
*Plataforma de código abierto para reservas y operaciones de pequeños negocios de turismo en Costa Rica.*

[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)
![Status](https://img.shields.io/badge/status-early%20MVP-orange)

[English](#english) · [Español](#español)

---

## English

### The problem
Many small tour operators, hotels and local guides in Costa Rica still manage reservations through WhatsApp chats, spreadsheets and paper. Existing booking tools are expensive, built for other markets, and rarely available in Spanish.

### The idea
TicoFlow aims to give small tourism businesses one simple place to manage tours, reservations and customers, in Spanish first, with a design that fits local operations.

### Current status
Early MVP. Today the repo contains a Next.js prototype of the booking flow (tour selection with a branded UI). The rest is the roadmap below, and contributions are welcome.

### Roadmap
- [ ] Dashboard
- [ ] Reservations management
- [ ] Customer CRM
- [ ] Analytics
- [ ] Settings and multi-language (ES/EN)
- [ ] Backend API and database
- [ ] Authentication

### Tech stack
Next.js 14 · React 18 · Tailwind CSS · Recharts · Lucide icons

### Getting started
```bash
git clone https://github.com/spineda777/Ticoflow.git
cd Ticoflow
npm install
npm run dev
```
Open http://localhost:3000.

> Note: the page imports `recharts`. If `npm run dev` complains about a missing module, run `npm install recharts`.

### Contributing
Issues and pull requests are welcome, especially:
- Translations and Spanish copy improvements
- UI/accessibility improvements
- Backend and database proposals
- Feedback from people who work in tourism

Look for issues labeled `good first issue`.

### License
MIT, see [LICENSE](LICENSE).

---

## Español

### El problema
Muchos operadores de tours, hoteles pequeños y guías locales en Costa Rica todavía manejan sus reservas por WhatsApp, hojas de cálculo y papel. Las herramientas existentes son caras, están pensadas para otros mercados y casi nunca están en español.

### La idea
TicoFlow busca ofrecer a los pequeños negocios de turismo un solo lugar para gestionar tours, reservas y clientes, primero en español y con un diseño pensado para la operación local.

### Estado actual
MVP temprano. Hoy el repositorio contiene un prototipo en Next.js del flujo de reserva (selección de tours con interfaz de marca). Lo demás es la hoja de ruta, y las contribuciones son bienvenidas.

### Hoja de ruta
- [ ] Panel principal (dashboard)
- [ ] Gestión de reservas
- [ ] CRM de clientes
- [ ] Analítica
- [ ] Configuración y multi-idioma (ES/EN)
- [ ] API y base de datos
- [ ] Autenticación

### Tecnologías
Next.js 14 · React 18 · Tailwind CSS · Recharts · Lucide icons

### Cómo empezar
```bash
git clone https://github.com/spineda777/Ticoflow.git
cd Ticoflow
npm install
npm run dev
```
Abre http://localhost:3000.

### Cómo contribuir
Se aceptan issues y pull requests, sobre todo:
- Traducciones y mejoras de textos en español
- Mejoras de interfaz y accesibilidad
- Propuestas de backend y base de datos
- Opiniones de personas que trabajan en turismo

Busca los issues con la etiqueta `good first issue`.

### Licencia
MIT, ver [LICENSE](LICENSE).

---
Created by [Steven Pineda](https://www.linkedin.com/in/spineda07) in Liberia, Guanacaste, Costa Rica.
