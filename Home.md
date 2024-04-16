# Deber #1: WIKI - Actividad Grupo
**Integrantes:**
- Israel Asanza
- Alex Gutiérrez
- Marco Herrera
- Alex Jadan
- Wilmer Salinas

## Organizador Gráfico:
![ProgOrObj](https://github.com/parcoherrera/pilares-poo/assets/149074151/6de062fb-b64b-4750-9db4-c61e5867b161)

## Reto:
**Describa y ejemplifique un caso donde aplicaría los 4 pilares de la POO.**

**Caso:** Organización de un concierto.

**Abstracción:** Identificaríamos las entidades principales en el concierto, como músicos, público, escenario, equipo de sonido, etc. En lugar de centrarnos en detalles irrelevantes, nos enfocaríamos en las características esenciales de cada uno, como el tipo de instrumento que toca un músico o el tipo de entrada que tiene un miembro del público.

**Encapsulamiento:** Para garantizar un concierto fluido y exitoso, podríamos encapsular la lógica relacionada con cada elemento. Por ejemplo, podríamos tener una clase Concierto que contiene métodos para gestionar la programación de actuaciones, la venta de entradas y la coordinación de equipos técnicos. Cada objeto dentro del concierto tendría sus propios métodos para controlar su comportamiento, como el inicio de una actuación por parte de un músico o la validación de una entrada por parte del personal de seguridad.

**Herencia:** Podríamos utilizar la herencia para organizar jerárquicamente los diferentes tipos de participantes en el concierto. Por ejemplo, podríamos tener una clase base Participante con subclases como Musico, Personal de Seguridad y Personal Técnico, que hereden atributos y métodos comunes, pero también tengan sus propias características específicas.

**Polimorfismo:** El polimorfismo nos permitiría tratar a diferentes objetos de manera uniforme, incluso si son de tipos diferentes. Por ejemplo, podríamos tener un método realizarActuacion() que pueda ser llamado tanto por un objeto de la clase Banda como por un objeto de la clase Solista, cada uno de los cuales implementaría ese método de manera diferente.