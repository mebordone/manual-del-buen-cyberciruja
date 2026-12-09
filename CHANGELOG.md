# Historial de cambios

Una entrada por edición, de la más nueva a la más vieja. La edición se define en `fuentes/EDICION` y cada una tiene su [release](https://github.com/mebordone/manual-del-buen-cyberciruja/releases).

## Edición 2026.12.09 — 9 de diciembre de 2026

### Contenido

- Cacharreo, Retrocómputo, Arte electrónico, Videojuegos y Recursos suman proyectos, controles alternativos y el 4.º Encuentro Federal (La Plata, agosto de 2026), aportados por gzalo en el [PR #3](https://github.com/mebordone/manual-del-buen-cyberciruja/pull/3). Corrige el nombre de la primera computadora de Roberto Gudiño: es la PDC8.
- Los capítulos 1 y 2 suman La Plata 2026 a la lista de encuentros federales.
- El EPUB numera las secciones igual que el PDF.

### Créditos

- Nueva subsección *Colaboraciones*, con quienes abrieron issues o pull requests.
- La compilación figura como Matías Bordone (mebordone) y la tapa como obra de Chinasky (esaracho).

### Licencia

- Las ediciones 2026.11 y 2026.11.30 figuraban por error como CC0. El contenido del libro es CC BY 4.0, Matías Bordone, salvo donde se indique otra cosa; la tapa, de Chinasky, es CC0.
- Créditos suma una subsección *Licencias*. El manifiesto (con autorización de Soldan) y el capítulo *¿Qué es Cybercirujas?* (con autorización de Paula Nieto y Cristián Rojo) se publican bajo CC BY 4.0, y cada uno lo aclara en una nota editorial.
- El EPUB declara la licencia en sus metadatos.

## Edición 2026.11.30 — 30 de noviembre de 2026

### Título y tapa

- El título pasa a **Manual del buen Cybercirujeo**: nombra la práctica, no a una persona.
- La tapa con el hornero entra al PDF (primera página, a sangre) y al EPUB.
- Nueva sección *El nombre y la tapa* al final de *Cómo usar este manual*: el guiño a los manuales de rol y el porqué del hornero.

### Preliminares

- La apertura del libro pasa a llamarse **Introducción**. Antes se llamaba *Manifiesto Cyberciruja* sin serlo.
- Se corrige la atribución de su epígrafe: la frase no es del manifiesto de 2021, la recogen Nieto, Bordone y Rojo (2025) como algo que afirma el colectivo.
- Se suma el **Manifiesto Cyberciruja (2021)** completo, con nota editorial, entre la Introducción y *Cómo usar este manual*.

### Convivencia

- Nueva sección *Acuerdos de convivencia: el código de conducta* en el Capítulo 2. Resume el código nacional con palabras del libro y enlaza el resumen para imprimir y el texto completo.
- La olla popular suma la subsección *Convivencia en la olla*, con las pautas del volante de Córdoba, y el rol de referentes identificables.
- Fiestas remite a esa sección en lugar de nombrar un código que el libro no explicaba. Cierra el [issue #1](https://github.com/mebordone/manual-del-buen-cyberciruja/issues/1), reportado por RHMedel.
- Recursos y Créditos suman los enlaces y las fuentes.

### Para quien genera el libro

- Los archivos generados pasan a llamarse `manual_cybercirujeo.pdf` y `manual_cybercirujeo.epub`.
- Dependencias de Fedora 45 en el README, aportadas por esaracho en el [PR #2](https://github.com/mebordone/manual-del-buen-cyberciruja/pull/2), y completadas con `xelatex`, los paquetes de la portada y las tres familias DejaVu.
- El script usa una sola tapa, en `fuentes/portada/`, y falla con un mensaje claro si no la encuentra.

## Edición 2026.11 — 11 de noviembre de 2026

Primera edición pública, con el título *Manual del buen Cyberciruja*.

- Índice corregido, sin solapamiento de números en las secciones 12.10 en adelante ni en los apéndices.
- Videojuegos vuelve a ser un capítulo propio, separado de Arte electrónico.
- README reordenado para quien llega de afuera.
