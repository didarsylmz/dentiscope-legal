# Denstrument AI – Política de privacidad

Última actualización: 11 de diciembre de 2026

Denstrument AI («Denstrument», «nosotros» o «nuestro») respeta tu privacidad y se compromete a proteger tu información. Esta Política de privacidad explica cómo trata Denstrument AI la información cuando usas nuestra aplicación móvil y los servicios relacionados. Denstrument AI se llamaba antes Dentiscope AI.

## 1. Información que tratamos

Denstrument AI está diseñada para recoger el mínimo de datos personales.

No necesitas crear una cuenta para usar la aplicación.

No recogemos intencionadamente datos que permitan identificarte, como:

• Nombre completo  
• Domicilio  
• Número de teléfono  
• Documentos de identidad oficiales  
• Historiales de salud personales

La información limitada que sí se trata se describe en las secciones siguientes.

## 2. Imágenes de escaneo y procesamiento con IA

Cuando usas la función de escaneo, la foto que haces o eliges se reduce de tamaño en tu dispositivo y se envía mediante una conexión cifrada (HTTPS) a nuestro servidor, donde un modelo de IA la procesa para reconocer el instrumento dental.

• Las imágenes de escaneo no se usan para identificar a los usuarios.  
• Según los ajustes de tu dispositivo, una foto puede contener información como el lugar donde se hizo. No usamos esta información y se elimina junto con la imagen.  
• La foto se guarda en un archivo temporal en nuestro servidor para el reconocimiento y se elimina cuando termina el procesamiento. En el caso poco frecuente de un fallo del servidor, el archivo temporal se elimina cuando el servidor se reinicia. Las imágenes de escaneo no se almacenan en nuestros servidores.  
• Las imágenes de escaneo no se usan para crear conjuntos de datos ni para entrenar modelos de aprendizaje automático.  
• Una copia temporal de la foto que haces o eliges puede quedar en los archivos temporales (caché) de la app en tu teléfono hasta que se elimine la app o tu teléfono borre esos archivos.

Si algún día introducimos una función opcional que use imágenes para mejorar el servicio, solo funcionará con tu consentimiento explícito, y esta política se actualizará antes de introducirla.

## 3. Verificación de la integridad del dispositivo y de la app

Para proteger el servicio frente a abusos y copias no autorizadas o modificadas de la app, Denstrument AI usa Firebase App Check, que se basa en Google Play Integrity en Android y en Apple App Attest en iOS.

Estos servicios confirman que las solicitudes proceden de una copia auténtica de la app que funciona en un dispositivo auténtico. Tratan información técnica del dispositivo y de la app (como el tipo de dispositivo y de sistema operativo, el identificador de la app y un token de verificación). Esta información se usa solo por seguridad y no se usa para identificarte personalmente.

## 4. Registros del servidor y de la red

Cuando la app se comunica con nuestro servidor (por ejemplo, para analizar un escaneo o comprobar si hace falta actualizar la app), la aplicación de nuestro servidor no escribe tu dirección IP en sus registros; los registros del servidor solo muestran una dirección interna de la red del proveedor de alojamiento, no la tuya. Sus registros contienen solo eventos técnicos, como la hora de una solicitud, si se superó la comprobación de integridad de la app y si la solicitud tuvo éxito.

Tu dirección IP se usa solo en memoria, para limitar el número de solicitudes por dirección de red y proteger el servicio frente a abusos. La aplicación de nuestro servidor no la guarda.

**Solicitudes de contenido Premium (desde la versión 1.3.0 de la app).** Cuando una persona suscrita abre contenido Premium, la app envía a nuestro servidor el identificador anónimo de usuario de la app (consulta la sección 6) para que se pueda comprobar la suscripción. Nuestro servidor no escribe este identificador en sus registros; solo registra el tipo de contenido y si la solicitud tuvo éxito. Para aplicar el límite diario, cuenta las solicitudes en memoria con un hash unidireccional con sal del identificador, y estos recuentos se borran cada día. Si una cuenta descarga una cantidad inusualmente grande de contenido Premium, alcanza el límite diario o queda suspendida, el registro guarda solo una parte corta de ese hash, para poder detectar copias masivas.

Nuestro proveedor de alojamiento Render, y Cloudflare, cuya red transporta todo el tráfico hacia nuestro servidor, pueden tratar información técnica estándar de las solicitudes, incluidas las direcciones IP, para operar y proteger el servicio. Render indica que conserva los registros del servicio durante 7 días en nuestro plan. Cloudflare conserva sus propios registros según su propia política de privacidad.

## 5. Almacenamiento local en el dispositivo

Algunos datos de la aplicación se guardan localmente en tu dispositivo para ofrecer las funciones de la aplicación, entre ellos:

• Favoritos  
• Historial de escaneos  
• Estado de acceso Premium guardado en caché  
• Contadores diarios de uso gratuito  
• Información sobre tu racha de uso (se usa para decidir cuándo mostrar una solicitud de valoración o una invitación a Premium)  
• Progreso de estudio (tarjetas y preguntas desbloqueadas, intentos de autoevaluación, marcas de la preparación del examen oral)  
• Tu elección sobre la analítica y otras preferencias de la app  
• El contenido Premium que has abierto (desde la versión 1.3.0 de la app), guardado cifrado con una clave conservada en el almacenamiento seguro del dispositivo (Android Keystore / iOS Keychain). Se actualiza a los 7 días, se elimina a los 30 días y se borra cuando termina tu suscripción.  
• Ajustes técnicos enviados por nuestro servidor (por ejemplo, si está activada una función de protección de pantalla)

Esta información se queda en tu dispositivo y Denstrument AI no la comparte.

## 6. Compras y suscripciones Premium

Denstrument AI ofrece funciones de suscripción Premium a través de Google Play y del App Store de Apple.

Las transacciones de pago las procesan los respectivos proveedores de las plataformas. Denstrument AI no recoge ni guarda datos de tarjetas de pago.

El estado de la suscripción se gestiona a través de RevenueCat, que recibe información de compra y suscripción de las tiendas de aplicaciones junto con un identificador anónimo de usuario de la app, para que el acceso Premium pueda verificarse, restaurarse y mantenerse al día. Este identificador no incluye tu nombre ni tus datos de contacto.

Nuestro servidor también usa este identificador anónimo para comprobar tu suscripción con RevenueCat antes de enviar contenido Premium. Los escaneos no usan este identificador. Si no se puede contactar con RevenueCat durante un breve periodo, se acepta una suscripción confirmada en las 24 horas anteriores, para que una interrupción breve no corte el acceso.

**Confirmación de los Términos (desde la versión 1.3.0 de la app).** Antes de una compra, la app te pide que confirmes los Términos de uso, incluida la sección Premium. La versión de los Términos y el momento de tu confirmación se guardan como atributos de tu registro anónimo de suscripción en RevenueCat, para que podamos acreditar qué Términos se aplicaban a tu suscripción.

**Marca de agua del contenido (desde la versión 1.3.0 de la app).** El contenido Premium muestra un código corto y tenue obtenido de un hash unidireccional de tu identificador anónimo. Otras personas no pueden convertirlo de nuevo en el identificador, y solo lo usamos para encontrar el origen de contenido Premium filtrado.

## 7. Analítica e informes de fallos

Denstrument AI usa Firebase Crashlytics para detectar y corregir fallos, y Firebase Analytics para entender qué funciones se usan.

**Analítica solo con tu consentimiento.** Firebase Analytics está desactivado hasta que lo permites. La primera vez que abres la app, te pregunta si quieres compartir datos de uso. Si no lo permites, todas las funciones siguen funcionando igual. Puedes cambiar tu decisión en cualquier momento en Ajustes → Compartir datos de uso.

**Los informes de fallos** se envían siempre, porque son necesarios para que la app siga funcionando.

Estos servicios pueden recoger información técnica limitada, como:

• Modelo del dispositivo  
• Versión del sistema operativo  
• Versión de la app  
• Eventos de uso, como qué pantallas se abren, las respuestas de los cuestionarios y si el contenido Premium se cargó desde el dispositivo o desde el servidor (Analytics, solo con tu consentimiento)  
• Diagnósticos de fallos

Estos datos no incluyen tu nombre, tu dirección de correo electrónico ni tu ubicación precisa. Google puede deducir una ubicación aproximada, como tu país o tu ciudad, a partir de tu dirección IP. Esta información se usa solo para mejorar la aplicación y mantener la estabilidad del servicio.

## 8. Valoraciones y actualizaciones de la app

• Las solicitudes de valoración se muestran con el diálogo de valoración nativo de Apple o Google. Cualquier valoración o reseña que envíes la gestiona la tienda de aplicaciones correspondiente.  
• Al iniciarse, la app puede comprobar con nuestro servidor si tu versión de la app sigue siendo compatible. En esta comprobación no se envía información personal.

## 9. Proveedores de servicios

Usamos los siguientes proveedores de servicios para operar Denstrument AI. Cada uno trata la información solo en la medida necesaria para prestar su servicio y según su propia política de privacidad:

• Google (Firebase Analytics, Firebase Crashlytics, Firebase App Check, Google Play y Gmail para los correos de soporte)  
• Apple (App Store, App Attest)  
• RevenueCat (gestión de suscripciones)  
• Render (alojamiento de nuestro servidor de reconocimiento y de contenido Premium) y Cloudflare (proveedor de red de Render; todo el tráfico hacia nuestro servidor, incluidas las fotos de escaneo, las direcciones IP y el identificador anónimo de las solicitudes Premium, pasa por la red de Cloudflare)  
• GitHub (alojamiento de las páginas web donde se publican estos documentos legales; direcciones IP de los visitantes)

Estos proveedores pueden tratar información en países distintos del tuyo.

Usuarios en Turquía: hay un aviso de privacidad en turco según la Ley n.º 6698 de Protección de Datos Personales (KVKK) en [KVKK Aydınlatma Metni](kvkk-aydinlatma.html).

## 10. Usuarios del Espacio Económico Europeo y del Reino Unido (RGPD)

Si te encuentras en el Espacio Económico Europeo (EEE) o en el Reino Unido, el Reglamento General de Protección de Datos (RGPD) o el RGPD del Reino Unido te reconoce los derechos que se indican a continuación. Esta sección completa el resto de esta política.

**Responsable del tratamiento.** El responsable del tratamiento de tus datos personales es Didar Söylemezo, la persona que desarrolla Denstrument AI (persona física establecida en Turquía). Contacto: denstrumentai@gmail.com.

**Bases jurídicas.** Tratamos datos personales con estas bases jurídicas:

• Para ofrecer la función de escaneo, tu suscripción y el contenido Premium: la ejecución de un contrato contigo (artículo 6, apartado 1, letra b), del RGPD).  
• Para proteger el servicio frente a abusos y copias modificadas de la app (App Check, límites de solicitudes), para detectar copias masivas o filtraciones de contenido Premium (desde la versión 1.3.0 de la app: límite diario, registros con hash, marca de agua), para guardar constancia de qué Términos aceptaste (desde la versión 1.3.0 de la app) y para encontrar y corregir fallos (Crashlytics): nuestro interés legítimo en ofrecer un servicio seguro y que funcione y en proteger nuestro contenido (artículo 6, apartado 1, letra f), del RGPD). Mantenemos este tratamiento limitado y no lo usamos para identificarte.  
• Analítica de uso (Firebase Analytics): tu consentimiento (artículo 6, apartado 1, letra a), del RGPD), que puedes retirar en cualquier momento en Ajustes → Compartir datos de uso. La retirada del consentimiento no afecta al tratamiento realizado antes.  
• Para responder a tus solicitudes de soporte: nuestro interés legítimo en ayudarte, o medidas que solicitas antes de un contrato (artículo 6, apartado 1, letras b) y f), del RGPD).

**Tus derechos.** Tienes derecho a:

• Acceder a los datos personales que tenemos sobre ti  
• Rectificar los datos inexactos  
• Suprimir tus datos  
• Limitar el tratamiento  
• Recibir tus datos en un formato portable  
• Oponerte al tratamiento basado en nuestros intereses legítimos  
• Retirar tu consentimiento en cualquier momento, cuando el tratamiento se base en el consentimiento  
• Presentar una reclamación ante la autoridad de protección de datos del país donde vives o trabajas, o donde creas que se ha producido una infracción (por ejemplo, en España, la Agencia Española de Protección de Datos)

Para ejercer estos derechos, escribe a denstrumentai@gmail.com. Te responderemos en el plazo de un mes. Como la app no usa cuentas y no sabemos quién eres, podemos pedirte información que nos ayude a encontrar los datos vinculados a ti (por ejemplo, detalles de tu compra). Gran parte de tus datos se guarda solo en tu dispositivo; puedes eliminarlos borrando la app o sus datos.

**Transferencias fuera del EEE y del Reino Unido.** Nuestros proveedores de servicios (sección 9) y nuestro servidor pueden tratar datos en Estados Unidos y en otros países fuera del EEE y del Reino Unido. Cuando es necesario, estas transferencias se basan en las garantías que ofrece cada proveedor, como el Marco de Privacidad de Datos UE-EE. UU. o las Cláusulas Contractuales Tipo de la Comisión Europea.

**Decisiones automatizadas.** No tomamos decisiones basadas únicamente en el tratamiento automatizado que produzcan efectos jurídicos sobre ti o te afecten significativamente de modo similar. Los resultados del escaneo son predicciones educativas. El límite diario de Premium es un límite técnico que se reinicia cada día; cualquier suspensión del acceso Premium según los Términos de uso la decide una persona y puede revisarse si nos escribes.

## 11. Aviso sobre el uso educativo

Denstrument AI está pensada solo con fines educativos, informativos y de referencia.

La aplicación no ofrece diagnósticos médicos, recomendaciones de tratamiento ni servicios de toma de decisiones clínicas profesionales.

Las predicciones generadas por la IA pueden ser a veces inexactas.

Denstrument AI no garantiza la exactitud, la integridad ni la fiabilidad de las predicciones generadas por la IA ni del contenido educativo.

No debes basarte solo en los resultados de la aplicación para tomar decisiones clínicas o profesionales.

## 12. Limitación de responsabilidad

En la máxima medida permitida por la ley aplicable, Denstrument AI no será responsable de ninguna decisión clínica, educativa, profesional, económica o de otro tipo tomada a partir de la información que ofrece la aplicación.

El uso de la aplicación queda a criterio y bajo la responsabilidad de quien la usa.

## 13. Seguridad de los datos

Aplicamos medidas técnicas y organizativas razonables para ayudar a proteger la información que trata la aplicación, como conexiones cifradas y la verificación de la integridad del dispositivo y de la app.

Sin embargo, no se puede garantizar la seguridad total de ningún método de transmisión electrónica, almacenamiento o comunicación por internet.

## 14. Privacidad de los menores

Denstrument AI no está dirigida específicamente a menores de 13 años.

Si crees que un niño o una niña ha facilitado información personal a través de la aplicación, escríbenos para que podamos tomar las medidas adecuadas.

## 15. Conservación de los datos

Denstrument AI está diseñada para conservar el mínimo de datos.

• Las imágenes de escaneo enviadas para el reconocimiento con IA se eliminan de nuestro servidor cuando termina el procesamiento. En el caso poco frecuente de un fallo del servidor, el archivo temporal se elimina cuando el servidor se reinicia. Una copia temporal en tu teléfono se elimina cuando se borra la app o tu teléfono borra sus archivos temporales.  
• Los registros del servidor en Render se conservan 7 días, el plazo publicado por Render para nuestro plan (consulta la sección 4). Los recuentos diarios de solicitudes Premium se guardan en memoria y se borran cada día.  
• El contenido Premium guardado en tu dispositivo se elimina como máximo a los 30 días, o cuando termina tu suscripción.  
• Desde la versión 1.3.0 de la app, tu confirmación de los Términos se conserva con tu registro anónimo de suscripción en RevenueCat mientras exista ese registro.  
• El historial de escaneos, los favoritos, el estado Premium guardado en caché, los contadores de uso y las preferencias de la aplicación se guardan localmente en tu dispositivo.  
• Analítica (solo con tu consentimiento): los datos de eventos se conservan 2 meses, y los datos a nivel de usuario, 2 meses desde tu última actividad (nuestro ajuste de Analytics).  
• Informes de fallos: Google indica que Crashlytics conserva los datos de fallos durante 90 días antes de empezar a eliminarlos.  
• Los correos de soporte se conservan 2 años después de resolver tu solicitud y se eliminan en una limpieza que hacemos cada enero.  
• Los registros de compras y suscripciones en las tiendas de aplicaciones y en RevenueCat, y los registros de red propios de Cloudflare, se conservan según la política de privacidad publicada por cada proveedor.

## 16. Eliminación de datos

Como Denstrument AI no exige crear una cuenta, conservamos muy pocos datos personales.

• Los datos guardados localmente en tu dispositivo se eliminan cuando borras la app o sus datos.  
• Puedes solicitar la eliminación de cualquier información personal vinculada a comunicaciones enviadas a Denstrument AI (como correos de soporte) escribiendo al correo electrónico indicado más abajo.

Revisaremos y atenderemos las solicitudes de eliminación legítimas en un plazo razonable y conforme a la ley aplicable.

Las imágenes de escaneo no se almacenan en nuestros servidores (consulta la sección 15). Por tanto, no hace falta ninguna solicitud de eliminación para las imágenes de escaneo.

## 17. Cambios en esta política

Podemos actualizar esta Política de privacidad de vez en cuando.

Las versiones actualizadas se reflejarán en la fecha de «Última actualización» que aparece al principio de este documento.

Si hacemos cambios importantes, también te avisaremos en la app antes de que entren en vigor.

## 18. Contacto

Si tienes preguntas sobre esta Política de privacidad o sobre Denstrument AI, puedes escribir a:

Soporte de Denstrument AI  
denstrumentai@gmail.com
