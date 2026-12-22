<h1 align="center">Cesar Camacho Duran</h1>

<p align="center">
  <strong>Desarrollador fullstack · Seguridad</strong><br>
  Desarrollo web de punta a punta y especialidad en seguridad: Rust, Python, TypeScript y PostgreSQL<br>
  Santa Cruz de la Sierra, Bolivia
</p>

<p align="center">
  <a href="https://runer0101.github.io"><img src="https://img.shields.io/badge/Portafolio-00b86b?style=for-the-badge&logo=safari&logoColor=white" alt="Portafolio"></a>
  <a href="mailto:ccamachod6@gmail.com"><img src="https://img.shields.io/badge/Email-EA4335?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"></a>
  <a href="https://www.linkedin.com/in/cesar-camacho-duran-305579362/"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
</p>

---

## Enfoque

Mi especialidad es la **seguridad** y la aplico desde la ingeniería: herramientas propias en Rust y Python, análisis de enlaces y tráfico, y la misma disciplina de siempre — pruebas, integración continua y garantías que no dependen de la buena voluntad de nadie. El desarrollo fullstack es la base: entiendo el dato, los permisos y el despliegue porque los construí.

## Seguridad

### [analizador-phishing](https://github.com/runer0101/analizador-phishing) — analiza enlaces sin visitarlos

Lee el enlace **como texto** y devuelve un veredicto de riesgo con el motivo de cada señal: once señales que incluyen typosquatting de marcas, dominios con «@» y comparación carácter a carácter con el sitio oficial.
`Rust sin dependencias externas · WebAssembly en el navegador · CI · MIT` · [demo](https://runer0101.github.io/analizador-phishing/)

### [honeypot-casero](https://github.com/runer0101/honeypot-casero) — una trampa que registra al atacante

Trampa SSH y web de login en loopback: graba en JSONL cada intento, cada credencial y cada orden, con guardas de alcance para laboratorios autorizados.
`Rust sin dependencias externas · JSONL · CI · MIT`

### [apunte-htb-academy](https://github.com/runer0101/apunte-htb-academy) — apuntes de HTB Academy en español

Portal de estudio de los módulos de HTB Academy: cada pregunta del quiz en inglés, con su traducción, la respuesta y la explicación técnica de por qué es correcta.
`HTML/CSS/JS estático · sin build · GitHub Pages` · [ver la página](https://runer0101.github.io/apunte-htb-academy/)

## Desarrollo fullstack

### [Event-Roll](https://github.com/runer0101/Event-Roll) — control de acceso en vivo para eventos

Importación de invitados desde Excel, un código por ayudante con permisos individuales y marcado de entradas en tiempo real. **El check-in es atómico**: dos guardias sobre el mismo invitado producen una sola entrada, garantizado por la base de datos y no por el código de la aplicación.
`Next.js 16 · Prisma · PostgreSQL · 153 pruebas (142 unitarias + 11 e2e) · CI con typecheck, lint y e2e` · [demo](https://event-roll.vercel.app)

### [canchas-api](https://github.com/runer0101/canchas-api) — reservas que no pueden solaparse

Backend puro. Dos reservas activas de la misma cancha no pueden coexistir: lo impone un `exclusion constraint` de PostgreSQL sobre `tstzrange`, así que dos peticiones simultáneas reciben una reserva y un `409`, sin ventana entre la lectura y la escritura.
`Fastify · TypeScript · Zod · OpenAPI · 20 pruebas`

### [simulador-circuitos-malla](https://github.com/runer0101/simulador-circuitos-malla) — cálculo de mallas de Kirchhoff

Resuelve las corrientes y verifica la ley de tensiones malla por malla, con el circuito dibujado. Dos implementaciones equivalentes (Python como oráculo, Rust como servicio) con paridad numérica probada a 1e-9.
`Rust · axum · Docker · 54 pruebas · despliegue en Render` · [demo](https://simulador-circuitos-malla.onrender.com)

## Especialidad y herramientas

Cada área empieza por lo que uso a diario; debajo queda lo que he trabajado sin ser mi centro.

**Seguridad y pentesting** — Especialidad: **OWASP Top 10**, **análisis de phishing** y **honeypots**
También he trabajado con: autorización por rol y por inquilino · auditoría de dependencias · revisión con informe de severidad · contraseñas y sesiones · validación en el servidor · Linux · documentación de laboratorio (HTB Academy)

**Frontend** — Especialidad: **Next.js** y **Vue.js**
También he trabajado con: TypeScript · React · JavaScript · Tailwind · Vite · HTML/CSS

**Backend** — Especialidad: **Node.js** y **Python**
También he trabajado con: TypeScript · Fastify · Rust · Express · Laravel · PHP

**Datos** — Especialidad: **PostgreSQL**
También he trabajado con: MySQL · Prisma · migraciones versionadas

**Entrega** — Especialidad: **Docker** y **GitHub Actions**
También he trabajado con: Linux · Nginx · Git · Vercel · Render · fundamentos de AWS

**Pruebas** — Especialidad: **Vitest** y **Playwright**
También he trabajado con: PHPUnit · cargo test

## Cómo trabajo

- **Pruebas primero** cuando el comportamiento cambia; sin rojo observado no hay verde creíble.
- **La garantía vive en el dato, no en el código**: restricciones, claves y permisos en la base de datos.
- **Nada se declara que no se pueda sostener**: cada cifra de estos repositorios sale de su propio CI.
- **Alcance antes que herramienta**: en seguridad, permiso escrito, límites claros y registro de lo hecho.

---

<sub>Fullstack developer focused on security based in Santa Cruz de la Sierra, Bolivia. I build web applications end to end and security tools in Rust and Python, with database-enforced guarantees, tests and CI — not with promises in the README.</sub>
