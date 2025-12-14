# Documentación de la Librería de Componentes UI

## Descripción General

Esta documentación proporciona una visión de la Librería de Componentes UI, detallando los diferentes componentes disponibles, su uso y ejemplos de implementación. La librería está diseñada para ser reutilizable y personalizable, utilizando técnicas avanzadas de CSS para una experiencia web moderna.

## Componentes

### 1. Button

- **Descripción**: Un componente de botón versátil con varios estilos (primario, secundario, deshabilitado).
- **Uso**: Incluye la estructura HTML del Button y aplica los estilos CSS correspondientes.
- **Ejemplo**:
  ```html
  <button class="btn btn-primary">Botón primario</button>
  ```

### 2. Card

- **Descripción**: Un componente de tarjeta para mostrar contenido de forma estructurada.
- **Uso**: Utiliza la estructura HTML de Card para mostrar imágenes, texto y acciones.
- **Ejemplo**:
  ```html
  <div class="card">
    <img src="image.jpg" alt="Imagen de la tarjeta">
    <div class="card-body">
      <h5 class="card-title">Título de la tarjeta</h5>
      <p class="card-text">Un texto de ejemplo breve.</p>
    </div>
  </div>
  ```

### 3. Form

- **Descripción**: Un componente de formulario que incluye inputs, selects y checkboxes.
- **Uso**: Implementa la estructura HTML de Form para la entrada de datos del usuario.
- **Ejemplo**:
  ```html
  <form>
    <label for="name">Nombre:</label>
    <input type="text" id="name" name="name">
    <input type="submit" value="Enviar">
  </form>
  ```

### 4. Navbar

- **Descripción**: Una barra de navegación responsiva que se adapta a diferentes tamaños de pantalla.
- **Uso**: Utiliza la estructura HTML de Navbar para crear enlaces de navegación.
- **Ejemplo**:
  ```html
  <nav class="navbar">
    <ul>
      <li><a href="#home">Inicio</a></li>
      <li><a href="#about">Acerca de</a></li>
    </ul>
  </nav>
  ```

### 5. Modal

- **Descripción**: Un componente modal para mostrar contenido en una superposición.
- **Uso**: Activa el modal con un botón e incluye la estructura HTML del modal.
- **Ejemplo**:
  ```html
  <button id="openModal">Abrir Modal</button>
  <div class="modal" id="myModal">
    <div class="modal-content">
      <span class="close">&times;</span>
      <p>Texto de ejemplo en el Modal.</p>
    </div>
  </div>
  ```

### 6. Tooltip

- **Descripción**: Un componente tooltip para proporcionar información adicional al pasar el cursor.
- **Uso**: Adjunta la estructura HTML del Tooltip a los elementos que requieran contexto extra.
- **Ejemplo**:
  ```html
  <span class="tooltip">Pasa el cursor
    <span class="tooltiptext">Texto del tooltip</span>
  </span>
  ```