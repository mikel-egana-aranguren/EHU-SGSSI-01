---
marp: true
paginate: true
header: "**Cifrado**"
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

# Cifrado

[GitHub/EHU-SGSSI-01/Cifrado](https://github.com/mikel-egana-aranguren/EHU-SGSSI-01/tree/main/Cifrado)

Mikel Egaña Aranguren

---

# Cifrado

Criptografía: "cripto": secreto; "graphos": escritura

Disciplina muy antigua

Base de la seguridad actual

Asegura: **Confidencialidad**, **Integridad**, **Autenticidad**, **No repudio**, disponibilidad

---

# Cifrado

Criptoanálisis: técnicas para descifrar mensajes encriptados

Criptología: Criptografía + Criptoanálisis

---

# Cifrado

Criptosistemas simétricos o de clave privada: una sola clave para encriptar y desencriptar

Criptosistemas asimétricos o de clave pública: dos claves relacionadas, una para encriptar y otra para desencriptar 

---

# Cifrado

Criptografía: **cifrar** (cambiar) la información

Esteganografía: **ocultar** la información

Algoritmos hash: **resumir** la información

---

# Esteganografía

"steganos": oculto; "graphos": escritura

Ocultar información de forma que no sea visible para quien no sepa la clave

Sin saber la clave, puede parecer que no hay información oculta

Técnica precursora de la criptografía

---

# Esteganografía

Histaiaeo (gobernador de Mileto) buscaba aliados para sublevarse contra el rey persa Dario I (V a.c.)

Necesitaba enviar mensajes que nadie detectara:

1. Rapaba el pelo a los mensajeros
2. Les grababa el mensaje en la cabeza
3. Esperaba a que les creciera el pelo, y los mandaba al destino
4. En el destino les volvían a rapar la cabeza y leían el mensaje

---

# Esteganografía digital

En la esteganografía moderna, el **soporte** es un archivo o flujo digital

Se oculta un mensaje dentro de una imagen, audio, vídeo, texto o comunicación de red

El objetivo es que el cambio pase inadvertido; el cifrado, en cambio, oculta el contenido, no necesariamente la existencia del mensaje

---

# Ejemplo: dominio espacial (LSB)

Píxel original (RGB): `(10010110, 00001101, 11001001)`

Bit del mensaje a ocultar: `1`

Se sustituye el bit menos significativo del canal rojo: `(10010111, 00001101, 11001001)`

El valor del píxel cambia como mucho en 1 unidad (de 0 a 255): imperceptible al ojo humano, pero **frágil**: compresión con pérdida, recorte o redimensionado destruyen el mensaje

---

# Ejemplo: dominio transformado (DCT en JPEG)

JPEG divide la imagen en bloques de 8x8 píxeles y aplica la Transformada Discreta del Coseno (DCT)

Cada bloque se representa como coeficientes de frecuencia, que luego se cuantizan y redondean

El mensaje se oculta modificando el bit menos significativo de coeficientes DCT ya cuantizados (p. ej. técnica **F5** o **JSteg**)

Al sobrevivir a la propia compresión JPEG, es más **robusto** que el LSB espacial, aunque suele ocultar menos información por bloque

---

