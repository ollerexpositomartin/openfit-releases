# Política de privacidad de OpenFit

**Última actualización:** 24 de diciembre de 2026  
**Responsable del tratamiento:** Martin Oller Exposito
**Contacto de privacidad:** martinoller006@gmail.com
**URL del servicio/servidor OpenFit:** https://openfit.duckdns.org. Esta es la instancia autohospedada por Martin Oller Exposito en su VPS de Contabo. Otros usuarios no tienen que usar esta instancia; pueden configurar otra instancia autohospedada.


## Datos que puede tratar la aplicación

Según las funciones que utilices, OpenFit puede tratar:

- Datos de cuenta, como correo electrónico, nombre visible y datos de autenticación.
- Datos que introduces sobre entrenamientos, rutinas, comidas, objetivos y progreso.
- Datos de perfil que aportas, como año de nacimiento, altura o sexo, si usas funciones que los solicitan.
- Datos de salud y actividad que autorizas a importar desde Health Connect o a sincronizar desde WHOOP, como actividad, sueño y métricas biométricas.
- Mensajes y contenido que envías al Coach de IA, y los datos contextuales que aceptas incluir en sus consultas.
- Datos técnicos y registros del servidor que se generen para operar y proteger la instancia. En esta instancia, los registros técnicos incluyen logs de Docker rotados por tamaño (hasta 3 archivos de 10 MB por contenedor), métricas de Prometheus conservadas 15 días y eventos de GlitchTip conservados hasta 90 días.

## Dónde se procesan los datos

OpenFit sincroniza datos con el servidor configurado en la aplicación. La instancia descrita en esta política, https://openfit.duckdns.org, está autohospedada por Martin Oller Exposito en un VPS de Contabo. Otros usuarios pueden elegir y configurar su propio servidor; no tienen que usar esta instancia. Los datos de Health Connect se leen solo con los permisos que concedas; la aplicación puede sincronizarlos con el servidor configurado cuando activas esa función. WHOOP puede conectarse directamente por Bluetooth y la sincronización con el servidor depende de las funciones activadas.

## Coach de IA y otros proveedores

El Coach de IA es opcional. Si lo activas y lo utilizas, tu mensaje y el contexto que la función adjunte se envían al proveedor configurado por el usuario. OpenFit admite OpenRouter, OpenAI y Anthropic; cada cuenta puede configurar proveedor, modelo y, si procede, URL base y clave propias. En la instancia descrita, la configuración es individual por cuenta y puede cambiar. El servidor guarda los mensajes de las conversaciones del Coach en su base de datos hasta que se eliminen conforme a las funciones disponibles o mediante actuación del administrador. El proveedor externo procesa las consultas conforme a sus propias condiciones; OpenFit no controla ni fija sus plazos de conservación. Consulta las condiciones del proveedor que selecciones antes de usarlo. No se envían consultas al proveedor cuando no se usa el Coach.

## Finalidades

Usamos estos datos para crear y proteger tu cuenta, sincronizar rutinas y registros, mostrar tendencias, calcular métricas y ofrecer las funciones que solicitas. La importación de datos de salud y el Coach son opcionales y requieren que actives o autorices sus funciones.

## Anuncios y venta de datos

OpenFit no muestra anuncios. No se venden datos personales. Los datos del Coach pueden comunicarse al proveedor de IA que el usuario configure, tal como se explica arriba; esta comunicación permite prestar esa función y no se describe como publicidad.

## Conservación, seguridad y eliminación

El plazo de conservación depende de quien aloja y administra cada instancia autohospedada. En la instancia descrita, al solicitar la eliminación de cuenta se borran inmediatamente la cuenta y sus datos vinculados de la base activa, se revocan sus sesiones y tokens y se eliminan los datos locales de esa cuenta en el dispositivo. Los datos de otras cuentas y los datos guardados por separado en otras apps (por ejemplo, Health Connect) no se borran. Las sesiones caducan a los 30 días y las invitaciones a los 7 días; estos vencimientos no eliminan por sí mismos cuentas ni datos.

La app ofrece eliminación desde Ajustes → Cuenta y sincronización → Eliminar cuenta y datos; también se puede solicitar sin la app en https://openfit.duckdns.org/account/delete. Se verifica la identidad con contraseña y confirmación. La página web permite enviar una solicitud con correo y contraseña. La app y la página indican si quedan copias pendientes. Las copias locales del servidor se limpian durante la eliminación; si una copia no se puede limpiar, el servidor reintenta al arrancar y cada 24 horas. Las copias automáticas anteriores a migraciones caducan en un máximo de 30 días. Las copias externas al VPS (por ejemplo, snapshots o volúmenes antiguos) no son accesibles al servidor. Si se restaura una copia anterior, el registro de bajas vuelve a eliminar la cuenta. El operador debe gestionar esas copias externas; se recomienda eliminarlas en un máximo de 30 días.

El registro de bajas conserva solo el identificador interno y la fecha, no el correo, mientras puedan existir copias anteriores. Los logs Docker se rotan por tamaño (hasta 3 archivos de 10 MB por contenedor), sin plazo fijo en días. Prometheus conserva métricas agregadas durante 15 días y GlitchTip conserva eventos hasta 90 días. No hay copias de seguridad programadas configuradas en la instancia revisada. Revocar permisos de Health Connect detiene nuevas lecturas, pero no elimina por sí solo datos ya sincronizados.

## Menores

OpenFit está dirigida a todos los públicos, incluidos menores. El registro se realiza mediante invitación; la aplicación y el servidor no verifican la edad ni recogen consentimiento parental. Las personas menores deben contar con supervisión y consentimiento de su madre, padre o tutor cuando lo exija la legislación aplicable. La persona responsable puede contactar con Martin Oller Exposito en el correo indicado para consultas o solicitudes relativas a datos de menores.

## Tus derechos y contacto

Para consultas o solicitudes sobre los datos de la instancia indicada, contacta con Martin Oller Exposito en martinoller006@gmail.com. Puedes solicitar información sobre el tratamiento y ejercer los derechos que te reconozca la normativa aplicable, incluida la supresión cuando corresponda. También puedes iniciar la eliminación de cuenta desde la app o en https://openfit.duckdns.org/account/delete. La autoridad de protección de datos competente dependerá de la residencia de la persona y de la normativa aplicable.

## Cambios

Podremos actualizar esta política. Publicaremos la fecha de la última actualización y avisaremos de cambios importantes cuando corresponda.
