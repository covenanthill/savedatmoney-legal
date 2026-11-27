# Save Dat Money — páginas legales (borrador para revisar)

Responsable facilitado: Albert Pons I Vega. Marca: Covenant Hill Architecture (sin símbolo de registro). Correo público autorizado: covenant.architecture@gmail.com.

## Revisión pendiente antes de publicar

- Para completar la identificación del prestador en España, incorporar domicilio profesional/de actividad válido y NIF en el aviso legal, conforme resulte exigible por la LSSI y normativa de contratación. NO inventar datos ni usar la dirección de GitHub/Google. No se han solicitado ni publicado aquí esos datos. Valorar con asesoría qué dirección se puede utilizar legalmente sin publicar innecesariamente el domicilio particular.
- Revisar las condiciones/contrato de tratamiento de RevenueCat, los subencargados, garantías de transferencias y plazos de conservación realmente aplicables a tu cuenta. Este borrador no acredita su cumplimiento ni sustituye su configuración. Política basada en el código de 0.28.5; la configuración externa de RevenueCat sigue pendiente de validación.
- Comprobar que la declaración de Seguridad de los datos de Google Play refleje también SDK/identificadores e historial de compras; no declarar simplemente que «no se recopilan datos» por tener las finanzas en local.
- La app contiene el servicio opcional Wallet/Pay, actualmente sin panel visible para activarlo. Se describe su procesamiento condicionado a autorización/activación explícita; revisar de nuevo si se habilita en un futuro.
- Revisar documentos antes de usarlos como condiciones de contratación definitivas. Las obligaciones concretas dependen de la situación real del titular.

## Publicación desde covenanthill

1. Crear repositorio PÚBLICO `savedatmoney-legal` en la cuenta covenanthill, separado del código privado de la app.
2. Subir el CONTENIDO de esta carpeta a la raíz de main, conservando `privacy/index.html` y `terms/index.html`. Este README puede quedarse local; no es necesario subirlo.
3. Settings → Pages → Build and deployment → Deploy from a branch → main → /(root) → Save.
4. Esperar a que finalice el despliegue y comprobar en ventana privada (sin login):
   https://covenanthill.github.io/savedatmoney-legal/privacy/
   https://covenanthill.github.io/savedatmoney-legal/terms/
5. Solo después de comprobar las páginas HTTPS, añadir en C:\Users\alber\.gradle\gradle.properties:
   premiumPrivacyUrl=https://covenanthill.github.io/savedatmoney-legal/privacy/
   premiumTermsUrl=https://covenanthill.github.io/savedatmoney-legal/terms/
6. Usar la URL de privacidad también en la ficha existente de Google Play.

No se ha publicado nada ni se han modificado propiedades de Gradle o código de la aplicación. No contiene credenciales, JSON de servicio ni la clave SDK.

Vista previa local: `python3 -m http.server 8000 --directory /ruta/savedatmoney-legal`.

## Diseño e idiomas (actualización)

Fondo negro fijo, paneles oscuros y texto blanco, marca centrada con la corona original de la app y fuente serif local. Selector ES/EN/FR/IT traduce la portada y ambos documentos. El idioma viaja en `?lang=…`; no se usan cookies ni almacenamiento local. No necesita servidor para abrirse: abrir `index.html` con doble clic. Enlaces explícitos a `index.html` evitan índices de directorio al usar file://.

Subir también `site.js`, `style.css` y la carpeta `assets` (incluye fuente y licencia), conservando la estructura. Reemplazar los archivos anteriores del repositorio. Publicar en main y GitHub Pages como antes; las URLs /privacy/ y /terms/ se mantienen. El ZIP es una entrega nueva; no se ha publicado nada automáticamente. Se conservan las tareas legales pendientes anteriores.
