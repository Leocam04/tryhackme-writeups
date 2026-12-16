# SOC L1 Triage & SIEM Investigation — TryHackMe SOC Simulator Write-Up
# resultado: https://tryhackme.com/soc-sim/public-summary/ae97b34601e8f9bd71dbe78d14c3df43c87e492947dc7c5f5f870295129954582dac7797d5e0aeb7c539f4925d951ba1
* **Plataforma:** TryHackMe (SOC Simulator)
* **Categoría:** SOC Operations / Incident Response / SIEM Log Analysis (Splunk)
* **Herramientas:** Splunk Enterprise, Threat Intelligence (TryDetectThis), SOC Playbooks

---

## Resumen Ejecutivo

Durante esta simulación de operaciones SOC (Tier 1), se investigaron y clasificaron **5 alertas** generadas entre correos entrantes con enlaces externos sospechosos y bloqueos de tráfico web en el firewall. Mediante correlación en **Splunk**  y logs de red/firewall, verificación de identidad interna y análisis de indicadores, se diferenciaron **3 verdaderos positivos** (incluyendo una cadena de phishing con clic bloqueado y una campaña de robo de credenciales permitida por el proxy) de **2 falsos positivos** asociados a un proceso legítimo de *onboarding* de Recursos Humanos.

---

## Resumen de Clasificación de Alertas

| Alert ID | Regla / Detección | Tipo | Clasificación | Escalación | Estado / Acción |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **8814** | Inbound Email Containing Suspicious External Link | Phishing | **False Positive** | No | Cerrada (proceso legítimo de RR. HH.) |
| **8815** | Inbound Email Containing Suspicious External Link | Phishing | **True Positive** | No | Cerrada (enlace bloqueado; sin impacto en otros usuarios) |
| **8816** | Access to Blacklisted External URL Blocked by Firewall | Firewall | **True Positive** | No | Cerrada (tráfico bloqueado por regla *Blocked Websites*) |
| **8817** | Inbound Email Containing Suspicious External Link | Phishing | **True Positive** | **Sí (Tier 2)** | Escalada (conexión *allowed* hacia dominio de *typosquatting*) |
| **8818** | Inbound Email Containing Suspicious External Link | Phishing | **False Positive** | No | Cerrada (reenvío legítimo del correo de *onboarding*) |

---

## Investigación Detallada por Caso

### 1Campaña de Phishing (Suplantación de Amazon) — Alertas `#8815` y `#8816`

Al correlacionar los logs de correo y de firewall en Splunk, se determinó que ambas alertas forman parte del mismo incidente:

* ** Entrega del correo (`Alert #8815`):**
  * **When:** `12/16/2026 20:33:08.368`
  * **Who:** Remitente externo `urgents@amazon.biz` hacia el usuario interno `h.harris@thetrydaily.thm`.
  * **What:** Correo de ingeniería social con asunto *"Your Amazon Package Couldn't Be Delivered – Action Required"*, firmado como *"Amazon Delivery"* pero enviado desde un dominio no oficial (`amazon.biz`). Emplea urgencia (amenaza de devolver el paquete en 48 horas) e incluye el enlace acortado `http://bit.ly/3sHkX3da12340` para ocultar el destino real.
  * **Why:** Cosechar datos personales y de envío de la víctima mediante un formulario fraudulento.
  * **Where (Alcance):** Búsquedas en Splunk confirmaron que `h.harris@thetrydaily.thm` fue el único destinatario en la organización.

* **Intento de acceso bloqueado (`Alert #8816`):**
  * **When:** `12/16/2026 20:34:22.368`
  * **Who & Where:** La estación de trabajo `10.20.2.17` (asignada a `h.harris`) intentó conectar vía HTTP (puerto `80`, TCP) a `http://bit.ly/3sHkX3da12340` (resuelto a la IP destino `67.199.248.11`).
  * **Contención:** El firewall bloqueó automáticamente la solicitud bajo la regla **`Blocked Websites`** (`Action: blocked`). La revisión de logs confirmó que ningún otro *endpoint* interno intentó acceder a esa URL o IP.
  * **Decisión:** **True Positive — Sin escalación requerida**, dado que el bloqueo preventivo evitó la exposición y no hubo compromiso.

---

### 3. Phishing de Robo de Credenciales (Typosquatting Microsoft) — Alerta `#8817`

* **When:** `12/16/2026 20:35:26.368`
* **Who:** Remitente `no-reply@m1crosoftsupport.co` hacia `c.allen@thetrydaily.thm` (estación `10.20.2.5`).
* **What:** Correo con asunto *"Unusual Sign-In Activity on Your Microsoft Account"*, firmado como *"Microsoft Account Security Team"*. Utiliza **typosquatting** al reemplazar la letra `i` por el dígito `1` (`m1crosoftsupport.co`) para suplantar a Microsoft, e induce urgencia reportando un supuesto inicio de sesión sospechoso desde Lagos, Nigeria (`102.89.222.143`).
* **Why:** Capturar credenciales corporativas de Microsoft a través de la página falsa `https://m1crosoftsupport.co/login`.
* **Where & Impacto:** A diferencia del caso anterior, el firewall/proxy **permitió (`allowed`)** la conexión saliente desde el equipo `10.20.2.5` hacia el dominio malicioso.
* **Decisión:** **True Positive — Escalada a Tier 2 / Incident Response.**
* **Remediación recomendada:**
  1. Bloquear `m1crosoftsupport.co`, `https://m1crosoftsupport.co/login` y `no-reply@m1crosoftsupport.co` en proxy, firewall y pasarela de correo.
  2. Restablecer de inmediato la contraseña de `c.allen@thetrydaily.thm`, revocar sesiones/tokens activos y verificar MFA.
  3. Auditar el host `10.20.2.5` y los registros de autenticación en busca de accesos no autorizados.

---

### 4. Validación de Falsos Positivos (Onboarding RR. HH.) — Alertas `#8814` y `#8818`

* **When:** `12/16/2026 20:29:55.368` (`#8814`) y reenvío a las `20:35:54.368` (`#8818`).
* **Who:** `onboarding@hrconnex.thm` hacia la nueva empleada `j.garcia@thetrydaily.thm`.
* **What:** Correos con asunto *"Action Required: Finalize Your Onboarding Profile"* que contienen el enlace `https://hrconnex.thm/onboarding/15400654060/j.garcia`.
* **Correlación y Evidencia:** En Splunk se localizó un correo interno (`12/16/2026 20:31:28.368`) enviado por `h.harris@thetrydaily.thm` al equipo de TI (`j.carter@thetrydaily.thm`) titulado *"Unable to Receive Onboarding Email from hrconnex.thm"*, confirmando que `hrconnex.thm` es el nuevo proveedor externo autorizado de Recursos Humanos encargado del alta de `j.garcia`.
* **Decisión:** **False Positive (actividad legítima).** Se recomienda añadir el dominio `hrconnex.thm` a la lista de remitentes confiables (*allowlist*) para reducir ruido futuro en el SOC.

---

## Indicadores de Compromiso (IOCs)

| Tipo | Indicador | Campaña / Contexto | Acción |
| :--- | :--- | :--- | :--- |
| **URL** | `http://bit.ly/3sHkX3da12340` | Phishing suplantando a Amazon (`#8815` / `#8816`) | Bloqueada |
| **IPv4** | `67.199.248.11` | Destino asociado al enlace acortado (`#8816`) | Bloqueada |
| **Email** | `urgents@amazon.biz` | Remitente falso de Amazon Delivery (`#8815`) | Bloquear en gateway |
| **URL** | `https://m1crosoftsupport.co/login` | Portal falso de login Microsoft (`#8817`) | Bloquear en proxy |
| **Dominio** | `m1crosoftsupport.co` | Typosquatting (`1` en lugar de `i`) (`#8817`) | Bloquear en DNS/Proxy |
| **Email** | `no-reply@m1crosoftsupport.co` | Remitente falso de soporte Microsoft (`#8817`) | Bloquear en gateway |
