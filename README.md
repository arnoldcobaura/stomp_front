# Chat STOMP Frontend

Una aplicación simple de chat que utiliza STOMP.js para comunicarse con un servidor WebSocket.

## Descripción

Este proyecto es una interfaz de chat ligera que demuestra cómo implementar comunicación en tiempo real utilizando el protocolo STOMP (Simple Text Oriented Messaging Protocol) sobre WebSockets. Se conecta a un servidor backend Spring Boot que maneja las conexiones WebSocket y la difusión de mensajes.

## Características

- Mensajería en tiempo real utilizando el protocolo STOMP
- Interfaz de usuario simple y limpia
- Conexión automática al servidor WebSocket
- Difusión de mensajes a todos los clientes conectados

## Requisitos previos

- Un servidor WebSocket compatible con STOMP en ejecución (por ejemplo, Spring Boot con soporte STOMP)
- Navegador web moderno con JavaScript habilitado

## Instalación

1. Clona este repositorio:
   ```
   git clone <url-del-repositorio>
   cd stomp_front
   ```

2. Instala las dependencias:
   ```
   npm install
   ```

3. Inicia el servidor de desarrollo:
   ```
   npx serve
   ```

4. Abre tu navegador y navega a `http://localhost:3000`

## Uso

1. Asegúrate de que tu servidor WebSocket esté en funcionamiento (por defecto: `http://localhost:8080/stomp-chat`)
2. Abre la aplicación en tu navegador
3. Escribe un mensaje en el campo de entrada
4. Haz clic en "Enviar" para difundir tu mensaje
5. Todos los clientes conectados recibirán y mostrarán el mensaje

## Configuración

Para cambiar la URL del servidor WebSocket, modifica la variable `socketUrl` en `stompchat.html`:

```javascript
const socketUrl = 'http://tu-servidor-url/stomp-chat';
```

## Dependencias

- [SockJS](https://github.com/sockjs/sockjs-client) - Biblioteca de emulación WebSocket
- [STOMP.js](https://github.com/jmesnil/stomp-websocket) - Cliente STOMP para navegadores web
- [serve](https://www.npmjs.com/package/serve) - Servidor de archivos estáticos para desarrollo

## Requisitos del Backend

Este frontend espera un backend Spring Boot con los siguientes endpoints:

- Endpoint WebSocket: `/stomp-chat`
- Destino para manejo de mensajes: `/app/chat`
- Tema de suscripción: `/topic/messages`

## Licencia

ISC

## Autor

ARNOLD COBA URA
