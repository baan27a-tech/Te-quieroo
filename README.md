import turtle
from random import randint, choice

# Configuración inicial
screen = turtle.Screen()
screen.bgcolor("black")
screen.title("Saturno Romántico en el Espacio 💛🪐")
screen.setup(900, 700)
screen.tracer(0)  # Para animación más suave

# Colores del planeta Saturno (aproximado real)
SATURNO_COLOR = "#e0c080"   # Beige/naranja pálido
BANDAS_COLOR = "#d4a76a"

# Palabras de amor y elementos para los "anillos"
palabras_amor = ["TE AMO", "MI AMOR", "POR SIEMPRE", "ERES MÍA", "MI CIELO", 
                 "TE QUIERO", "∞", "♥", "★", "✨", "TE ADORO", "MI VIDA"]
colores_texto = ["#ff69b4", "#ff1493", "#ff00ff", "#da70d6", "#ff69b4", "white", "#ffff00"]

# Dibujar estrellas de fondo (espacio)
estrellas = turtle.Turtle()
estrellas.hideturtle()
estrellas.speed(0)
estrellas.color("white")

for _ in range(250):
    estrellas.penup()
    x = randint(-450, 450)
    y = randint(-350, 350)
    estrellas.goto(x, y)
    estrellas.dot(randint(1, 3))

# Planeta Saturno
saturno = turtle.Turtle()
saturno.hideturtle()
saturno.speed(0)

# Dibujar el planeta con bandas
saturno.penup()
saturno.goto(0, -120)
saturno.pendown()
saturno.color(SATURNO_COLOR)
saturno.begin_fill()
saturno.circle(120)
saturno.end_fill()

# Bandas en el planeta (para que se parezca más a Saturno)
for y in range(-110, 111, 25):
    saturno.penup()
    saturno.goto(-120, y)
    saturno.pendown()
    saturno.color(BANDAS_COLOR)
    saturno.width(18)
    saturno.forward(240)
    saturno.width(1)

# Función para dibujar un "anillo" de texto
def dibujar_anillo_texto(radio, angulo_inicial=0, escala=1):
    anillo = turtle.Turtle()
    anillo.hideturtle()
    anillo.speed(0)
    
    for i in range(0, 360, 18):  # Cada \~18 grados un elemento
        angulo = i + angulo_inicial
        anillo.penup()
        anillo.goto(0, 0)
        anillo.setheading(angulo)
        anillo.forward(radio)
        
        elemento = choice(palabras_amor)
        color = choice(colores_texto)
        
        # Corazones y estrellas más grandes a veces
        tamano_fuente = 14 if elemento in ["♥", "★", "✨"] else 11
        if elemento in ["♥", "★", "✨"]:
            tamano_fuente += randint(4, 10)
        
        anillo.color(color)
        anillo.write(elemento, align="center", font=("Arial", tamano_fuente, "bold"))
    
    return anillo

# Crear varios anillos concéntricos con texto
anillo1 = dibujar_anillo_texto(180, 0)
anillo2 = dibujar_anillo_texto(220, 15, 1.2)
anillo3 = dibujar_anillo_texto(260, 30)

# Pequeña animación: rotar los anillos lentamente
def animar():
    anillo1.right(0.3)
    anillo2.right(-0.4)
    anillo3.right(0.25)
    screen.update()
    screen.ontimer(animar, 50)  # cada 50ms

# Título romántico
titulo = turtle.Turtle()
titulo.hideturtle()
titulo.color("pink")
titulo.penup()
titulo.goto(0, 280)
titulo.write("Te amo hasta Saturno y más allá 💕🪐", align="center", font=("Arial", 24, "bold"))

# Iniciar animación
screen.tracer(1)
animar()

screen.mainloop()
