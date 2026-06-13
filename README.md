# Cisco NetAcad: Administración de Amenazas Cibernéticas
## Laboratorios de Gobernanza, Políticas y Procedimientos de Ciberseguridad

Este repositorio contiene mi análisis de riesgos, priorización de vulnerabilidades y propuestas de gobernanza desarrollados durante los laboratorios prácticos de **Cisco Networking Academy**. El objetivo principal es demostrar la capacidad de evaluar la postura de seguridad de una organización médica ficticia (**ACME Healthcare**) y proponer marcos normativos alineados con las mejores prácticas de la industria (SANS, ISO 27001, NIST).

---

## 📑 Caso de Estudio: ACME Healthcare
ACME Healthcare es una organización de servicios de salud que administra más de 25 centros médicos. Tras sufrir múltiples violaciones de datos en los últimos cinco años con un alto impacto financiero y reputacional, el equipo de liderazgo contrató a un CISO. Como parte de la estrategia de defensa, se ejecutó una auditoría técnica externa que reveló 15 hallazgos críticos.

A continuación, se documenta la priorización de vulnerabilidades y las políticas recomendadas para mitigar las amenazas estructurales y los riesgos asociados al factor humano.

---

## 🛠️ Lab 1.1.6: Clasificación y Priorización de Vulnerabilidades Críticas

En esta fase, analicé el informe de auditoría técnica y seleccioné los 5 hallazgos de infraestructura y configuración que representan el mayor riesgo de compromiso técnico inmediato (como intrusiones de red o ataques de ransomware).

### Tabla de Clasificación de Vulnerabilidades (Infraestructura)

| # | Vulnerabilidad Identificada | Política Recomendada | Justificación Técnica |
| :-: | :--- | :--- | :--- |
| **1** | **Hallazgo 4:** El 40% de todas las contraseñas de la organización auditadas se descifraron en 6 horas. | Política de Contraseñas Fuertes y Autenticación (*Password Policy*) | La debilidad en las credenciales facilita ataques de fuerza bruta y compromete cuentas de usuarios legítimos. Es crítico exigir una longitud mínima de 14 caracteres, complejidad y la implementación obligatoria de MFA (Autenticación de Múltiples Factores). |
| **2** | **Hallazgo 6:** Los archivos confidenciales se encontraron sin cifrar en los dispositivos de los usuarios. | Política de Cifrado de Datos y Protección de Endpoints (*Data Encryption Policy*) | Al ser una entidad de salud, la información médica (PHI) es altamente sensible. Almacenar datos sin cifrar aumenta el riesgo de una fuga masiva en caso de robo o pérdida física de equipos, violando regulaciones legales de protección de datos. |
| **3** | **Hallazgo 7:** Varios puntos de acceso inalámbrico utilizaron WEP para el cifrado y la autenticación. | Política de Seguridad de Redes Inalámbricas (*Wireless Security Policy*) | El protocolo WEP está obsoleto y es totalmente inseguro, lo que permite a un atacante cercano interceptar y descifrar el tráfico de la red interna en pocos minutos. Se debe prohibir su uso y migrar inmediatamente a WPA2-Enterprise o WPA3. |
| **4** | **Hallazgo 11:** Los dispositivos quedaban desatendidos y los empleados fallaban en cerrar sesión en la red y los sistemas. | Política de Pantalla Bloqueada y Escritorio Limpio (*Clean Desk and Screen Lock Policy*) | Dejar sesiones activas expone los sistemas a accesos físicos no autorizados por parte de terceros o personal malicioso. La política debe automatizar el bloqueo de pantalla por inactividad tras un periodo máximo de 5 minutos. |
| **5** | **Hallazgo 14:** Los servidores de la empresa no se actualizaron con los últimos parches. | Política de Gestión de Parches y Vulnerabilidades (*Patch Management Policy*) | Los servidores desactualizados contienen vulnerabilidades conocidas (CVEs) que los ciberdelincuentes explotan para desplegar malware, ransomware o tomar el control total de la red. Requiere un ciclo obligatorio de pruebas e instalación de parches. |

---

## 👥 Lab 1.1.7: Principios Rectores para los Recursos Humanos y Gestión de Accesos

En esta sección, el enfoque se desplaza hacia la seguridad del personal, el control de identidades y la gobernanza de las cuentas de usuario, mitigando los riesgos provenientes del factor humano y las deficiencias administrativas.

### Tabla de Clasificación de Vulnerabilidades (Recursos Humanos)

| # | Vulnerabilidad Identificada | Política Recomendada | Justificación Técnica |
| :-: | :--- | :--- | :--- |
| **1** | **Hallazgo 1:** Se identificaron varias cuentas de empleados que ya no trabajan en ACME. | Política de Gestión de Cuentas y Desvinculación de Personal (*Offboarding Policy*) | Mantener cuentas activas de ex-empleados es un riesgo crítico, ya que estas credenciales pueden ser usadas para ingresar a la red sin levantar sospechas. RR.HH. debe notificar de inmediato a TI para desactivar accesos el mismo día de la baja. |
| **2** | **Hallazgo 2:** Varias cuentas permitieron privilegios no autorizados y accedían a información sin autorización formal. | Política de Control de Acceso y Principio de Menor Privilegio (*Principle of Least Privilege*) | Los usuarios solo deben tener acceso a los recursos estrictamente necesarios para sus funciones. Privilegios excesivos aumentan el riesgo de que un atacante o usuario interno altere, robe o elimine datos médicos confidenciales. |
| **3** | **Hallazgo 3:** Varios dispositivos y sistemas permitieron el acceso remoto no seguro. | Política de Acceso Remoto Seguro (*Remote Access Policy*) | Permitir conexiones remotas sin controles adecuados expone los servicios internos a internet. Se debe exigir el uso de conexiones VPN corporativas con cifrado fuerte y autenticación multifactor (MFA) para mitigar intrusiones. |
| **4** | **Hallazgo 10:** Los empleados utilizaron dispositivos con datos confidenciales de la empresa para uso privado. | Política de Uso Aceptable de Activos (*Acceptable Use Policy - AUP*) | El uso de herramientas corporativas para fines personales (navegación libre, descargas no autorizadas) introduce malware en endpoints corporativos que manejan historiales médicos. El uso de activos debe limitarse a actividades laborales. |
| **5** | **Hallazgo 15:** El servidor web de la intranet permitió a los usuarios cambiar su información personal y de contacto de forma libre. | Política de Integridad de Datos y Validación de Identidad (*Data Integrity Policy*) | Si cualquier usuario puede modificar registros de contacto sin una auditoría, aprobación o flujo de validación formal, se abre la puerta a fraudes internos, ingeniería social dirigida o desvíos de información crítica. |

---

## 🚀 Próximos Pasos en el Portafolio
* [ ] Desarrollar de manera formal el documento de política completo para el **Control de Acceso y Menor Privilegio** basándose en las plantillas de SANS.
* [ ] Crear el plan de concientización y capacitación de seguridad (*Security Awareness Training*) para el personal clínico y administrativo de ACME Healthcare.

---
*Documentación generada de forma independiente como evidencia de entrenamiento técnico práctico en Gobernanza, Riesgo y Cumplimiento (GRC).*