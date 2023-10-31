Welcome to the Hacking-tico wiki!

# Índice de contenidos 

1 Introducción al Hacking Ético
* ¿Por qué necesitamos pruebas de penetración?
* Metodologías de Pruebas de Penetración
* Construye tu propio laboratorio

2 Planificación y alcance de una evaluación de un Pentesting
* 2.1 Comparación y contraste de conceptos de gobernanza, riesgo y cumplimiento
   * Descripción general
   * Consideraciones de cumplimiento normativo
   * Restricciones locales
   * Conceptos legales
   * Contratos
   * Laboratorio: Requisitos de cumplimiento y restricciones locales
* 2.2 Explicar la importancia del alcance y los requisitos organízanosles o del cliente
* 2.3 Demostrar una mentalidad de hacking ético , profesionalidad e Integridad


# 1 Introducción al Hacking Ético
## ¿Por qué necesitamos pruebas de penetración?
Como responsable de la seguridad y la defensa de una red o un sistema, uno quiere encontrar cualquier posible vía de ataque antes de que lo hagan los malos. Durante años hemos desarrollado e implementado muchas técnicas defensivas diferentes (por ejemplo, antivirus, cortafuegos, sistemas de prevención de intrusiones [IPS], antimalware). Hemos desplegado la defensa en profundidad como método para proteger y defender nuestras redes. Pero, 

 ¿cómo sabemos si esas defensas funcionan realmente y si son suficientes para mantener alejados a los malos?¿Hasta qué punto son valiosos los datos que protegemos y estamos protegiendo lo correcto? 

Estas son algunas de las preguntas a las que debería responder una prueba de penetración. Si construyes una valla alrededor de tu jardín con la intención de evitar que tu perro salga, tal vez sólo necesite tener 1,2 metros de altura. Sin embargo, si lo que le preocupa no es que salga el perro, sino que entre un intruso, entonces necesitará una valla diferente, que deberá ser mucho más alta que 1,20 m. Dependiendo de lo que esté protegiendo, puede que también quiera alambre de espino en la parte superior de la valla para disuadir aún más a los malos. 

Cuando se trata de la seguridad de la información, tenemos que hacer el mismo tipo de evaluaciones en nuestras redes y sistemas. Tenemos que determinar qué es lo que estamos protegiendo y si nuestras defensas pueden resistir las amenazas que se les imponen. 

Aquí es donde entran en juego las pruebas de penetración. La simple implantación de un cortafuegos, un IPS, un antimalware, una VPN, un cortafuegos de aplicaciones web (WAF) y otras defensas de seguridad modernas no es suficiente. También hay que comprobar su validez. Y debe hacerlo con regularidad. Como sabes, las redes y los sistemas cambian constantemente. Esto significa que la superficie de ataque también puede cambiar, y cuando lo hace, es necesario considerar la reevaluación de la postura de seguridad por medio de una prueba de penetración.

##  Metodologías de Pruebas de Penetración

¿Por qué necesitamos seguir una metodología para las pruebas de penetración? Por ejemplo, cuando se realiza una prueba de penetración para un cliente, debe demostrar que los métodos que planea utilizar para las pruebas son probados y verdaderos. Al utilizar una metodología conocida, puede proporcionar documentación de un procedimiento especializado que ha sido utilizado por muchas personas.


No existe una metodología única que se adapte a los requisitos de cada proyecto; sin embargo, es importante basar su práctica en normas y metodologías desarrolladas por organizaciones de seguridad y expertos reconocidos.



* MITRE ATT&CK

El marco MITRE ATT&CK (https://attack.mitre.org) es un recurso increíble para conocer las tácticas, técnicas y procedimientos (TTP) de un adversario. Tanto los profesionales de la seguridad ofensiva (probadores de penetración, equipos rojos, cazadores de bugs, etc.) como los equipos de respuesta a incidentes y de caza de amenazas utilizan hoy en día el marco ATT&CK de MITRE. El marco ATT&CK de MITRE es una colección de diferentes matrices de tácticas, técnicas y subtécnicas. Estas matrices, entre las que se incluyen la matriz ATT&CK para empresas, redes, nubes, ICS y móviles, enumeran las tácticas y técnicas que utilizan los adversarios cuando se preparan para un ataque, incluida la recopilación de información (inteligencia de fuentes abiertas [OSINT], identificación de puntos débiles técnicos y humanos, etc.), así como diferentes técnicas de explotación y postexplotación. 

* OWASP WSTG

La Guía de Pruebas de Seguridad Web OWASP (WSTG) es una guía completa centrada en las pruebas de aplicaciones web. Es una compilación de muchos años de trabajo de los miembros de OWASP. OWASP WSTG cubre las fases de alto nivel de las pruebas de seguridad de aplicaciones web y profundiza en los métodos de prueba utilizados. Por ejemplo, llega a proporcionar vectores de ataque para probar ataques de secuencia de comandos en sitios cruzados (XSS), ataques de entidad externa XML (XXE), falsificación de solicitud en sitios cruzados (CSRF) y ataques de inyección SQL; así como la forma de prevenir y mitigar estos ataques. Aprenderá más sobre estos ataques en el Módulo 6, "Explotación de vulnerabilidades basadas en aplicaciones". Desde la perspectiva de las pruebas de seguridad de aplicaciones web, OWASP WSTG es la guía más detallada y completa disponible. Puedes encontrar la OWASP WSTG e información de proyectos relacionados en https://owasp.org/www-project-web-security-testing-guide/.

* NIST SP 800-115

La Publicación Especial (SP) 800-115 es un documento creado por el Instituto Nacional de Normas y Tecnología (NIST), que forma parte del Departamento de Comercio de Estados Unidos. NIST SP 800-115 proporciona a las organizaciones directrices sobre la planificación y realización de pruebas de seguridad de la información. Sustituye al documento normativo anterior, SP 800-42. SP 800-115 se considera un estándar de la industria para la orientación de pruebas de penetración y se cita en muchas otras normas y documentos de la industria. Puede acceder a NIST SP 800-115 en https://csrc.nist.gov/publications/detail/sp/800-115/final.

* OSSTMM

El Open Source Security Testing Methodology Manual (OSSTMM), desarrollado por Pete Herzog, existe desde hace mucho tiempo. Distribuido por el Instituto de Seguridad y Metodologías Abiertas (ISECOM), el OSSTMM es un documento que establece pruebas de seguridad repetibles y coherentes (https://www.isecom.org). Actualmente se encuentra en la versión 3, y la versión 4 está en estado de borrador. El OSSTMM tiene las siguientes secciones clave:

     * Métricas de seguridad operativa
     * Análisis de confianza
     * Flujo de trabajo
     * Pruebas de seguridad humana
     * Pruebas de seguridad física
     * Pruebas de seguridad inalámbrica
     * Pruebas de seguridad de las telecomunicaciones
     * Pruebas de seguridad de redes de datos
     * Cumplimiento de la normativa
     * Informes con el Informe de Auditoría de Pruebas de Seguridad (STAR)



* PTES

El Estándar de Ejecución de Pruebas de Penetración (PTES) (http://www.pentest-standard.org) proporciona información sobre tipos de ataques y métodos, así como sobre las últimas herramientas disponibles para llevar a cabo los métodos de prueba descritos. PTES incluye siete fases distintas:

      * Interacciones previas
      * Recopilación de información
      * Modelado de amenazas
      * Análisis de vulnerabilidad
      * Explotación
      * Después de la explotación
      * Elaboración de informes


* ISSAF

El Marco de Evaluación de la Seguridad de los Sistemas de Información (ISSAF) es otra metodología de pruebas de penetración similar a las demás de esta lista, con algunas fases adicionales. ISSAF cubre las siguientes fases:

      * Recopilación de información
      * Mapeo de la red
      * Identificación de vulnerabilidades
      * Penetración
      * Obtención de acceso y escalada de privilegios
      * Enumeración adicional
      * Comprometer usuarios/sitios remotos
      * Mantener el acceso
      * Cubrir las huellas

## Construye tu propio laboratorio

Cuando se prueba un dispositivo específico o una solución que sólo está en un entorno de laboratorio, hay menos preocupación por romper cosas. Con este tipo de pruebas, normalmente se utiliza una red cerrada que se puede revertir fácilmente si es necesario.

Hay muchas distribuciones diferentes de Linux que incluyen herramientas y recursos de pruebas de penetración, como Kali Linux (kali.org), Parrot OS (parrotsec.org) y BlackArch (blackarch.org). Estas distribuciones de Linux te proporcionan un entorno muy conveniente para empezar a aprender sobre las diferentes herramientas y metodologías de seguridad utilizadas en las pruebas de penetración. Puedes desplegar un laboratorio básico de pruebas de penetración utilizando sólo un par de máquinas virtuales en entornos de virtualización como Virtual Box (virtualbox.org) o VMware Workstation/Fusion (vmware.com).


SUGERENCIA Puede iniciar un laboratorio de aprendizaje básico con una sola máquina virtual. Por ejemplo, Omar Santos creó un entorno de aprendizaje gratuito llamado WebSploit Labs que puede implementar en una sola máquina virtual. Incluye numerosos recursos de ciberseguridad, herramientas y varias aplicaciones intencionadamente vulnerables que se ejecutan en contenedores Docker. WebSploit Labs incluye más de 450 ejercicios diferentes que puedes completar para practicar tus habilidades en un entorno seguro. Puedes obtener más información sobre WebSploit Labs en websploit.org. La máquina virtual que se descarga en el laboratorio más adelante en este tema es una versión personalizada del entorno de laboratorio de Omar Santos.

[1.3 Lab - Deploy a Pre-Built Kali Linux Virtual Machine (VM).odt](https://github.com/amgomar/Hacking-tico/files/13208159/1.3.Lab.-.Deploy.a.Pre-Built.Kali.Linux.Virtual.Machine.VM.odt)

[1.3 Lab - Investigate Kali Linux.odt](https://github.com/amgomar/Hacking-tico/files/13208155/1.3.Lab.-.Investigate.Kali.Linux.odt)

***



# 2 Planificación y alcance de una evaluación de un Pentesting

Muchas cosas pueden salir mal si no analizamos y planificamos adecuadamente nuestro compromiso con las pruebas de penetración. En particular, debemos conocer las leyes locales y los conceptos legales relacionados con las pruebas de penetración.

## 2.1 Comparación y contraste de conceptos de gobernanza, riesgo y cumplimiento

```
Indicice Comparación y contraste de conceptos de gobernanza, riesgo y * cumplimiento
* Descripción general
* Consideraciones de cumplimiento normativo
* Restricciones locales
* Conceptos legales
* Contratos
* Laboratorio: Requisitos de cumplimiento y restricciones locales
```


* Descripción general 
```
Una de las fases más importantes (si no la más importante) de cualquier compromiso de prueba de penetración es la fase de planificación y preparación
Durante esta fase, usted claramente define su alcance. Si no calcula el alcance correctamente, definitivamente tendrá problemas con su cliente (si trabaja como consultor) o con su jefe (si es parte de un equipo rojo corporativo), e incluso podría encontrar problemas legales.
```

* Consideraciones de cumplimiento normativo
```
Conocer las distintas regulaciones normativas usted como Pentester se nos contrata para verificar y auditar la postura de seguridad de la organización y para asegurarse de que la organización cumpla con regulaciones específicas, como las siguientes. Seleccione cada regulación para más información.
* PCI DSS -->  La regulación del Estándar de seguridad de datos de la industria de tarjetas de pago (PCI DSS) tiene como objetivo proteger el procesamiento de pagos con tarjeta de crédito y otros tipos de pagos digitales. Se puede acceder a las especificaciones, documentación y recursos de PCI DSS en https://www.pcisecuritystandards.org/ .
* HIPAA --> La intención original de la regulación de la Ley de Responsabilidad y Portabilidad del Seguro Médico de 1996 (HIPAA) era simplificar y estandarizar los procesos administrativos de atención médica. https://www.cdc.gov/phlp/publications/topic/hipaa.html .
* FedRAMP - El gobierno federal de EE. UU. utiliza el estándar del Programa Federal de Gestión de Autorizaciones y Riesgos (FedRAMP) para autorizar el uso de ofertas de servicios en la nube. Puede obtener información sobre FedRAMP en https://www.fedramp.gov/ .
* GDPR  Reglamento General de Protección de Datos 
incluye reglas estrictas sobre el procesamiento de datos y la privacidad. Uno de los principales objetivos del RGPD es fortalecer y unificar la protección de datos para las personas dentro de la Unión Europea (UE),
https://gdpr-info.eu/ .
```

![image](https://github.com/amgomar/Hacking-tico/assets/108897474/2c727f9b-f687-40ff-81e2-a13cafdb33f7)


* Restricciones locales
```
- Las leyes sobre pruebas de penetración varían de un país a otro
-  Siempre debes tener documentación clara de tu cliente indicando que tienes permiso para realizar las pruebas. 
-  algunas de estas limitaciones y consideraciones pueden tener un impacto directo en su contrato y declaración de trabajo (SOW).

* Resumen de reglamentos




* Conceptos legales
* Contratos

## Explicar la importancia del alcance y los requisitos organízanosles o del cliente
## Demostrar una mentalidad de hacking ético , profesionalidad e Integridad

