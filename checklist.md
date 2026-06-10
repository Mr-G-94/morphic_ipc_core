# CHECKLIST: morphic_ipc_core

## 🔲 FASE 1: Entorno de Compilación Estricto y Servidor Eco
- [ ] Instalar `clang`, `make` y `binutils` en el entorno.
- [ ] Crear un archivo `Makefile` con banderas estrictas: `-Wall -Wextra -Werror -std=c++20`.
- [ ] Escribir el archivo `main.cpp` inicializando las llamadas `socket()`, `bind()` and `listen()`.
- [ ] Configurar el socket para usar la familia `AF_UNIX` apuntando a un archivo local.
- [ ] Probar conectividad enviando texto usando `nc -U /ruta/al/socket`.

## 🔲 FASE 2: Protocolo de Mensajería Binaria Avanzada (Zero-Copy)
- [ ] Definir el `struct MorphicPacketHeader` usando directivas de alineación de memoria (`alignas`).
- [ ] Asegurar que el tamaño total del Header sea exactamente de 32 bytes (`static_assert(sizeof(MorphicPacketHeader) == 32)`).
- [ ] Implementar la lectura del socket leyendo primero los 32 bytes del header.
- [ ] Probar la robustez enviando paquetes corruptos para certificar que el binario no lanza un Segmentation Fault.

## 🔲 FASE 3: Handshake de Elevación e Inyección (Shizuku-less Engine)
- [ ] Generar un par de llaves criptográficas RSA nativamente en la Morphic App en Kotlin.
- [ ] Desarrollar la rutina en la App que escanee puertos abiertos en `localhost` (Wireless ADB: 30000-45000).
- [ ] Ejecutar el protocolo de autenticación ADB contra el loopback local.
- [ ] Enviar el comando ADB para depositar el binario de C++ en `/data/local/tmp/morphic_daemon` y darle permisos (`chmod +x`).

## 🔲 FASE 4: Blindaje y Publicación en GitHub
- [ ] Migrar el bucle principal de escucha del socket a un hilo dedicado utilizando `std::jthread`.
- [ ] Implementar un mecanismo de desconexión limpia que remueva el archivo del socket (`unlink`).
- [ ] Validar que la latencia de ida y vuelta (Round-Trip Time) sea inferior a 2 milisegundos.
- [ ] Crear el repositorio público en GitHub, subir el código limpio y redactar un README.md de impacto.
