# Banco FinanRed · Simulación académica

Abra `index.html` desde el ZIP extraído en Chrome, Edge o Firefox. Funciona sin servidor, datos personales ni credenciales. El selector de escenarios simula la respuesta de los adaptadores de identidad y antecedentes, la firma y el core bancario.

- Éxito: ingrese una solicitud, valide, firme y confirme el alta ficticia.
- Identidad observada: derive a revisión manual. La firma permanece deshabilitada.
- Servicio temporalmente caído: el primer intento queda pendiente. Reintente la misma solicitud y complete el flujo.
- Core temporalmente caído: firme y confirme. El primer intento no crea cuenta. Reintente la misma operación y compruebe que la cuenta se crea una sola vez.

Los tiempos de producción deben medirse en un piloto. La bitácora es temporal y se reinicia con la página.

Video del Sprint 1 consignado en el informe anterior: https://youtu.be/FnRpbHfh4oc
