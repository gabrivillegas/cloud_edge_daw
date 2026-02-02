# Tarea (c+d+e) · Edge, Fog, Mist y Cloud (DAW 1º)

## 🅲 Tarea C — Edge Computing y relación con Cloud

**Definición (3–5 líneas):**  
Edge Computing es un modelo de computación distribuida donde el procesamiento de datos se realiza más cerca del lugar donde estos se generan, es decir, en el "borde" de la red, cerca de dispositivos como sensores o cámaras. Esto reduce la latencia y mejora la eficiencia, especialmente en aplicaciones en tiempo real o en entornos con restricciones de ancho de banda.

**Relación Edge ↔ Cloud (5–8 líneas):**  
Edge Computing y Cloud Computing son complementarios en una arquitectura distribuida. Mientras que el Edge se enfoca en procesar los datos cerca del origen, reduciendo la latencia y la carga en la red, la Cloud ofrece una infraestructura centralizada y escalable para almacenar grandes volúmenes de datos y realizar análisis complejos. Los datos que se procesan en el Edge pueden ser enviados a la Cloud para un procesamiento más intensivo o para almacenamiento a largo plazo. Juntos permiten un equilibrio entre velocidad y capacidad de procesamiento.

**Ejemplo real:**  
Un ejemplo real de Edge Computing es el uso de cámaras de seguridad inteligentes que procesan las imágenes localmente en el dispositivo para detectar intrusos y solo envían alertas y fragmentos de video relevantes a la nube, donde se almacena y se analiza en profundidad.

**Fuentes oficiales (mín. 2):**
- [IBM Cloud: Edge Computing](https://www.ibm.com/cloud/learn/edge-computing)
- [Microsoft Azure: What is Edge Computing?](https://azure.microsoft.com/en-us/overview/what-is-edge-computing/)

---

## 🅳 Tarea D — Fog vs Mist (niveles y zonas de aplicación)

**Definición Fog**
Zonas de aplicación (qué hace cada capa):

Mist → Procesa datos en el dispositivo más cercano al usuario, realiza análisis de bajo nivel (por ejemplo, sensores de temperatura, cámaras de baja resolución).

Edge → Procesa datos más complejos cerca de la fuente, pero no en el dispositivo directamente (por ejemplo, gateways o servidores locales que filtran o analizan datos de sensores).

Fog → Actúa como intermediario entre Edge y Cloud, realiza tareas de análisis y almacenamiento de datos a nivel local o en puntos intermedios de la red.

Cloud → Proporciona almacenamiento masivo, análisis de datos a gran escala y soporte para aplicaciones y servicios de alto nivel, accesibles desde cualquier parte del mundo.

🅴 Tarea E — Ventajas de la Cloud en sistemas conectados

Ventaja: Escalabilidad
Explicación: La nube permite a las empresas escalar sus infraestructuras de TI de manera flexible, adaptándose rápidamente a las necesidades crecientes de almacenamiento o procesamiento sin tener que invertir en hardware físico.
Ejemplo: Una plataforma de streaming puede aumentar su capacidad de almacenamiento y procesamiento de videos de forma automática según el número de usuarios activos.

Ventaja: Accesibilidad global
Explicación: Los servicios en la nube pueden ser accesados desde cualquier parte del mundo, siempre que haya conexión a internet, lo que permite un trabajo remoto eficiente y colaboración en tiempo real.
Ejemplo: Equipos de desarrollo en diferentes países pueden acceder a servidores en la nube para colaborar en proyectos sin restricciones geográficas.

Ventaja: Seguridad y respaldo
Explicación: Los proveedores de la nube implementan medidas de seguridad avanzadas, como cifrado de datos y copias de seguridad automáticas, lo que reduce el riesgo de pérdida de datos y garantiza la integridad de la información.
Ejemplo: Un sistema bancario en la nube realiza copias de seguridad de todas las transacciones en tiempo real, asegurando la disponibilidad de los datos incluso en caso de fallos en los sistemas locales.

Ventaja: Reducción de costos
Explicación: Al utilizar servicios en la nube, las empresas eliminan la necesidad de invertir en infraestructura física costosa, además de reducir los gastos operativos de mantenimiento y actualizaciones de hardware.
Ejemplo: Una pequeña empresa de software puede utilizar servicios de almacenamiento y computación en la nube en lugar de adquirir servidores costosos y contratar personal de TI para su mantenimiento.

Ventaja: Actualización automática
Explicación: Los proveedores de la nube gestionan las actualizaciones de software y hardware de forma centralizada, lo que garantiza que todos los sistemas estén siempre actualizados con las últimas mejoras y parches de seguridad.
Ejemplo: Los usuarios de plataformas en la nube como Google Drive o Microsoft Office 365 no necesitan preocuparse por actualizar sus aplicaciones, ya que los cambios se implementan automáticamente.

Fuente oficial (mín. 1):

Microsoft Azure: Benefits of Cloud Computing

[📚 Fuentes (enlaces oficiales)

https://www.ibm.com/cloud/learn/edge-computing

https://azure.microsoft.com/overview/what-is-edge-computing/

https://azure.microsoft.com/overview/what-is-cloud-computing/)

