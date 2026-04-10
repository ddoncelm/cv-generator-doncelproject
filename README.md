# CV Generator Pro · DoncelProject

Generador inteligente de Curriculum Vitae para profesionales sanitarios e investigadores.

## Características

- **Extracción IA**: Sube documentos (PDF, DOC, TXT) y la IA extrae automáticamente la información curricular
- **6 plantillas**: Profesional, Académico, Moderno, Minimalista, Europass, Clínico (SSPA)
- **Multiplataforma**: Funciona en PC, Android e iOS como PWA
- **Actualizable**: Añade nuevos documentos para actualizar el CV existente
- **Foto opcional**: Incluye o excluye foto identificativa
- **Exportación**: PDF y formato LibreOffice/Word
- **Datos en local**: Todo se guarda en localStorage del navegador
- **Acceso protegido**: Contraseña de acceso a la aplicación

## Despliegue en Netlify

1. Sube este repositorio a GitHub
2. Conecta el repo en [Netlify](https://app.netlify.com)
3. Deploy automático (no requiere build)

## Uso de la API

La app usa la API de Anthropic (Claude) para la extracción inteligente de datos:
- La API Key se introduce en runtime por el usuario
- Se almacena solo en `sessionStorage` (se borra al cerrar pestaña)
- Nunca se envía a servidores propios ni se hardcodea
- Se valida formato `sk-ant-` antes de cada llamada
- Header correcto: `x-api-key`

## Stack

- HTML5 / CSS3 / Vanilla JS
- jsPDF + html2canvas (exportación PDF)
- API Anthropic Claude (extracción IA)
- PWA-ready con manifest.json

---

Desarrollado por **DoncelProject** · doncel.project@gmail.com
