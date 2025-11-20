# n8n – Flujo de seguimiento comercial para agente de seguros

Este repositorio contiene un flujo de automatización desarrollado en **n8n**, diseñado para ayudar a un agente de seguros a realizar el seguimiento de clientes que han recibido un formulario de cotización.

El objetivo del flujo es **notificar automáticamente al agente cuando un cliente no ha devuelto su formulario cumplimentado después de 48 horas**, permitiendo mejorar la gestión comercial y evitar oportunidades perdidas.

---

## 📝 ¿Cómo funciona el proceso?

1. **El cliente solicita una cotización** de uno de los productos de seguro.
2. **El agente envía un formulario** para recoger la información necesaria.
3. **El cliente rellena y envía el formulario**, cuyos datos se registran automáticamente en un **Google Sheet**.
4. El agente dispone de otra hoja donde registra:
   - Los clientes a los que se les envió un formulario  
   - El tipo de seguro solicitado  
   - La fecha en la que se envió el formulario  
5. Este flujo de n8n revisa esa hoja:
   - Comprueba si han pasado **48 horas** desde que se envió el formulario.  
   - Verifica si el cliente **ya envió** su respuesta.  
6. Si la respuesta **no ha sido recibida**, n8n **envía automáticamente un correo** al agente indicando que debe hacer seguimiento comercial.

---

## 🔄 Estructura del flujo

El flujo incluye los siguientes nodos:

- **On form submission** – Detecta respuestas del formulario  
- **Code in JavaScript** – Procesa los datos  
- **Append row in sheet** – Registra la información en Google Sheets  
- **Wait** – Espera 48 horas  
- **Get row(s) in sheet** – Consulta el estado del cliente  
- **IF** – Evalúa si el formulario ha sido recibido  
- **Send email** – Envía una notificación al agente  

---

## 🖼 Captura del flujo

![Flujo de n8n](./n8n%20flujo%20de%20automatización.png)

---

## 🎯 Beneficios del sistema

- Automatiza el seguimiento comercial.  
- Evita olvidos en la gestión de cotizaciones.  
- Mejora la productividad del agente.  
- Permite centralizar los datos en Google Sheets.  
- Asegura un contacto más oportuno con los clientes.

---

## 📌 Tecnologías utilizadas

- **n8n** para la automatización  
- **Google Sheets** como base de datos ligera  
- **JavaScript** para procesar datos  
- **Email** para notificaciones automáticas  

---

## 🚀 Objetivo del proyecto

Optimizar la gestión comercial del agente de seguros y asegurar que ningún cliente interesado quede sin seguimiento.

