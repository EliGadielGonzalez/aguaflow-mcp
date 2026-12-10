# Guion final — AguaFlow demo hackathon (2:03)

## Narración por escena

### 0:00–0:12.5 · Hook: el problema
En la Ciudad de México, llenar la cisterna no siempre depende de la llave. Depende de una pipa. Y pedirla puede ser una lotería: precio incierto, horarios que se caen y vecinos sin coordinarse.

### 0:12.5–0:26 · Solución en tres pasos
AguaFlow convierte ese caos en un acuerdo claro. Un hogar pide, los vecinos se suman con sus litros y un agente negocia con piperos de la zona. Cada casa acepta y paga solo su parte.

### 0:26–0:47 · Lupita crea el pedido
Lupita describe lo que necesita en lenguaje natural. El agente arma la ficha, revisa los datos con ella y genera el link para invitar a su calle.

### 0:47–1:06 · Ariana se suma
Ariana se suma con dos mil quinientos litros. El reparto queda visible para las dos: cinco mil litros, mil pesos en total, quinientos pesos por hogar.

### 1:06–1:22 · Negociación y misma versión
El agente negocia sin comprometer el dinero. Proveedor y compradores aceptan exactamente la misma versión: precio, litros y horario.

### 1:22–1:30 · Proveedor acepta
Don Carlos acepta el pedido y la pipa queda habilitada cuando el grupo completa el fondeo.

### 1:30–1:45 · Pago Tangem en sandbox
El pago es exclusivamente Tangem. La firma ocurre en tu tarjeta; el MCP solo prepara y lee la solicitud. AguaFlow nunca ve tus llaves. En esta grabación, el estado es sandbox y no representa dinero real.

### 1:45–1:54 · Entrega y liquidación
La entrega se registra por hogar con evidencia. Cada familia confirma solo su parte y la liquidación se calcula por partida.

### 1:54–2:03 · Cierre
Menos incertidumbre. Menos viajes a medias. Más agua para tu colonia. AguaFlow: únete al piloto.

## Notas de verdad y limitaciones

- No se usa la cifra de “97% de escasez” porque el brief no incluyó una fuente verificable.
- La verificación de piperos se menciona, si acaso, como parte del piloto; no como una función ya operativa.
- La integración Tangem MCP/QR autenticada no está disponible en el remoto consultado: la rama `work/blk-dev` y los commits `08f4bfe`, `f84c3dd`, `ef7fddf` no existen en `Devocalli/AguaFlow_Web`, y no existe `Frontend/mcp-bridge/bridge.mjs`. Por eso la escena Tangem se presenta como una tarjeta explícita de **sandbox / esperando autorización**, sin simular una wallet conectada ni un pago real.
- Los pagos mostrados en la app son el flujo demo/mock idempotente del producto; el video lo deja explícito en la narración y en la tarjeta de sandbox.
- Las personas y montos son datos demo del brief: Lupita Morales, Ariana Gómez, Don Carlos / Pipas del Valle, 5,000 L, $1,000 MXN y $500 por hogar.
- Cambio mínimo de grabación: en `Frontend/src/api.ts` la tarifa mock sube de 190 a 200 por 1,000 L para que el flujo demo coincida con el brief ($1,000 total / $500 por hogar). No se tocó Backend.
