# api-conversiones-marketing-medico
# Post-Mortem Técnico: El día que las conversiones de Meta Ads "desaparecieron" para nuestras clínicas médicas

## 1. Contexto
En nuestra agencia de marketing especializada en el sector salud, gestionamos estrategias integrales de Paid Media (Meta Ads y Google Ads) y Social Media para clínicas dentales, médicos especialistas y centros de salud privados. Con el fin de maximizar el retorno de inversión (ROI) y garantizar el flujo de pacientes, conectamos los formularios de captación de leads con los sistemas de agenda interna de las clínicas. Toda nuestra base de conocimientos, flujos de automatización y manuales se gestionan en Notion.

## 2. El Problema
Durante el lanzamiento de una campaña de implantes dentales de alta gama para una red de clínicas odontológicas, el algoritmo de optimización de Meta Ads comenzó a comportarse de manera errática, disparando el costo por cliente potencial (CPL) en un 250% y deteniendo casi por completo la llegada de pacientes reales a los consultorios.
- **Impacto técnico:** El servidor intermedio encargado de gestionar la API de Conversiones (CAPI) de Meta comenzó a rechazar las solicitudes, arrojando errores masivos de tipo `400 Bad Request`. Esto impidió que los eventos web "Cita Agendada" se deduplicaran de manera correcta con el Píxel del navegador.
- **Impacto de negocio:** Para los doctores y administradores de las clínicas dentales, la percepción fue que las campañas dejaron de funcionar. El presupuesto publicitario se estaba consumiendo, pero las salas de espera estaban vacías.

## 3. Acciones Tomadas y Análisis Post-Mortem Constructivo
Fieles a la cultura de ingeniería de Google SRE, el equipo realizó un análisis retrospectivo centrado en los procesos (Blameless Post-Mortem).
- **Descripción del incidente:** Una actualización imprevista en las políticas globales de privacidad para formularios del sector salud requirió un endurecimiento en el cifrado de datos (hashing SHA-256) de la información sensible del paciente antes de ser enviada a los servidores de Meta. Nuestro script de integración no procesó correctamente los campos vacíos, rompiendo la estructura de datos (payload) enviada por el webhook.
- **Análisis de causa raíz:** El validador estricto del webhook de la API rechazaba el lote completo de leads recibidos en una hora si un solo paciente omitía rellenar un campo opcional (como el teléfono secundario).

### Solución aplicada en el Controlador del Webhook:
```javascript
// Implementación de la corrección del Payload para Meta CAPI (Sector Salud)
app.post('/api/meta-capi', (req, res) => {
    const { email, telefono } = req.body;

    // ANTES: Fallaba y bloqueaba el lote si el teléfono venía vacío al aplicar el hash
    // DESPUÉS: Validación condicional estricta respetando la privacidad médica
    const userData = {
        em: hashData(email)
    };

    if (telefono && telefono.trim() !== "") {
        userData.ph = hashData(telefono); // Solo aplica hash si el dato existe
    }

    sendToMetaCAPI(userData);
    res.status(200).json({ success: true, message: "Evento de salud procesado correctamente" });
});
Acciones correctivas implementadas: Se modificó el código del servidor para sanitizar y verificar los datos opcionales del paciente antes de aplicarles el algoritmo de cifrado, y se programó una integración directa con Slack para alertas en tiempo real.
