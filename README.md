
from flask import Flask, request, jsonify
from flask_cors import CORS
import sqlite3

app = Flask(__name__)
CORS(app)

def crear_bd():

    conexion = sqlite3.connect("clientes.db")

    cursor = conexion.cursor()

    cursor.execute("""

        CREATE TABLE IF NOT EXISTS clientes(

            id INTEGER PRIMARY KEY AUTOINCREMENT,

            nombre TEXT,

            correo TEXT,

            telefono TEXT,

            mascota TEXT,

            especie TEXT,

            mensaje TEXT

        )

    """)

    conexion.commit()

    conexion.close()

crear_bd()

@app.route("/clientes", methods=["POST"])
def registrar():

    datos = request.get_json()

    conexion = sqlite3.connect("clientes.db")

    cursor = conexion.cursor()

    cursor.execute("""

        INSERT INTO clientes
        (nombre,correo,telefono,mascota,especie,mensaje)

        VALUES(?,?,?,?,?,?)

    """,(

        datos["nombre"],
        datos["correo"],
        datos["telefono"],
        datos["mascota"],
        datos["especie"],
        datos["mensaje"]

    ))

    conexion.commit()

    conexion.close()

    return jsonify({"mensaje":"Cita registrada correctamente."})

@app.route("/clientes", methods=["GET"])
def listar():

    conexion = sqlite3.connect("clientes.db")

    cursor = conexion.cursor()

    cursor.execute("SELECT * FROM clientes")

    datos = cursor.fetchall()

    conexion.close()

    lista=[]

    for fila in datos:

        lista.append({

            "id":fila[0],
            "nombre":fila[1],
            "correo":fila[2],
            "telefono":fila[3],
            "mascota":fila[4],
            "especie":fila[5],
            "mensaje":fila[6]

        })

    return jsonify(lista)

if __name__=="__main__":

    app.run(debug=True,port=5003)
/* ===========================
   CAMS VETERINARIA
=========================== */

*{
    margin:0;
    padding:0;
    box-sizing:border-box;
    font-family:'Poppins',sans-serif;
}

body{
    background:#f8fff8;
    color:#333;
}

/*=========================
        NAVBAR
==========================*/

.navbar{
    width:100%;
    background:#66BB6A;
    display:flex;
    justify-content:space-between;
    align-items:center;
    padding:18px 60px;
    position:fixed;
    top:0;
    z-index:1000;
    box-shadow:0 3px 10px rgba(0,0,0,.2);
}

.logo h1{
    color:white;
    font-size:30px;
}

.navbar ul{
    display:flex;
    list-style:none;
}

.navbar ul li{
    margin-left:30px;
}

.navbar ul li a{
    text-decoration:none;
    color:white;
    font-weight:bold;
    transition:.3s;
}

.navbar ul li a:hover{
    color:#dff7df;
}

/*=========================
        BANNER
==========================*/

.banner{
    height:100vh;
    background:linear-gradient(rgba(0,0,0,.30),
    rgba(0,0,0,.30)),
    url("https://images.unsplash.com/photo-1548199973-03cce0bbc87b")
    center/cover;
    display:flex;
    align-items:center;
    justify-content:center;
    text-align:center;
    color:white;
}

.banner-texto{
    max-width:750px;
}

.banner h2{
    font-size:30px;
    margin-bottom:15px;
}

.banner h1{
    font-size:60px;
    margin-bottom:20px;
}

.banner p{
    font-size:20px;
    margin-bottom:30px;
}

.btn{
    background:#66BB6A;
    color:white;
    padding:16px 40px;
    text-decoration:none;
    border-radius:8px;
    font-size:18px;
    transition:.3s;
}

.btn:hover{
    background:#43A047;
}

/*=========================
      TITULOS
==========================*/

.titulo{
    text-align:center;
    margin-top:80px;
    margin-bottom:50px;
    color:#2E7D32;
    font-size:40px;
}

/*=========================
      TARJETAS
==========================*/

.contenedor{
    display:flex;
    flex-wrap:wrap;
    justify-content:center;
    gap:30px;
    padding:30px;
}

.card{
    width:320px;
    background:white;
    border-radius:15px;
    overflow:hidden;
    box-shadow:0 5px 15px rgba(0,0,0,.15);
    transition:.3s;
}

.card:hover{
    transform:translateY(-10px);
}

.card img{
    width:100%;
    height:220px;
    object-fit:cover;
}

.card h3{
    text-align:center;
    margin:15px;
    color:#2E7D32;
}

.card p{
    padding:0 20px;
    text-align:center;
    margin-bottom:20px;
}

.card button{
    width:90%;
    margin:15px;
    padding:15px;
    border:none;
    background:#66BB6A;
    color:white;
    border-radius:8px;
    cursor:pointer;
    font-weight:bold;
    transition:.3s;
}

.card button:hover{
    background:#43A047;
}
/*=========================
        NOSOTROS
==========================*/

.informacion{
    background:#E8F5E9;
    padding:80px 12%;
    text-align:center;
}

.informacion h2{
    color:#2E7D32;
    font-size:40px;
    margin-bottom:25px;
}

.informacion p{
    font-size:18px;
    line-height:1.8;
    color:#555;
}

/*=========================
      MISION Y VISION
==========================*/

.mision,
.vision{
    background:#ffffff;
    padding:70px 12%;
}

.caja{
    max-width:900px;
    margin:auto;
    background:white;
    padding:40px;
    border-radius:15px;
    box-shadow:0 5px 20px rgba(0,0,0,.10);
}

.caja h2{
    text-align:center;
    color:#2E7D32;
    margin-bottom:20px;
    font-size:35px;
}

.caja p{
    text-align:center;
    font-size:18px;
    color:#555;
    line-height:1.8;
}

/*=========================
      PROMOCIONES
==========================*/

.promociones{
    background:#E8F5E9;
    padding:80px 10%;
}

.promociones h2{
    text-align:center;
    color:#2E7D32;
    margin-bottom:50px;
    font-size:40px;
}

.cards{
    display:flex;
    justify-content:center;
    flex-wrap:wrap;
    gap:30px;
}

.promo{
    width:300px;
    background:white;
    border-radius:15px;
    padding:30px;
    text-align:center;
    box-shadow:0 5px 15px rgba(0,0,0,.12);
    transition:.3s;
}

.promo:hover{
    transform:translateY(-8px);
}

.promo h3{
    color:#2E7D32;
    margin-bottom:15px;
}

.promo p{
    color:#555;
    font-size:17px;
}

/*=========================
        CONTACTO
==========================*/

#contacto{
    padding:80px 12%;
    background:white;
}

#contacto h2{
    text-align:center;
    color:#2E7D32;
    margin-bottom:40px;
    font-size:40px;
}

form{
    max-width:700px;
    margin:auto;
}

form input,
form textarea{

    width:100%;
    padding:15px;
    margin-bottom:20px;

    border:2px solid #C8E6C9;

    border-radius:10px;

    font-size:16px;

    outline:none;

}

form input:focus,
form textarea:focus{

    border-color:#66BB6A;

}

form button{

    width:100%;

    padding:18px;

    background:#66BB6A;

    color:white;

    border:none;

    border-radius:10px;

    font-size:18px;

    cursor:pointer;

    transition:.3s;

}

form button:hover{

    background:#43A047;

}

/*=========================
        FOOTER
==========================*/

footer{

    background:#2E7D32;

    color:white;

    text-align:center;

    padding:35px;

}

footer h3{

    margin-bottom:10px;

}

footer p{

    margin-top:8px;

}
/*=========================
        ANIMACIONES
==========================*/

html{
    scroll-behavior:smooth;
}

.card,
.promo,
.caja{
    transition:all .4s ease;
}

.card:hover,
.promo:hover,
.caja:hover{
    transform:translateY(-8px);
    box-shadow:0 12px 25px rgba(0,0,0,.18);
}

/*=========================
      SEPARACIÓN
==========================*/

section{
    padding-top:40px;
    padding-bottom:40px;
}

h1,h2,h3{
    font-weight:700;
}

p{
    line-height:1.8;
}

/*=========================
      SCROLL
==========================*/

::-webkit-scrollbar{
    width:10px;
}

::-webkit-scrollbar-track{
    background:#E8F5E9;
}

::-webkit-scrollbar-thumb{
    background:#66BB6A;
    border-radius:10px;
}

::-webkit-scrollbar-thumb:hover{
    background:#43A047;
}

/*=========================
      RESPONSIVE
==========================*/

@media(max-width:992px){

    .navbar{

        flex-direction:column;
        padding:20px;

    }

    .navbar ul{

        flex-wrap:wrap;
        justify-content:center;
        margin-top:20px;

    }

    .navbar ul li{

        margin:10px;

    }

    .banner h1{

        font-size:45px;

    }

    .banner h2{

        font-size:24px;

    }

}

@media(max-width:768px){

    .banner{

        height:80vh;
        padding:20px;

    }

    .banner h1{

        font-size:35px;

    }

    .banner p{

        font-size:17px;

    }

    .contenedor{

        flex-direction:column;
        align-items:center;

    }

    .card{

        width:90%;

    }

    .promo{

        width:90%;

    }

    .caja{

        width:95%;

    }

}

@media(max-width:480px){

    .logo h1{

        font-size:24px;

    }

    .navbar{

        padding:15px;

    }

    .titulo{

        font-size:30px;

    }

    .banner h1{

        font-size:28px;

    }

    .banner h2{

        font-size:20px;

    }

    .banner p{

        font-size:15px;

    }

    form{

        width:100%;

    }

}

<!DOCTYPE html>
<html lang="es">

<head>

<meta charset="UTF-8">

<meta name="viewport" content="width=device-width, initial-scale=1.0">

<title>CAMS Veterinaria</title>

<link rel="stylesheet" href="estilos.css">

<link rel="preconnect" href="https://fonts.googleapis.com">

<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin>

<link href="https://fonts.googleapis.com/css2?family=Poppins:wght@300;400;500;700&display=swap" rel="stylesheet">

</head>

<body>

<header>

<nav class="navbar">

<div class="logo">

<h1>CAMS Veterinaria</h1>

</div>

<ul>

<li><a href="#inicio">Inicio</a></li>

<li><a href="#mascotas">Mascotas</a></li>

<li><a href="#servicios">Servicios</a></li>

<li><a href="#nosotros">Nosotros</a></li>

<li><a href="#mision">Misión</a></li>

<li><a href="#vision">Visión</a></li>

<li><a href="#contacto">Agenda tu cita</a></li>

</ul>

</nav>

</header>

<!-- Banner -->

<section id="inicio" class="banner">

<div class="banner-texto">

<h2>Bienvenido a CAMS Veterinaria</h2>

<h1>El mejor cuidado para tu mejor amigo</h1>

<p>

Brindamos atención veterinaria integral para perros,

gatos y otras mascotas con profesionales altamente

capacitados.

</p>

<a href="#contacto" class="btn">

Agendar cita

</a>

</div>

</section>

<!-- Mascotas -->

<section id="mascotas">

<h2 class="titulo">

Nuestras Mascotas

</h2>

<div id="listaMascotas" class="contenedor"></div>

</section>

<!-- Servicios -->

<section id="servicios">

<h2 class="titulo">

Servicios Veterinarios

</h2>

<div id="listaServicios" class="contenedor"></div>

</section>

<!-- Nosotros -->

<section id="nosotros" class="informacion">

<h2>Nosotros</h2>

<p>

En CAMS Veterinaria contamos con un equipo de médicos

veterinarios comprometidos con el bienestar animal.

Nuestra prioridad es brindar atención de calidad,

diagnósticos precisos y tratamientos efectivos para

cada mascota.

</p>

</section>

<!-- Misión -->

<section id="mision" class="mision">

<div class="caja">

<h2>Misión</h2>

<p>

Brindar servicios veterinarios integrales con calidad,

ética y compromiso, ofreciendo atención personalizada,

tecnología moderna y un trato humanizado para mejorar

la salud y calidad de vida de las mascotas.

</p>

</div>

</section>

<!-- Visión -->

<section id="vision" class="vision">

<div class="caja">

<h2>Visión</h2>

<p>

Ser reconocidos como una clínica veterinaria líder,

destacándonos por la excelencia en nuestros servicios,

la innovación y el amor por los animales,

convirtiéndonos en la mejor opción para las familias.

</p>

</div>

</section>

<!-- Promociones -->

<section class="promociones">

<h2>

Promociones

</h2>

<div class="cards">

<div class="promo">

<h3>Vacunación</h3>

<p>20% de descuento durante este mes.</p>

</div>

<div class="promo">

<h3>Baño y Peluquería</h3>

<p>Desde $35.000</p>

</div>

<div class="promo">

<h3>Consulta General</h3>

<p>Valoración médica completa.</p>

</div>

</div>

</section>

<!-- Contacto -->

<section id="contacto">

<h2>

Agenda tu cita

</h2>

<form id="formCliente">

<input
type="text"
id="nombre"
placeholder="Nombre del propietario"
required>

<input
type="email"
id="correo"
placeholder="Correo electrónico"
required>

<input
type="text"
id="telefono"
placeholder="Teléfono"
required>

<input
type="text"
id="mascota"
placeholder="Nombre de la mascota"
required>

<input
type="text"
id="especie"
placeholder="Especie"
required>

<textarea
id="mensaje"
placeholder="Motivo de la consulta"
rows="5">
</textarea>

<button type="submit">

Agendar cita

</button>

</form>

</section>

<footer>

<h3>

CAMS Veterinaria

</h3>

<p>

Cuidamos a quienes hacen parte de tu familia.

</p>

<p>

© 2026 Todos los derechos reservados.

</p>

</footer>

<script src="veterinaria.js"></script>

</body>

from flask import Flask, jsonify
from flask_cors import CORS

app = Flask(__name__)
CORS(app)

@app.route('/mascotas', methods=['GET'])
def obtener_mascotas():

    mascotas = [

        {
            "id": 1,
            "nombre": "Perros",
            "descripcion": "Atención médica, vacunas, peluquería y accesorios para perros.",
            "imagen": "https://images.unsplash.com/photo-1517849845537-4d257902454a"
        },

        {
            "id": 2,
            "nombre": "Gatos",
            "descripcion": "Consulta veterinaria, vacunas y cuidado especializado para gatos.",
            "imagen": "https://images.unsplash.com/photo-1519052537078-e6302a4968d4"
        },

        {
            "id": 3,
            "nombre": "Aves",
            "descripcion": "Revisión médica y control preventivo para aves domésticas.",
            "imagen": "https://images.unsplash.com/photo-1444464666168-49d633b86797"
        },

        {
            "id": 4,
            "nombre": "Conejos",
            "descripcion": "Consulta, nutrición y control de salud para conejos.",
            "imagen": "https://images.unsplash.com/photo-1585110396000-c9ffd4e4b308"
        },

        {
            "id": 5,
            "nombre": "Hámsters",
            "descripcion": "Atención veterinaria para pequeños roedores.",
            "imagen": "https://images.unsplash.com/photo-1425082661705-1834bfd09dca"
        }

    ]

    return jsonify(mascotas)

@app.route('/')
def inicio():
    return "<h2>Microservicio de Mascotas funcionando correctamente.</h2>"

if __name__ == '__main__':
    app.run(debug=True, port=5001)

Flask
Flask-Cors
gunicorn
from flask import Flask, jsonify
from flask_cors import CORS

app = Flask(__name__)
CORS(app)

@app.route("/")
def inicio():
    return "<h2>Microservicio de Servicios funcionando correctamente.</h2>"

@app.route("/servicios", methods=["GET"])
def obtener_servicios():

    servicios = [

        {
            "id": 1,
            "nombre": "Consulta General",
            "descripcion": "Evaluación médica completa para tu mascota.",
            "precio": "50000",
            "imagen": "https://images.unsplash.com/photo-1628009368231-7bb7cfcb0def"
        },

        {
            "id": 2,
            "nombre": "Vacunación",
            "descripcion": "Aplicación de vacunas para prevenir enfermedades.",
            "precio": "35000",
            "imagen": "https://images.unsplash.com/photo-1583337130417-3346a1be7dee"
        },

        {
            "id": 3,
            "nombre": "Desparasitación",
            "descripcion": "Protege la salud de tu mascota con tratamientos preventivos.",
            "precio": "30000",
            "imagen": "https://images.unsplash.com/photo-1517849845537-4d257902454a"
        },

        {
            "id": 4,
            "nombre": "Peluquería",
            "descripcion": "Baño, corte de pelo y limpieza especializada.",
            "precio": "45000",
            "imagen": "https://images.unsplash.com/photo-1518717758536-85ae29035b6d"
        },

        {
            "id": 5,
            "nombre": "Cirugía",
            "descripcion": "Procedimientos quirúrgicos con profesionales especializados.",
            "precio": "180000",
            "imagen": "https://images.unsplash.com/photo-1576201836106-db1758fd1c97"
        },

        {
            "id": 6,
            "nombre": "Hospitalización",
            "descripcion": "Atención permanente para mascotas que requieren observación.",
            "precio": "120000",
            "imagen": "https://images.unsplash.com/photo-1450778869180-41d0601e046e"
        }

    ]

    return jsonify(servicios)

if __name__ == "__main__":
    print("Microservicio de Servicios iniciado correctamente...")
    app.run(host="127.0.0.1", port=5002, debug=True)
// ==========================================
// CAMS VETERINARIA
// veterinaria.js
// ==========================================

// Cargar mascotas
async function cargarMascotas() {

    try {

        const respuesta = await fetch("http://127.0.0.1:5001/mascotas");

        const mascotas = await respuesta.json();

        const contenedor = document.getElementById("listaMascotas");

        contenedor.innerHTML = "";

        mascotas.forEach(mascota => {

            contenedor.innerHTML += `

                <div class="card">

                    <img src="${mascota.imagen}" alt="${mascota.nombre}">

                    <h3>${mascota.nombre}</h3>

                    <p>${mascota.descripcion}</p>

                    <button>Más información</button>

                </div>

            `;

        });

    } catch (error) {

        console.error("Error al cargar las mascotas:", error);

    }

}

// ==========================================
// Cargar servicios
// ==========================================

async function cargarServicios() {

    try {

        const respuesta = await fetch("http://127.0.0.1:5002/servicios");

        const servicios = await respuesta.json();

        const contenedor = document.getElementById("listaServicios");

        contenedor.innerHTML = "";

        servicios.forEach(servicio => {

            contenedor.innerHTML += `

                <div class="card">

                    <img src="${servicio.imagen}" alt="${servicio.nombre}">

                    <h3>${servicio.nombre}</h3>

                    <p>${servicio.descripcion}</p>

                    <button>$ ${servicio.precio}</button>

                </div>

            `;

        });

    } catch (error) {

        console.error("Error al cargar los servicios:", error);

    }

}

// ==========================================
// Registrar cita
// ==========================================

const formulario = document.getElementById("formCliente");

formulario.addEventListener("submit", async function(e){

    e.preventDefault();

    const datos = {

        nombre: document.getElementById("nombre").value,

        correo: document.getElementById("correo").value,

        telefono: document.getElementById("telefono").value,

        mascota: document.getElementById("mascota").value,

        especie: document.getElementById("especie").value,

        mensaje: document.getElementById("mensaje").value

    };

    try{

        const respuesta = await fetch("http://127.0.0.1:5003/clientes",{

            method:"POST",

            headers:{

                "Content-Type":"application/json"

            },

            body:JSON.stringify(datos)

        });

        const resultado = await respuesta.json();

        alert(resultado.mensaje);

        formulario.reset();

    }

    catch(error){

        alert("No fue posible registrar la cita.");

        console.error(error);

    }

});

// ==========================================
// Iniciar aplicación
// ==========================================

cargarMascotas();

cargarServicios();
