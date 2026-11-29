# Nodo

Ecosistema digital para el Sistema de Innovación de la Universidad del Norte. Reúne en una aplicación móvil la publicación de ideas, la búsqueda de colaboradores, la formación de equipos y el seguimiento de proyectos estudiantiles.

## Demo

[![Demo de Nodo](https://img.youtube.com/vi/kWH3qlGzkGY/maxresdefault.jpg)](https://www.youtube.com/watch?feature=shared&v=kWH3qlGzkGY)

[Ver demo en YouTube](https://www.youtube.com/watch?feature=shared&v=kWH3qlGzkGY)

## Qué resuelve

Los estudiantes no tienen un canal centralizado para dar a conocer sus ideas ni para encontrar personas con las habilidades que necesitan. Quienes quieren participar tampoco ven con claridad los proyectos disponibles, sus requisitos y los cupos. Nodo concentra esa información y acompaña el recorrido desde la exploración hasta la colaboración del equipo.

El catálogo se puede explorar sin iniciar sesión. Publicar, postularse, chatear y registrar avances requiere autenticación.

## Equipo

Taller de Diseño de Interacción y Programación Móvil, Universidad del Norte.

**Diseño:** Valery Bravo Londoño y Camilo Andrés Darce Hamburger.

**Ingeniería:** Carlos Alberto Arango Mejia, Carlos Andrés Galvis Pajaro, Esteban David Arnedo Dadul y Andrés Felipe Monserrat Ardila.

## Funciones

- Catálogo con búsqueda, filtros por categoría y fichas de proyecto.
- Creación, edición y ocultamiento de iniciativas, con habilidades requeridas y cupos.
- Postulación, aceptación y rechazo de solicitudes.
- Estados del proyecto: Idea, En desarrollo y Cerrado.
- Chat del equipo, bitácora de avances y notificaciones internas.
- Perfil con los proyectos del usuario.

El líder administra solicitudes y cambios de estado. Los integrantes aceptados pueden comunicarse y registrar avances.

## Stack

- React Native con Expo y TypeScript
- Expo Router para la navegación
- Roble para autenticación y persistencia

## Cómo ejecutarlo

1. Instala las dependencias:

   ```bash
   npm install
   ```

2. Copia la configuración de entorno:

   ```bash
   cp .env.example .env
   ```

   En Windows PowerShell:

   ```powershell
   Copy-Item .env.example .env
   ```

   Las variables usan el prefijo `EXPO_PUBLIC_` y apuntan al contrato de Roble del proyecto. Los valores de `.env.example` son los de la sesión de invitado del catálogo.

3. Inicia la aplicación:

   ```bash
   npx expo start
   ```

Desde la salida de Expo puedes abrir un development build, un emulador de Android, el simulador de iOS o Expo Go. También están disponibles:

```bash
npm run android
npm run ios
npm run web
```

La app necesita conexión a internet para autenticarse y persistir datos en Roble.

## Verificación

```bash
npm test
npm run lint
```

`npm test` ejecuta las pruebas de aplicación, sesión, límites de arquitectura, repositorios y presentación.

## Documentación

- [Pieza de comunicación](docs/pieza%20de%20comunicacion.md)
- [Protocolo e informe de validación](docs/Protocolo%20e%20informe%20de%20validacion.md)
- Migraciones y scripts de diagnóstico de Roble en `docs/`

Repositorio: https://github.com/Carlosam7/Nodo-react-native
