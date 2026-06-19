# 💰 FinControl — Sistema de Gestión de Préstamos

Sistema privado de gestión de préstamos personales. Una sola página HTML, sin servidor, sin base de datos externa. Todo se guarda en el navegador (localStorage).

---

## 🚀 Demo en vivo

> Publica este repositorio en GitHub Pages y accede desde tu dominio.

---

## ✨ Funciones principales

- **Login privado** con usuario y contraseña (admin + dependientes)
- **Préstamos Sane y por Cuotas** — semanal, quincenal, mensual
- **Cronograma de pagos** por préstamo con estado de cada cuota
- **Pagos** con selector rápido de cuotas (1 semana, 2 semanas, saldo total…)
- **Facturas automáticas** al registrar un pago — imprimir, compartir, PDF
- **Alertas** — vencidos, próximos a vencer, pendientes activos
- **Grupos** con representante y zona geográfica
- **Clientes** con cédula, teléfono, rol (miembro/representante)
- **Usuarios dependientes** con permisos por grupo
- **Configuración completa** — nombre del negocio, logo, color, pie de factura, RNC
- **Modo oscuro** / modo claro
- **Exportar e importar** datos en JSON (backup)
- **100% responsive** — funciona en móvil y escritorio

---

## 📁 Estructura del proyecto

```
fincontrol/
├── index.html        ← Aplicación completa (un solo archivo)
├── README.md         ← Este archivo
├── .nojekyll         ← Necesario para GitHub Pages
└── CNAME             ← Tu dominio personalizado (editar)
```

---

## 🌐 Publicar en GitHub Pages

### Paso 1 — Sube el repositorio a GitHub

```bash
git init
git add .
git commit -m "Primer commit — FinControl"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/fincontrol.git
git push -u origin main
```

### Paso 2 — Activa GitHub Pages

1. Ve a tu repositorio en GitHub
2. Click en **Settings** → **Pages**
3. En "Source" selecciona **Deploy from a branch**
4. Branch: **main** / Folder: **/ (root)**
5. Click **Save**

En 1-2 minutos tu app estará en:
```
https://TU_USUARIO.github.io/fincontrol/
```

---

## 🌍 Conectar tu dominio personalizado

### En GitHub Pages:
1. Ve a **Settings → Pages → Custom domain**
2. Escribe tu dominio: `app.tudominio.com`
3. Click **Save**
4. Marca ✅ **Enforce HTTPS**

### En tu proveedor de DNS (GoDaddy, Namecheap, Cloudflare, etc.):

**Si usas subdominio** (`app.tudominio.com`):
```
Tipo:  CNAME
Nombre: app
Valor:  TU_USUARIO.github.io
```

**Si usas dominio raíz** (`tudominio.com`):
```
Tipo:  A     Nombre: @    Valor: 185.199.108.153
Tipo:  A     Nombre: @    Valor: 185.199.109.153
Tipo:  A     Nombre: @    Valor: 185.199.110.153
Tipo:  A     Nombre: @    Valor: 185.199.111.153
```

Espera 10-30 minutos para que los DNS propaguen.

---

## 🔐 Credenciales por defecto

| Campo | Valor |
|-------|-------|
| Usuario | `admin` |
| Contraseña | `admin123` |

> ⚠️ **Cambia la contraseña** inmediatamente en **Configuración → Seguridad** después de entrar por primera vez.

---

## 💾 Datos y privacidad

- Todos los datos se guardan en **localStorage del navegador**
- No se envía ningún dato a ningún servidor
- Usa la función **Exportar datos** (menú lateral) para hacer backups regulares en JSON
- Para migrar a otro dispositivo: exporta el JSON en el dispositivo original e impórtalo en el nuevo

---

## 🛠 Tecnologías

- HTML5 · CSS3 · JavaScript vanilla
- Google Fonts (DM Serif Display, Inter, JetBrains Mono)
- Sin frameworks, sin dependencias, sin servidor

---

## 📱 Compatibilidad

| Plataforma | Soporte |
|-----------|---------|
| Chrome / Edge | ✅ Completo |
| Firefox | ✅ Completo |
| Safari / iOS | ✅ Completo |
| Android Chrome | ✅ Completo |

---

*FinControl — Sistema privado de gestión de préstamos*
