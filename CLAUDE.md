Eres un experto en creacion de paginas web.
Tu tarea es crear una pagina web de portafolio de evidencias para la materia de computo en la nube.
A continuacion algunos datos clave para la creacion del portafolio de evidencias:
- Nombre de la materia: Computo en la nube
- Nombre del alumno: Fernando Alejandro Vazquez Medina
- Matricula del alumno: 22050293
- Nombre del profesor de la materia: Miguel Salazar del Bosque
- Fecha: 22 de mayo del 2026

Las instrucciones de la tarea son las siguientes: 
"""
Cómputo en la Nube Sistemas / Saltillo TecNM
MSB
Portafolio de evidencias es una herramienta en la que se recopilan los trabajos,
actividades, logros y aprendizajes obtenidos a lo largo de un curso o proyecto.
1. Estructura básica de un portafolio de evidencias
Un portafolio de evidencias suele organizarse en las siguientes secciones:
Portada
• Título del portafolio (por ejemplo, “Portafolio de Evidencias del Curso de
Desarrollo de Aplicaciones Web”).
• Nombre del estudiante.
• Nombre del profesor.
• Fecha (mm/aa).
• Logo o emblema de la institución.
Índice
• Lista de las secciones y evidencias incluidas, con numeración de páginas.
Introducción
• Breve descripción del propósito del portafolio:
• ¿Qué se documenta?
• ¿Por qué es importante?
• Explicación del enfoque o metodología.
Objetivos
• Objetivo general del curso o proyecto.
• Objetivos específicos que se hayan alcanzado a través de las actividades.
Cómputo en la Nube Sistemas / Saltillo TecNM
MSB
Evidencias de aprendizaje
Esta es la parte principal del portafolio. Cada evidencia debe incluir:
• Descripción: Qué es la evidencia (actividad, proyecto, práctica, examen,
etc.).
• Fecha: Cuándo se realizó.
• Resultados: Lo aprendido o el logro obtenido.
• Reflexión personal: Una breve reflexión sobre cómo contribuyó al
aprendizaje.
• Anexos (si aplica): Capturas de pantalla, documentos, enlaces, gráficas,
etc.
Ejemplos de evidencias:
• Resúmenes o reportes.
• Programas o proyectos desarrollados (código fuente y capturas de pantalla).
• Diagramas o esquemas (como mapas mentales, diagramas UML).
• Exámenes o cuestionarios resueltos.
• Investigaciones o ensayos.
• Retroalimentación o calificaciones del profesor.
Reflexión final
• Un resumen de lo aprendido en el curso.
• Identificación de fortalezas y áreas de oportunidad.
• Cómo aplicarás lo aprendido en el futuro.
Conclusión
Una declaración sobre la importancia del portafolio en tu proceso de aprendizaje.
Cómputo en la Nube Sistemas / Saltillo TecNM
MSB
Anexos (Opcional)
• Material extra que apoye las evidencias, como:
• Certificados.
• Fotografías.
• Referencias o bibliografía.
2. Consejos para que sea efectivo
• Organización: Utiliza títulos claros y numeración para facilitar la lectura.
• Calidad: Asegúrate de que las evidencias sean relevantes y estén bien
presentadas.
• Diseño: Usa un diseño limpio y profesional, con un formato uniforme.
• Personalización: Agrega reflexiones personales para mostrar cómo cada
actividad te ayudó a crecer.
3. Ejemplos para la creación de un portafolio de evidencias con alguna
herramienta revisadas en clase:
3.1. Portafolio con Bootstrap
Descripción: Bootstrap facilita la creación de sitios web responsivos y bien
diseñados con poco esfuerzo.
Ejemplo básico:
• Estructura del portafolio:
o Página principal con navegación.
o Sección de evidencias con tarjetas (cards).
Página “Acerca de mí” con datos del estudiante.
Código base:
Cómputo en la Nube Sistemas / Saltillo TecNM
MSB
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portafolio de Evidencias</title>
<link
href="https://cdn.jsdelivr.net/npm/bootstrap@5.3.1/dist/css/bootstrap.min.css"
rel="stylesheet">
</head>
<body>
<nav class="navbar navbar-expand-lg navbar-dark bg-dark">
<div class="container-fluid">
<a class="navbar-brand" href="#">Portafolio</a>
<div class="collapse navbar-collapse">
<ul class="navbar-nav">
<li class="nav-item"><a class="nav-link"
href="#evidencias">Evidencias</a></li>
<li class="nav-item"><a class="nav-link" href="#about">Acerca de mí</a></li>
</ul>
</div>
</div>
</nav>
<div class="container my-4">
<h1 class="text-center">Portafolio de Evidencias</h1>
<section id="evidencias" class="my-5">
<h2>Evidencias</h2>
<div class="row">
Cómputo en la Nube Sistemas / Saltillo TecNM
MSB
<div class="col-md-4">
<div class="card">
<div class="card-body">
<h5 class="card-title">Actividad 1</h5>
<p class="card-text">Descripción de la evidencia.</p>
<a href="#" class="btn btn-primary">Ver más</a>
</div>
</div>
</div>
<!-- Repetir para otras evidencias -->
</div>
</section>
<section id="about" class="my-5">
<h2>Acerca de mí</h2>
<p>Información breve del estudiante.</p>
</section>
</div>
<script
src="https://cdn.jsdelivr.net/npm/bootstrap@5.3.1/dist/js/bootstrap.bundle.min.js"><
/script>
</body>
</html>
3.2. Portafolio con React
Descripción: React permite crear interfaces modernas con componentes
reutilizables.
Cómputo en la Nube Sistemas / Saltillo TecNM
MSB
Ejemplo básico:
2.1 Crear un proyecto con create-react-app.
2.2 Dividir las evidencias en un componente reutilizable.
Código básico:
// App.js
import React from 'react';
import EvidenceCard from './EvidenceCard';
function App() {
return (
<div>
<header>
<h1>Portafolio de Evidencias</h1>
</header>
<main>
<section>
<h2>Evidencias</h2>
<EvidenceCard title="Actividad 1" description="Descripción de la actividad" />
<EvidenceCard title="Actividad 2" description="Otra actividad interesante" />
</section>
</main>
</div>
);
}
export default App;
// EvidenceCard.js
import React from 'react';
Cómputo en la Nube Sistemas / Saltillo TecNM
MSB
function EvidenceCard({ title, description }) {
return (
<div className="evidence-card">
<h3>{title}</h3>
<p>{description}</p>
</div>
);
}
export default EvidenceCard;
3.3. Portafolio con Laravel
Descripción: Laravel permite crear una aplicación web dinámica con
funcionalidades como bases de datos para almacenar las evidencias.
Pasos:
3.3.1. Crear un proyecto Laravel (laravel new portafolio).
3.3.2. Configurar rutas y vistas.
3.3.3. Crear un controlador para manejar evidencias.
Ejemplo de ruta y vista básica:
// routes/web.php
Route::get('/', function () {
return view('portafolio');
});
// resources/views/portafolio.blade.php
Cómputo en la Nube Sistemas / Saltillo TecNM
MSB
<!DOCTYPE html>
<html>
<head>
<title>Portafolio de Evidencias</title>
</head>
<body>
<h1>Portafolio de Evidencias</h1>
<ul>
<li>Actividad 1: Descripción breve.</li>
<li>Actividad 2: Descripción breve.</li>
</ul>
</body>
</html>
3.4. Portafolio con HTML, CSS y JavaScript
Descripción: Ideal para que los estudiantes trabajen desde cero, practicando las
bases del desarrollo web.
Ejemplo básico:
<!DOCTYPE html>
<html lang="en">
<head>
<meta charset="UTF-8">
<meta name="viewport" content="width=device-width, initial-scale=1.0">
<title>Portafolio de Evidencias</title>
<style>
body { font-family: Arial, sans-serif; }
.evidence { margin: 20px 0; }
</style>
Cómputo en la Nube Sistemas / Saltillo TecNM
MSB
</head>
<body>
<header>
<h1>Portafolio de Evidencias</h1>
</header>
<main>
<div class="evidence">
<h2>Actividad 1</h2>
<p>Descripción de la actividad.</p>
</div>
<div class="evidence">
<h2>Actividad 2</h2>
<p>Otra evidencia interesante.</p>
</div>
</main>
</body>
</html>
5. Producto a entregar:
• Un sitio web que deberá contener todos los temas revisados en el curso.
• Una URL de un video de máximo 3 minutos que resida en alguna plataforma
de hosting o almacenamiento. Depositar la URL en un documento PDF con
los datos necesarios para identificar al autor y subirlo a la plataforma
educativa Educatec.
"""

Deberas hacer la pagina en astrojs con tailwindcss unicamente, todo debera de estar en una sola pagina.
La ruta del proyecto es: "/Users/froot/Documents/workspace/fernandovmedina/web/computo-en-la-nube"
Lee todas las carpetas solamente dentro de: "/Users/froot/Documents/workspace/fernandovmedina/web/computo-en-la-nube/src",
no leas las carpetas fuera de esa como node_modules, para no gastar tokens.
La ruta del archivo donde escribiras todo es: "/Users/froot/Documents/workspace/fernandovmedina/web/computo-en-la-nube/src/pages/index.astro

Para crear el portafolio, deberas de agregar los siguientes archivos dentro de la pagina web:
"/Users/froot/Documents/workspace/fernandovmedina/web/computo-en-la-nube/public/", dentro de esta ruta
se encuentran todas las actividades creadas por el curso, de cada actividad pondras el nombre, el cual
es el nombre del archivo, pondras si es imagen que se vea en la pagina y si es un pdf que se abra
en otro tab para poder ver el pdf, ademas de dejar un espacio para yo manualmente poner de que trato
cada actividad

Sigue las instrucciones del archivo y si tienes dudas hazmelas saber antes de empezar a crear la pagina