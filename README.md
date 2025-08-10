# 🎯 Tres en Línea (Tic Tac Toe) en React

[![React](https://img.shields.io/badge/React-18.0.0-61DAFB?logo=react)](https://react.dev/)
[![Estado del Proyecto](https://img.shields.io/badge/Estado-En%20Desarrollo-yellow)]()
[![Licencia MIT](https://img.shields.io/badge/Licencia-MIT-green)](LICENSE)
[![Hecho con ❤️](https://img.shields.io/badge/Made%20with-%E2%9D%A4-red)]()

Un sencillo pero entretenido juego de **Tres en línea** desarrollado con **React**, ideal para aprender conceptos básicos como componentes, estado y manejo de eventos.

---

## 🚀 Características

- 🖱️ Interfaz interactiva y responsiva.
- ♻️ Reinicio rápido de partida.
- 🏆 Detección automática de ganador o empate.
- 📱 Compatible con móviles y escritorio.
- ✨ Código limpio y fácil de entender para principiantes en React.

---

## 📂 Estructura del proyecto

```
/src
 ├── components
 │    ├── Square.js
 │── utils
 │    └── Functions.js
 ├── App.js
 ├── index.js
 └── styles.css
```

---

## 🛠️ Instalación y uso

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/nandoBurgos/tres-en-linea.git
   cd tres-en-linea
   ```

2. **Instalar dependencias**
   ```bash
   npm install
   ```

3. **Iniciar servidor de desarrollo**
   ```bash
   npm start
   ```

4. Abre en tu navegador:
   ```
   http://localhost:3000
   ```

---

## 📦 Scripts disponibles

- `npm start` → Ejecuta la app en modo desarrollo.
- `npm run build` → Genera la versión de producción en la carpeta `build`.

---

## 📸 Ejemplo de uso

1. Selecciona una casilla.
2. Alterna turnos entre **X** y **O**.
3. Gana el primero en alinear 3 símbolos.

---

## 🔄 Flujo del Juego

```mermaid
flowchart TD
    Inicio([Inicio del Juego])
    TurnoX[Turno del jugador X]
    TurnoO[Turno del jugador O]
    RevisarGanador{¿Hay un ganador o empate?}
    XGana([Gana jugador X 🏆])
    OGana([Gana jugador O 🏆])
    Empate([Empate 🤝])
    Reinicio[Reiniciar partida]

    Inicio --> TurnoX
    TurnoX --> RevisarGanador
    RevisarGanador -- No --> TurnoO
    TurnoO --> RevisarGanador
    RevisarGanador -- Sí y X --> XGana
    RevisarGanador -- Sí y O --> OGana
    RevisarGanador -- Empate --> Empate
    XGana --> Reinicio
    OGana --> Reinicio
    Empate --> Reinicio
    Reinicio --> TurnoX
```

---

## 🧩 Mejoras futuras

- 🔄 Modo multijugador en línea.
- 💾 Guardar el estado de la partida en localStorage.
- 🎨 Animaciones y mejoras visuales.
- 🤖 Añadir inteligencia artificial para jugar contra la computadora.

---

## 📜 Licencia

Este proyecto está bajo la licencia MIT.  
Puedes usarlo, modificarlo y distribuirlo libremente.

---

## 👨‍💻 Autor

Desarrollado por [Fernando Burgos](https://github.com/nandoBurgos) 💡