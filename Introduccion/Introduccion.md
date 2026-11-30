---
marp: true
paginate: true
header: "**Introducción a SGSSI**" 
footer: "![width:200px](../common_pictures/ehu.png)"
style: |
  section {
    align-content: start;
  }
  .columns {
    display: grid;
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 1rem;
  }
  a.citelink {
    font-size: 0.5em;
    display: block;
    text-align: right;
  }
---

# Introducción a SGSSI

[GitHub/EHU-SGSSI-01/Introducción](https://github.com/mikel-egana-aranguren/EHU-SGSSI-01/tree/main/Introduccion)

Mikel Egaña Aranguren

---

# Definición

> Area de la informática para la protección de la infraestructura computacional y todo lo vinculado con la misma. Se basa estándares, protocolos, métodos, reglas, herramientas y leyes concebidas para minimizar los posibles riesgos a la infraestructura o a la propia información

<a class="citelink" href="https://es.wikipedia.org/wiki/Seguridad_informática">Wikipedia - Seguridad informática</a>

La seguridad es un proceso, nunca se llega a la seguridad total

La seguridad depende de la inversión de recursos para implementar las medidas

--- 

# Principios

* Confidencialidad
* Integridad
* Disponibilidad
* Autenticidad
* No repudio

---

# Principios: Confidencialidad

> Se garantiza que la información transmitida o almacenada en un sistema informático sólo podrá ser leída por su legítimo destinatario. 

> Si dicha información cae en manos de terceras personas no podrán acceder al contenido original

--- 

# Principios: Integridad

> Se garantiza que la información no ha sido modificada desde su creación o durante su transmisión

> Permite detectar si se ha añadido, modificado o eliminado parte de la información almacenada, procesada o transmitida

---

# Principios: Disponibilidad

> La información debe estar disponible para sus legítimos usuarios y propietarios

> Se garantiza el correcto funcionamiento del sistema informático mediante un diseño suficientemente robusto frente a ataques e interferencias

---

# Principios: Autenticación

> Se puede comprobar la identidad del usuario que crea o accede a la información

> También se habla de autenticación de un equipo que se conecta a una red o intenta acceder a un servicio

---

# Principios: No repudio

> Se demuestra la autoría de la información mediante un mecanismo probatorio que impida al usuario que la ha creado y enviado negar esta circunstancia

> Se aplica la misma situación al destinatario de la información

> Especialmente importante en transacciones comerciales

---

# Ejemplos: Wannacry

<div class="columns">
  <div>

##

![width:300px](pictures/wannacry-1.png)
![width:100px](pictures/eurohelp.png)

</div>
<div>

##

[«iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea.com»: cuando un dominio de 10 dólares frenó una pandemia digital](https://teknoplof.com/2026/06/02/iuqerfsodp9ifjaposdfjhgosurijfaewrwergwea-com-cuando-un-dominio-de-10-dolares-freno-una-pandemia-digital/)

</div>
</div>

---

# Ejemplos: Miau

<div class="columns">
  <div>

##

![width:300px](pictures/miau.png)
![width:100px](pictures/eurohelp.png)

</div>
<div>

##

[Un ciberatacante destruye miles de bases de datos MongoDB y Elasticsearch y deja sólo una firma: "miau"](https://www.genbeta.com/seguridad/ciberatacante-destruye-miles-bases-datos-mongodb-elasticsearch-deja-solo-firma-miau)

</div>
</div>

---

# Ejemplos: Ransomware Navarra

![width:500px](pictures/navarra.png) 

[Los ayuntamientos navarros llevan 13 días caídos: un ransomware ha dejado a toda la administración como hace 20 años](https://www.genbeta.com/actualidad/ayuntamientos-navarros-llevan-13-dias-caidos-ransomware-ha-dejado-a-toda-administracion-como-hace-20-anos)

---

# Ejemplos: espionaje NSA

<div class="columns">
  <div>

##

![width:500px https://www.eldiario.es/turing/vigilancia_y_privacidad/nsa-programas-vigilancia-desvelados-snowden_1_4974573.html](pictures/nsa.png)

</div>
<div>

##

Vigilancia permanente. Edward Snowden. Grupo Planeta, 2019

> "Quien renuncia a su libertad por seguridad, no merece ni libertad ni seguridad" B. Franklin

</div>
</div>

---

# Ejemplos: Lexnet

![width:500px https://www.elconfidencial.com/tecnologia/2017-07-27/lexnet-justicia-sistema-telematico_1421771/](pictures/lexnet.png)

---

# Ejemplos: Salud

![width:500px https://www.diariodenavarra.es/noticias/navarra/mas_navarra/salud_debe_pagar_125_000_euros_por_acceso_ilegitimo_historial_una_paciente_70815_2061.html](pictures/salud.png)

---

# Ejemplos: Tesla

![width:500px https://www.businessinsider.es/movilidad/consiguen-abrir-arrancar-tesla-model-3-traves-movil-dueno-1062031](pictures/tesla.png)

---

# Ejemplos: LOG4Shell

![width:500px https://www.xataka.com/seguridad/log4shell-vulnerabilidad-critica-proporciones-catastroficas-que-amenaza-destrozar-internet](pictures/log4shell.png)

---

# Ejemplos: Polyfill Supply Chain Attack

<div class="columns">
  <div>

##

![width:500px ](pictures/polyfill.png)

</div>
<div>

##

![width:500px ](pictures/polyfill_sgssi.png)

</div>
</div>

---

# Ejemplos: (IA) PHP2Shell

![width:300px https://www.php2shell.com](pictures/php2shell.png)

---

# Ejemplos: (IA) OpenAI Hugging face

![width:500px https://openai.com/index/hugging-face-incident-and-the-road-ahead/](pictures/openai-huggingface.png)

---

# Ejemplos: (IA - Guerra híbrida) Supermercados Francia

![width:500px https://www.xataka.com/seguridad/riesgo-ia-no-va-a-parecerse-a-terminator-se-parecera-a-que-acaba-pasar-500-supermercados-franceses](pictures/francia.png)

---

# Instituciones

* **[NIST](https://www.nist.gov/)**: Agencia del gobierno de EEUU que publica estándares y buenas prácticas de ciberseguridad (Ej. NIST Cybersecurity Framework)
* **[OWASP](https://owasp.org/)**: Fundación sin ánimo de lucro centrada en la seguridad del software (Ej. OWASP Top 10)
* **[INCIBE](https://www.incibe.es/)**: Instituto Nacional de Ciberseguridad de España
* **[IZENPE](https://www.izenpe.eus/)**: Entidad de certificación digital del Gobierno Vasco

---

# Instituciones

* **[IETF](https://www.ietf.org/)**: Internet Engineering Task Force, desarrolla los estándares técnicos de Internet (RFCs)
* **[W3C](https://www.w3.org/)**: World Wide Web Consortium, define los estándares de la Web
* **[ISO](https://www.iso.org/)**: Organización Internacional de Normalización, publica normas internacionales (Ej. ISO/IEC 27001)

---

# Fuentes información: CVE (Common Vulnerabilities and Exposures)

Base de datos pública que asigna un identificador único a cada vulnerabilidad de seguridad conocida en software, hardware o sistemas informáticos. Referencia común para que fabricantes, investigadores y organizaciones puedan hablar de una misma vulnerabilidad utilizando el mismo identificador

Incluye identificador, descripción, referencias a informes técnico y parches, puntuaciones de severidad (CVSS), etc.

[CVE-2021-44228 (LOG4Shell)](https://nvd.nist.gov/vuln/detail/cve-2021-44228)

---

# Fuentes información CWE (Common Weakness Enumeration)

Clasificación de debilidades o errores de diseño y programación que pueden dar lugar a vulnerabilidades de seguridad

CVE describe una vulnerabilidad concreta encontrada en un producto específico, un CWE describe el tipo de error que la provoca

[CVE-2021-44228 (LOG4Shell)](https://nvd.nist.gov/vuln/detail/cve-2021-44228) << [Improper Input Validation (CWE-20)](https://cwe.mitre.org/data/definitions/20.html)


