# GameBBVA - Zombie Task 🧟‍♂️

Un juego interactivo desarrollado como prueba técnica para BBVA. El jugador debe defender su posición contra una horda de "Zombie Tasks" usando diferentes tipos de personajes (Consultor, Creative Tech, Manager).

## 🎮 Descripción del Juego

**Zombie Task** es un juego de disparos 2D donde el jugador controla un héroe que debe eliminar zombies que representan tareas pendientes. El juego incluye:

- **Sistema de niveles progresivos**: La dificultad aumenta cada 10 segundos
- **Múltiples personajes**: Consultor, Creative Tech y Manager
- **Sistema de puntuación**: 10 puntos por cada zombie eliminado
- **Mecánicas de supervivencia**: El jugador tiene vidas limitadas
- **Controles intuitivos**: Movimiento con flechas y disparo con barra espaciadora

## 🚀 Instalación y Uso

### Prerrequisitos
- Node.js (versión 14 o superior)
- npm o yarn

### Instalación
```bash
# Clonar el repositorio
git clone https://github.com/GeoDistrotion/GameBBVA.git

# Navegar al directorio del proyecto
cd GameBBVA

# Instalar dependencias
npm install
```

### Scripts Disponibles

```bash
# Desarrollo - Inicia servidor de desarrollo
npm run start

# Construcción - Genera build de producción
npm run build

# Construcción con watch - Observa cambios automáticamente
npm run build:watch
```

## 🎯 Características

- **Canvas HTML5**: Renderizado 2D optimizado
- **Animaciones fluidas**: Sprites animados para personajes y zombies
- **Responsive Design**: Adaptable a diferentes tamaños de pantalla
- **Sistema de alertas**: Retroalimentación visual para el jugador
- **Gestión de estado**: Puntuación, nivel y datos del jugador persistentes
- **Detección de colisiones**: Mecánicas precisas de impacto

## 🛠️ Tecnologías Utilizadas

### Frontend
- **HTML5 Canvas**: Para el renderizado del juego
- **JavaScript ES6+**: Lógica del juego con clases y módulos
- **SCSS/CSS3**: Estilos y diseño responsive

### Herramientas de Desarrollo
- **Webpack 5**: Bundler y configuración de build
- **Babel**: Transpilador ES6+ a ES5
- **webpack-dev-server**: Servidor de desarrollo
- **ESLint**: Linting y calidad de código

### Plugins y Loaders
- **html-webpack-plugin**: Generación automática de HTML
- **css-loader**: Procesamiento de CSS
- **sass-loader**: Compilación de SCSS
- **style-loader**: Inyección de estilos
- **copy-webpack-plugin**: Copia de assets estáticos

## 🎮 Controles

- **← →** : Mover personaje izquierda/derecha
- **Barra espaciadora**: Disparar balas
- **Objetivo**: Eliminar todos los zombies antes de que te alcancen

## 📁 Estructura del Proyecto

```
GameBBVA/
├── src/
│   ├── js/
│   │   ├── classes/         # Clases del juego
│   │   │   ├── CanvasGame.js    # Motor principal del juego
│   │   │   ├── Player.js        # Clase jugador/zombies
│   │   │   ├── Bullet.js        # Clase proyectiles
│   │   │   └── ...
│   │   └── modules/         # Módulos auxiliares
│   ├── images/             # Assets visuales
│   ├── fonts/              # Fuentes BBVA
│   └── index.html          # Página principal
├── app/                    # Build de producción
└── webpack.config.js       # Configuración Webpack
```

## 🌟 Demo

[Enlace al juego en vivo](https://github.com/GeoDistrotion/GameBBVA) (si está disponible)

## 🔧 Desarrollo

### Branches
- **main**: Rama principal para producción
- **dev**: Rama de desarrollo

### Contribución
1. Fork el proyecto
2. Crea una rama feature (`git checkout -b feature/nueva-caracteristica`)
3. Commit tus cambios (`git commit -m 'Agregar nueva característica'`)
4. Push a la rama (`git push origin feature/nueva-caracteristica`)
5. Abre un Pull Request

## 📄 Créditos y Assets

### Recursos Visuales
- **Fondo principal**: [Zombie Vector](https://cdn2.vectorstock.com/i/1000x1000/80/56/zombie-face-vector-2578056.jpg) de VectorStock
- **Fondo secundario**: [Star Vector](https://www.freepik.com/vectors/star) por upklyak - Freepik
- **Personaje principal**: [THE BOY - FREE SPRITE](https://www.gameart2d.com/the-boy---free-sprites.html)

### Autor
**Jorge Sánchez Ruiz (Geo)**
- Email: geo.distor@gmail.com
- Teléfono: 5525616147

## 📝 Licencia

ISC License - Ver archivo LICENSE para más detalles.

## 🔗 Enlaces

- [Repositorio GitHub](https://github.com/GeoDistrotion/GameBBVA)
- [Issues](https://github.com/GeoDistrotion/GameBBVA/issues)

---

*Versión: 1.0.0*  
*Game powered by Geo*