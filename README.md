# Ecosistema Oasis

Plataforma web para una comunidad de iglesia, construida con **Next.js**. Reúne en un solo sitio la información pública de la comunidad y un panel de administración para gestionar el contenido.

## Funcionalidades

**Sitio público**
- Información de la iglesia y sus actividades
- Sección *Conecta* para nuevos visitantes
- Envío de peticiones de oración
- Biblioteca de recursos

**Panel de administración**
- Editor de landing pages por secciones
- Diseñador gráfico integrado (Fabric.js) para crear piezas visuales

## Tecnologías

Next.js (App Router) · React · TypeScript · Tailwind CSS · Fabric.js · Lucide Icons

## Cómo ejecutarlo

```bash
git clone https://github.com/pipe7mir/OaEcosystem.git
cd OaEcosystem
npm install
npm run dev
```

Abre [http://localhost:3000](http://localhost:3000) en el navegador. Las instrucciones de despliegue están en [DEPLOY.md](DEPLOY.md).

## Estructura

```
src/
├── app/
│   ├── (public)/   # conecta, iglesia, peticiones, recursos
│   └── admin/      # landing pages y diseñador
└── components/     # componentes de landing y del panel
```

## Autor

**Carlos Felipe Miranda Laguna** — [LinkedIn](https://www.linkedin.com/in/carlosfmiranda) · [GitHub](https://github.com/pipe7mir)
