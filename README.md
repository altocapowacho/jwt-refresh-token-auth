# jwt-refresh-token-auth

Implementación de autenticación stateless con JWT y rotación de refresh tokens.

El access token dura 15 minutos. El refresh token se rota en cada uso y se invalida si se detecta reutilización. Los datos sensibles van cifrados con AES-256-GCM.

Lo saqué del sistema de auth que uso en Udix. Sin dependencias de sesiones ni cookies de servidor.

Stack: Node.js, TypeScript, JWT, AES-256.
