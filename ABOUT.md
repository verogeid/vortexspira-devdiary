# 👤 El Arquitecto, Visión y Modelo de Negocio

***

<a id="indice"></a>
<div align="center">

[Arquitecto](#arquitecto) • [Escultor](#escultor) • [Seguridad](#seguridad) • [Educadores](#educadores) • [Freemium y Accesibilidad Económica](#freemium) • [Filosofía Social](#filosofia-social) • [Agradecimientos](#menciones) • [Licencia](#licencia)

</div>

***

[**⬅️ Volver al Resumen Principal**](./README.md)

---

<a id="arquitecto"></a>
## 1. 👤 Del Arquitecto: Una Plataforma Nacida de la Experiencia

<img src="./images/Diego.jpeg" alt="Diego González Fernández" width="150" align="right" style="border-radius: 10px;"/>

VortexSpira® es una plataforma creada y diseñada por **Diego González Fernández, Ingeniero de Calidad Integral**. Nació de una necesidad personal: buscaba crear un **audiolibro multilenguaje** para aprender idiomas de forma inmersiva, pero también una herramienta que se adaptara a mi "hardware" mental (pensamiento no lineal y memoria asociativa) y a mi "software" (pensamiento lateral).

Esta arquitectura personal es la que condiciona mi forma de explicar y enseñar, buscando siempre el "porqué" y el "sistema" debajo de la "palabrería".

> *No puedo enseñarte a que tu memoria funcione como la mía —fijada por emociones y cargada de detalle sensorial—, ni tendría sentido intentarlo; pero sí todo el método que la rodea. Todos tenemos, en mayor o menor grado, memoria asociativa, y esa sí se puede entrenar.*

Mi filosofía de 'QA Holístico' se aplica a cada detalle, desde la arquitectura 'inexpugnable' de la plataforma hasta el contenido que enseña el 'porqué' antes que el 'cómo'. Mi objetivo no es enseñarte a escribir código, es enseñarte a pensar como un arquitecto.

Todo es **neurociencia, neuroergonomía y psicología atencional**; ergo, todo es **accesibilidad, rendimiento y ciberseguridad** en el plano digital.

Veo donde se une el OWASP con el WCAG. Cómo afecta al usuario y, lo que es más importante, la psicología del usuario, incluido el atacante. Mis auditorías no se limitan a pasar las herramientas automatizadas estándar: creo las mías propias para auditar en segundo plano los cruces entre las disciplinas. Quiero enseñaros el porqué, para que veáis esas grietas.

<div align="right">

[Volver al índice ▲](#indice)

</div>

---

<a id="escultor"></a>
## 2. 🏗️ Arquitecto y Escultor: Un Proceso de Refinamiento Holístico

Mi rol en la creación de **VortexSpira®** es el de un **arquitecto y escultor de software**. Defino la visión y la arquitectura, y luego me apalanco en la IA como un asistente de ejecución de alta velocidad que me entrega la "materia prima" funcional. 

Pero la verdadera ingeniería empieza ahí. **El trabajo no es pedir, es refinar.**

### 🗿 Quitar el "mármol sobrante"
Un ejemplo perfecto es la implementación del *dark mode*. La IA generó un primer borrador funcional, pero con una deuda técnica masiva: duplicaba todas las variables y reglas CSS para ambos modos, creando una redundancia insostenible. Mi trabajo como escultor fue aplicar la **calidad holística**:

1. **Refactorización total:** Centralicé las reglas para que existieran una sola vez.
2. **Variables Dinámicas:** Definí colores base para *light mode* y usé un único bloque `@media` para sobrescribir exclusivamente las variables necesarias.
3. **Mantenibilidad:** Renombré elementos del DOM para mejorar la legibilidad y facilitar escalabilidad futura.

### 🔍 Depuración Senior y "Deep QA"
Donde la IA suele fallar es en el diagnóstico de problemas complejos de estado o eventos. Para evitar que la herramienta entre en un bucle infinito de "parches sobre parches", intervengo con una **metodología de depuración de bajo nivel**:

* **Hacks de QA:** Implemento rastreadores para identificar qué *listener* específico está recibiendo el foco o en qué fase exacta (captura o burbujeo) se está perdiendo un evento.
* **Diagnóstico de Causa Raíz:** No permito que la IA intente "arreglar" un fallo sin antes averiguar qué está pasando realmente en el ciclo de vida del DOM.
* **Intervención Manual:** Esta supervisión evita la acumulación de lógica redundante y garantiza que la solución sea técnica, no solo visual.

### 🚀 Visión a Largo Plazo
Desarrollo la plataforma **por capas**, siguiendo una hoja de ruta arquitectónica que la IA no puede prever. Mi labor es preparar el código desde el "minuto cero" para la escalabilidad, dejando instalados los "conductos en la pared" para funcionalidades futuras ya contempladas en el mapa estratégico.

> Este ciclo de **visión estratégica, ejecución asistida y refactorización senior** es la única forma de garantizar que la plataforma no solo funcione, sino que posea una arquitectura inexpugnable y preparada para el futuro.

<div align="right">

[Volver al índice ▲](#indice)

</div>

---

<a id="seguridad"></a>
## 3. 🛡️ Arquitectura de Seguridad (Zero-Trust & Offline-First)

* **Criptografía Asimétrica y Confianza Cero:** Las licencias de uso se gestionan mediante tokens criptográficos firmados asimétricamente desde una arquitectura *serverless* desacoplada. La comunicación con el cliente se blinda mediante cifrado autenticado con rotación dinámica de claves y vectores de inicialización efímeros, garantizando la integridad y confidencialidad de extremo a extremo.
* **Protección de Propiedad Intelectual y Ejecución Offline:** Diseñada bajo un paradigma estrictamente *offline-first*, la plataforma permite el estudio sin conexión una vez validada la sesión inicial. El contenido se protege mediante aislamiento criptográfico modular en el cliente y procesamiento de bajo nivel, exigiendo validación en línea en tiempo real exclusivamente para operaciones críticas autorizadas, como la importación de material externo o el acceso por primera vez a cada módulo del curso.
* **Defensa Proactiva y Privacidad por Diseño:** Aplicamos una sanitización estricta basada en listas blancas (Zero-Trust Input) y una política radical de minimización de datos. No recolectamos telemetría invasiva ni almacenamos información sensible innecesaria: lo que no se guarda, no puede ser vulnerado.

<div align="right">

[Volver al índice ▲](#indice)

</div>

---

<a id="educadores"></a>
## 4. 🏫 Más Allá de los Cursos: Una Herramienta para Creadores Educativos

VortexSpira® no es solo una plataforma para consumir cursos; es también una **herramienta de autor** diseñada para empoderar a los educadores y eliminar la barrera tecnológica.

> *La dopamina barata del streaming se combate con dopamina del esfuerzo, que siempre va acompañada de endorfinas y serotonina —lo que uno agota ATP, lo otro ayuda a recargarlo—: neurociencia aplicada.*

Bajo una licencia institucional especial (gratuita para asociaciones y PTs), los profesores de educación especial reciben un manual mínimo. Con él, pueden usar un simple **editor de textos en su propio móvil** para crear lecciones didácticas totalmente compatibles con nuestra plataforma.

El proceso es de una simplicidad radical:
1.  El profesor **crea** el contenido en un archivo de texto.
2.  Lo **comparte** directamente con el alumno (por email, WhatsApp, etc.).
3.  El alumno **importa** ese archivo en su PWA de VortexSpira®.

El resultado es un material de estudio personalizado y altamente accesible que el alumno puede **consumir de forma inmediata**, con todas las ventajas de control, personalización y "Ansiedad Cero" de la plataforma.

Es nuestra filosofía aplicada a la creación: damos a los expertos en pedagogía el poder de "ingeniar" su propio contenido, sin fricción.

<div align="center">
  <img src="./images/import-modal-desktop.png" alt="Importación de contenidos externos" width="550" style="border-radius: 10px;"/>
</div>

### 🎯 El Tridente Institucional para Centros Educativos (DBH / ESO)
Como extensión natural de nuestra herramienta de autor, la plataforma despliega un modelo de intervención directa en los centros educativos a través de las **AMPAs y fundaciones asociadas**. Frente a las modas o prohibiciones punitivas, atacamos los tres vectores críticos de la adolescencia actual mediante inmersión sensorial, neuroergonomía y *Ansiedad Cero*, canalizando la recaudación para financiar la investigación social:

1. **Convivencia: Bullying y Ciberacoso**  
   *Abordaje invisible y temprano.* Desmenuza la diferencia real entre conflicto y agresión sostenida mediante la metáfora de la «mochila invisible» y el desgaste de energía atencional, dotando a los alumnos de herramientas prácticas de defensa, gestión de espectadores y ciberseguridad defensiva frente al hostigamiento digital.
2. **Salud Afectivo-Sexual: Educación y Desprogramación del Impacto Digital**  
   *Prevención sin tabúes ni moralina.* Trata la prevención de ETS/ITS y embarazos no deseados conectándola directamente con la desprogramación de las expectativas distorsionadas que el consumo temprano de pornografía en red genera en el desarrollo afectivo y cerebral de los adolescentes.
3. **Salud Mental y Adicciones: Pantallas, Ludopatía y Agotamiento de ATP**  
   *Biología frente a la dopamina barata.* Explica con rigor neurocientífico (teoría de cargas de Lavie y Zhu & Wu) cómo las cajas de botín en videojuegos, las apuestas online y los estímulos periféricos constantes vacían las reservas de energía celular (ATP), arruinan el descanso profundo y bloquean la comprensión lectora, cerrando el círculo de la apatía escolar.

<div align="center">
  <img src="./images/demo-bullying-dbh.gif" alt="Demostración del módulo contra el acoso escolar reproduciendo el capítulo de La Mochila Invisible" width="550" style="border-radius: 10px;"/>
  <p><em><strong>Módulo de prevención de acoso escolar y ciberacoso para secundaria (DBH / ESO):</strong> Diseñado para su distribución a través de las AMPAs como herramienta de concienciación en las aulas y vehículo de recaudación solidaria directa para las asociaciones de neurodivergencia y enfermedades neurodegenerativas.</em></p>
</div>

<div align="right">

[Volver al índice ▲](#indice)

</div>

---

<a id="freemium"></a>
## 5. 🎁 Software Gratuito, Freemium y Accesibilidad Económica

VortexSpira® no es un producto que compras a ciegas. **La aplicación (PWA) y todas sus actualizaciones futuras se distribuyen de forma 100% gratuita**: nunca se factura el software, únicamente el contenido de los cursos que decidas desbloquear.

Por defecto, tendrás acceso **gratuito y permanente** a los **primeros capítulos de cada módulo, de cada curso.** Podrás explorar la interfaz, probar la metodología y aprender los fundamentos sin coste alguno. Cuando decidas profundizar en un curso completo, podrás adquirir la licencia de ese contenido (marcado con 🔒) directamente desde la plataforma.

Además, aplicamos principios de **Equidad Económica Global**. Creemos que el talento está distribuido uniformemente, pero las oportunidades no. Por eso, los precios de nuestros cursos técnicos se ajustan dinámicamente según la **Paridad de Poder Adquisitivo (PPP)** de cada región, asegurando que el esfuerzo para acceder al conocimiento de élite sea equivalente, vivas donde vivas.

<div align="right">

[Volver al índice ▲](#indice)

</div>

---

<a id="filosofia-social"></a>
## 6. ⚖️ Filosofía Social: Techo Salarial, Sin Dividendos y Alquiler Social

VortexSpira® nace como una iniciativa con profundo impacto social y sin ánimo de lucro especulativo: su modelo económico está blindado desde la raíz para garantizar que el conocimiento y los recursos no se conviertan en herramientas de enriquecimiento desmedido.

* **Sostenibilidad compartida (solo se factura el contenido):** **Todos los cursos** financian la infraestructura, la herramienta de autor gratuita para asociaciones y especialistas (PT) y los fines sociales. Como autor de los contenidos, percibo un porcentaje por su creación y mantenimiento, siempre sometido a las reglas de contención y transparencia descritas a continuación.
* **Empresa con Propósito Social y Limitación Estatutaria de Beneficios:** La estructura no contempla el reparto de dividendos entre socios ni inversores. Todo el excedente económico tiene un destino predeterminado por diseño arquitectónico y estatutario.
* **Techo salarial estricto:** La retribución máxima para cualquier puesto equivalente dentro de la estructura estará rigurosamente **techada al 150% del salario del sector** tecnológico para su categoría. Nadie hará fortuna a costa de la educación o la neurodivergencia.
* **El capital humano es el recurso más importante:** Cualquier persona contratada por VortexSpira®, o por sus entidades derivadas, contará exactamente con los mismos beneficios y condiciones de bienestar. No solo debemos estar orgullosos de nuestro trabajo, sino también debidamente remunerados.
* **Destino de los excedentes:** Los beneficios generados más allá del mantenimiento operativo se canalizarán en un orden de prioridades muy claro:
  1. **Asociaciones:** Financiación y dotación de herramientas gratuitas para asociaciones de neurodivergencia y enfermedades neurodegenerativas.
  2. **Educación y Sanidad:** Apoyo directo a iniciativas públicas y comunitarias.
  3. **Ladrillo Social:** El remanente disponible se destinará a la adquisición de locales y viviendas para destinarlas a **alquiler social**, con una condición innegociable: las rentas estarán **atadas al Salario Mínimo Interprofesional (SMI) y nunca al IPC**, protegiendo a los inquilinos de la especulación inmobiliaria.

> *No queremos levantar muros por diferencias económicas. El excedente vuelve a la sociedad que lo hace posible.*

<div align="right">

[Volver al índice ▲](#indice)

</div>

---

<a id="menciones"></a>
## 7. ♥️ Agradecimientos

*Especial agradecimiento a **Naiara** y a **Allen** por hacerme sensible a tantos neurodivergentes olvidados por las editoriales. Ver de cerca vuestra lucha frente a las barreras del sistema educativo fue la chispa que me inspiró a enfocar el desarrollo de esta herramienta hacia quienes más lo necesitan. Sin vosotros, esta aplicación nunca hubiera sido lo que es.*

*A **Josu** por hacerme descansar, y hacerme tener epifanías involuntarias, y a mi hermano **Gorka** por hacerme mirar la pantalla desde otra perspectiva.*

*Y especialmente a mis hijos, **Eñaut** y **Uhaitz**, por tirar de mí, recordarme siempre cuál es el verdadero objetivo y aguantar mis excentricidades. Sois mi verdadero motor e inspiración.*

<div align="right">

[Volver al índice ▲](#indice)

</div>

---

<a id="licencia"></a>
## Licencia y Derechos de Uso

La plataforma **VortexSpira®** es un **software comercial propietario de distribución gratuita**, incluidas todas sus actualizaciones futuras. **El software no tiene coste: lo único que se factura es el contenido de los cursos** que el usuario decida desbloquear.

* **Copyright © 2025-26 Diego González Fernández.** Todos los derechos reservados.
* **Software y actualizaciones gratuitos:** La instalación, uso y evolución continua de la PWA de VortexSpira® se distribuyen de forma gratuita.
* **Licenciamiento de contenidos:** El acceso completo al contenido de cada curso o módulo ejecutado sobre la plataforma se licencia y factura por separado bajo sus propios términos a través de los canales autorizados (Hotmart, LemonSqueezy, GumRoad y canales institucionales/solidarios para centros y asociaciones).
* **Protección de Propiedad Intelectual:** La redistribución no autorizada, modificación o ingeniería inversa del software están estrictamente prohibidas sin acuerdo previo por escrito con el autor.
* La marca **VortexSpira®** está registrada o en proceso de registro.
* La creación intelectual de la plataforma está registrada en **Safe Creative** ([**🛡️ Registro de Derechos**](https://www.safecreative.org)).

<div align="right">

[Volver al índice ▲](#indice)

</div>

---

© 2025-26 Diego González Fernández
[LinkedIn](https://www.linkedin.com/in/diego-gonzalez-fernandez)
