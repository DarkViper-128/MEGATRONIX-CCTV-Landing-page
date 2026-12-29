# Contexto Técnico — MEGATRONIX CCTV Landing Page

> Documento de referencia para mantener sincronizadas las instancias de Claude (Claude Code y Claude en VS Code).
> Se actualiza con cada cambio relevante del proyecto. Estructura: Tech Spec + ADRs (Architecture Decision Records).

---

## 1. Estado actual

| Campo | Valor |
|-------|-------|
| Versión | 1.0.0 (inicial) |
| Repositorio | https://github.com/DarkViper-128/MEGATRONIX-CCTV-Landing-page.git |
| Rama principal | `main` |
| Sitio publicado | Pendiente de habilitar en GitHub Pages |
| Estructura | `index.html`, `css/style.css`, `js/main.js`, `README.md`, `CONTEXTO.md` |

---

## 2. Documentación de negocio

### 2.1 Modelo de negocio
MEGATRONIX CCTV es una empresa de soluciones tecnológicas para seguridad electrónica y conectividad.

**Servicios ofrecidos:**
1. Videovigilancia CCTV (cámaras, grabadores, almacenamiento, visualización local/remota)
2. Alarmas (sensores, paneles, sirenas, pruebas funcionales)
3. Control de acceso (lectores, credenciales, cerraduras, controladoras)
4. Videoporteros y citofonía
5. Redes y cableado industrial (Ethernet, IP, routers, switches, Wi-Fi, PoE)
6. Conectividad Starlink (instalación, configuración, pruebas)
7. Aire acondicionado (instalación, puesta en marcha, mantenimiento)
8. Arrendamiento de equipos de cómputo (escritorios, portátiles, monitores, impresoras)

**Segmentos de clientes:** hogares, fincas, apartamentos, oficinas, comercios, pymes, bodegas, talleres, espacios industriales, conectividad rural.

**Fuentes de ingresos:** venta de equipos, mano de obra de instalación, proyectos integrales, configuración y puesta en marcha, mantenimiento preventivo/correctivo, contratos de soporte, arrendamiento de equipos de cómputo.

**Eslogan:** Tecnología que protege y conecta.

**Contacto:** `megatronix.cctv@gmail.com` | `301 610 2771`

### 2.2 Identidad visual
- Personalidad de marca: tecnológica, confiable, innovadora, profesional, orientada a soluciones.
- Estilo visual: robótico y futurista, energía eléctrica azul, detalles metálicos, alto contraste.
- Colores principales (paleta azul eléctrico futurista):
  - `#080D18` — Negro tecnológico (fondo)
  - `#001B44` — Azul profundo
  - `#005BFF` — Azul eléctrico (color protagonista)
  - `#00BFFF` — Azul neón
  - `#00E5FF` — Cian brillante
  - `#B8F5FF` — Luz eléctrica

### 2.3 Alcance de la landing page
Una sola página, responsive (celular y computador), estática (GitHub Pages), costo $0 COP, 3 semanas de ejecución.

**Secciones incluidas:**
- Hero / presentación con propuesta de valor y CTA (botón "Solicitar cotización")
- Sección de servicios (las 5 áreas principales: Videovigilancia CCTV, Alarmas y control de acceso, Conectividad Starlink, Redes y cableado industrial, Aire acondicionado)
- Proyectos destacados (placeholder; requiere autorización de clientes para publicar fotos)
- Formulario de contacto (nombre, medio de contacto, descripción de la solicitud, consentimiento de tratamiento de datos personales conforme a Ley 1581 de 2012)
- Footer con datos de contacto y copyright

**Fuera de alcance (versión inicial):** tienda online, pagos, sitio de varias páginas, panel de administración, gestión de órdenes de servicio, backend propio, base de datos propia.

---

## 3. ADRs — Architecture Decision Records

### ADR-001: Hosting inicial en GitHub Pages

**Estado:** Aceptado  
**Fecha:** 2026-12-29  
**Decisión:** Publicar la landing page como sitio estático en GitHub Pages, sirviendo la rama `main` como origen del sitio.

**Contexto:**  
El modelo de negocio de MEGATRONIX CCTV actualmente solo requiere una landing page de una sola página para comunicar sus servicios y captar leads mediante un formulario de contacto. El presupuesto del proyecto es $0 COP y el plazo es de 3 semanas. No se justifica contratar hosting de pago, montar un servidor propio ni desarrollar una arquitectura completa con backend y base de datos para esta etapa.

**Alternativas consideradas:**
- **Hosting de pago + servidor propio:** mayor control, pero costo mensual y complejidad de mantenimiento que exceden el alcance actual.
- **Sitio multipágina con CMS:** más contenido editable por el cliente, pero requiere hosting, mantenimiento y supera el plazo de 3 semanas con costo $0.
- **Solo redes sociales y WhatsApp Business:** sin desarrollo, pero sin estructura ni registro ordenado de solicitudes y poca imagen profesional.

**Trade-offs:**

| A favor | En contra |
|---------|-----------|
| Costo $0 COP | Sitio estático sin procesamiento server-side |
| Despliegue simple mediante `git push` | Dependencia de servicios externos para el registro de solicitudes |
| HTTPS incluido automáticamente | Limitaciones del plan gratuito de GitHub Pages (tráfico, almacenamiento) |
| Suficiente para bajo volumen de tráfico (decenas de solicitudes/mes) | No hay panel de administración ni tienda online en esta versión |

**Consecuencias:**
- El formulario de contacto no envía datos a un backend propio. En esta versión se simula el envío con JavaScript; el cliente conectará el botón a un documento spreadsheet externo (Google Sheets) por su cuenta.
- No se maneja autenticación de usuarios ni base de datos de solicitudes en el sitio.
- El código y los activos quedan versionados en GitHub, lo que permite rollback y colaboración del equipo.

---

## 4. Reglas de trabajo (instancias de Claude)

1. **Explicación paso a paso:** cada cambio debe incluir qué se hace y por qué, sin dar nada por sabido.
2. **Decisiones documentadas:** para cada cambio se registra decisión arquitectónica, de diseño, funcional y no funcional.
3. **Sincronización:** este archivo (`CONTEXTO.md`) es la fuente de verdad para la instancia de Claude en VS Code. Copiar su contenido al iniciar cada conversación con esa instancia.
4. **Principios Skills AI (Karpathy Guidelines):**
   - Think Before Coding: no asumir, surfear dudas, definir criterios de éxito.
   - Simplicity First: código mínimo, nada especulativo.
   - Surgical Changes: tocar solo lo necesario, no reescribir código adyacente.
   - Goal-Driven Execution: metas verificables, iterar hasta verificarlas.

---

## 5. Pendientes

- [ ] Habilitar GitHub Pages en la configuración del repositorio (Settings > Pages > rama `main`)
- [ ] Conectar el formulario de contacto a Google Forms / Google Sheets (responsable: cliente)
- [ ] Recopilar contenido final del cliente (logo, textos, fotos de proyectos autorizadas)
- [ ] Ejecutar pruebas de usabilidad, compatibilidad y rendimiento (P1-P10 del plan)
- [ ] Solicitud de aceptación al cliente (prueba P10)
