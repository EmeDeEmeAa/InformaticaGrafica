# Informatica Grafica
Escena 3D interactiva en Godot: modelado procedural, cámara y ciclo día/noche

Proyecto de la asignatura Informática Gráfica (Grado en Ingeniería Informática, Universidad de Granada). Es una escena 3D hecha en Godot 4 con GDScript en la que las mallas se generan por código, vértice a vértice, sin usar primitivas ya hechas del motor. Sobre ella hay cámara orbital, selección de objetos con ratón, animaciones, iluminación dinámica e interfaz de usuario.
(hay modelos 3D exportados, NO son mios, la práctica permitía utilizar modelos gratuitos)

# ¿Qué incluye?
-Modelado procedural de mallas

-Superficies de revolución: a partir de un perfil 2D que se rota alrededor del eje Y para generar la malla. Con ella se construyen la base, la columna, el cono y las tazas.
-Tapas circulares opcionales (superior e inferior), con el orden de los vértices ajustado para que las normales apunten hacia fuera.

-Asa de la taza generada por barrido: una circunferencia que recorre un arco, calculando tangente, normal y binormal en cada punto para formar un tubo.

-Toroide con parametrización (u, v) y topología toroidal en la tabla de triángulos.

-Normales por vértice calculadas como promedio de las normales de los triángulos adyacentes, para un sombreado suave.

-Coordenadas de textura (UV) para objetos de revolución: mapeado cilíndrico en el lateral y mapeado circular en las tapas.

-Cámara e interacción.

-Cámara orbital propia con transformaciones compuestas (traslación · rotación X · rotación Y), controlada con teclado, ratón y rueda (zoom).

-Selección de objetos con ray casting: se lanza un rayo desde la posición del ratón; si impacta en un objeto lo selecciona y se puede mover por la escena con el teclado.

-Colocación de modelos al hacer clic en el suelo (se instancia un modelo .glb con posición y rotación aleatoria) y creación de cubos con color aleatorio.

-Animación e iluminación.

-Ciclo día/noche: el sol y la luna rotan en sentidos opuestos, la intensidad de cada luz varía con la altura del sol y el color del sol se interpola según la hora (del amanecer al atardecer).

-Farolas que se encienden y apagan automáticamente al anochecer.

-Rotación propia de las tazas y órbita del conjunto alrededor del centro de la escena.

-Modo baile: los modelos giran y saltan con un movimiento sinusoidal.

-Interfaz.

-Botones de pausa/reproducir/velocidad x2 para controlar la simulación.

-Botones de iniciar/detener baile.

-Shaders para el agua.
