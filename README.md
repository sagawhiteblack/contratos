# Contract Studio

Aplicación web estática para generar, editar, guardar e imprimir contratos musicales bilingües:

- Split Autoral
- Producer Agreement, con módulos configurables de servicios, samples/interpolaciones, IA y réplicas digitales, SoundExchange, regalías, crédito y cadena de titularidad
- Swap Agreement

## Ejecutar localmente

No requiere compilación ni instalación de dependencias.

```bash
python3 -m http.server 4173
```

Luego abre `http://127.0.0.1:4173`.

## Publicar en GitHub Pages

1. Sube `index.html` a la raíz del repositorio.
2. En GitHub, abre **Settings → Pages**.
3. Selecciona **Deploy from a branch**, la rama principal y la carpeta raíz (`/`).

## Datos y seguridad

- Los borradores se guardan primero en `localStorage` del navegador.
- La sincronización opcional usa la API de GitHub y el token queda únicamente en ese navegador.
- Usa un repositorio **privado y separado** para `data/contratos.json`; los contratos pueden contener información confidencial.
- El acceso por contraseña de una web estática es solo una barrera de conveniencia, no autenticación de servidor.
- Antes de firmar, conviene que un abogado de la jurisdicción aplicable revise el contrato final.

## Paquete SoundExchange

Cuando se activa SoundExchange en un Producer Agreement, la exportación genera un ZIP que contiene:

- el Producer Agreement en PDF vectorial y numerado;
- el Letter of Direction oficial prellenado, dejando firmas y fechas de firma en blanco;
- el Repertoire Chart oficial en Excel, con hasta 14 grabaciones;
- un checklist adaptado al método de firma, documento fiscal y ruta seleccionados;
- cuando corresponde, la certificación oficial AMP para grabaciones fijadas antes del 1 de noviembre de 1995.

Las plantillas oficiales y sus guías están en `assets/soundexchange`. También se incrustan localmente en la aplicación para que la exportación funcione al abrir `index.html` directamente con `file://` y al publicarlo en GitHub Pages.

Limitaciones que la aplicación no puede completar por el usuario:

- Las firmas y fechas deben añadirse al momento real de ejecución.
- Una firma electrónica del LOD requiere el Certificate of Completion de DocuSign o equivalente.
- Debe adjuntarse el documento fiscal indicado si SoundExchange no tiene uno vigente.
- La ruta AMP exige cumplir sus requisitos, firmar, fechar y notarizar la certificación, además de aportar el contrato y la evidencia aplicable.
- Cada LOD identifica un solo beneficiario creativo. En una colaboración deben firmar todos los performers aplicables o sus LOD Signatories autorizados; SoundExchange puede aceptar un LOD firmado por todos o LODs separados.

Revisa siempre los [requisitos vigentes de SoundExchange](https://www.soundexchange.com/what-we-do/for-artists-labels-and-producers/letters-of-direction/) antes de presentar el paquete.

Las selecciones sobre samples e IA no sustituyen el clearance, licencia, consentimiento de réplica digital o rider de entrenamiento que el propio contrato exija por separado.
