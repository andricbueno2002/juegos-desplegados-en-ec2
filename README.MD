# 🎮 Web3 Games Collection

Colección de 3 juegos arcade con temática Web3/Crypto, desarrollados con HTML5, CSS3 y JavaScript puro. Desplegados en AWS S3 con hosting estático.

## 🕹️ Juegos

### 1. CryptoSnake 🐍
Juego de Snake clásico con tokens cripto como comida.
- Recolecta BTC (10pts), ETH (5pts) y SOL (3pts)
- Sistema de niveles progresivos
- Puntuación máxima guardada en localStorage
- Sonido con Web Audio API

### 2. NFT Memory 🃏
Juego de memoria con cartas NFT temáticas.
- 8 pares de NFTs para encontrar
- Recompensa en ETH según eficiencia
- Temporizador y contador de movimientos
- Efectos de flip 3D en CSS

### 3. DeFi Breakout ⚡
Juego Breakout/Arkanoid con bloques cripto.
- Símbolos de criptomonedas en los bloques
- Sistema de niveles con velocidad creciente
- Ganancias simuladas en USD
- Control por mouse y teclado

## 🛠️ Tecnologías
- HTML5 Canvas (Snake, Breakout)
- CSS3 Animations & Transforms (Memory)
- Web Audio API (sonido procedural en los 3 juegos)
- JavaScript ES6+
- Sin dependencias externas

## 🚀 Despliegue en AWS S3

### Prerrequisitos
- Cuenta de AWS
- AWS CLI instalado
- Bucket S3 configurado para hosting estático

### Pasos para desplegar

```bash
# 1. Crear bucket S3
aws s3 mb s3://mi-web3-games

# 2. Habilitar hosting estático
aws s3 website s3://mi-web3-games --index-document index.html

# 3. Hacer el bucket público
aws s3api put-bucket-policy --bucket mi-web3-games --policy '{
  "Version": "2012-10-17",
  "Statement": [{
    "Effect": "Allow",
    "Principal": "*",
    "Action": "s3:GetObject",
    "Resource": "arn:aws:s3:::mi-web3-games/*"
  }]
}'

# 4. Subir los archivos
aws s3 sync ./web3-games s3://mi-web3-games/

# 5. URL de acceso:
# http://mi-web3-games.s3-website-us-east-1.amazonaws.com
```

## 📁 Estructura del Proyecto

```
web3-games/
├── README.md
├── index.html              (menú principal)
├── game1-snake/
│   └── index.html
├── game2-memory/
│   └── index.html
└── game3-breakout/
    └── index.html
```

## 📸 Capturas de Pantalla
Ver carpeta `/screenshots/` o el informe PDF adjunto.

## 👤 Autor
Proyecto académico — Desarrollo Web3