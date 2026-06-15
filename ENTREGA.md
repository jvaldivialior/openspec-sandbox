# Entrega — Ejercicio OpenSpec Sandbox

## 1. Evidencia de instalación

**openspec --version:**
```
1.4.1
```

**Estructura del proyecto (tree /F openspec):**
```
C:\USERS\JAIR.VALDIVIA\OPENSPEC-SANDBOX\OPENSPEC
├── config.yaml
├── changes
│   └── archive
└── specs
```

---

## 2. Parte A — Los 3 Pilares

*Micro-tarea:* Generador de slugs — convierte un título como 
"Mi Título Aquí" en "mi-titulo-aqui"

*Pilar 1 — Herramienta:* Claude  
¿Por qué esta y no otra? Es el copiloto que más he usado en 
el curso y con el que me siento más cómodo trabajando.

*Pilar 2 — Contexto:* Lenguaje JavaScript.  
Aporté: el nombre de la función, ejemplos claros de entrada 
y salida, y las reglas de transformación (acentos, ñ, 
caracteres especiales).  
Omití conscientemente: la librería a usar y si era para 
Node.js o browser, porque no era relevante para esta función.

*Pilar 3 — Prompt:* Estructurado con rol, reglas claras y 
ejemplos concretos. Sin pedir explicación, solo la función.

Prompt utilizado:
Eres un desarrollador JavaScript.

Escribe una función llamada generateSlug que reciba un string 
y devuelva su versión slug.

Reglas:
- Convertir a minúsculas
- Reemplazar espacios por guiones
- Eliminar acentos (á→a, é→e, í→i, ó→o, ú→u)
- Convertir ñ → n
- Eliminar cualquier carácter que no sea letra, número o guión

Ejemplos:
- "Mi Título Aquí" → "mi-titulo-aqui"
- "Diseño Industrial" → "diseno-industrial"

Devuelve solo la función, sin explicación.

*Resultado:* Funcionó a la primera sin necesidad de iterar.  
Una mejora: agregar un ejemplo con números en el input, 
como "Sesión 2 — AI4Devs" → "sesion-2-ai4devs", para 
confirmar que los números no se eliminan.

---

## 3. Tres observaciones

1. Cuando instalas OpenSpec, te pregunta qué copiloto usas 
— y según tu respuesta, crea carpetas diferentes. Por ejemplo, 
si eliges Claude, genera la carpeta `.claude/`. No es una 
herramienta genérica; se acomoda a cómo ya estás trabajando.

2. Los cambios no desaparecen cuando terminas de trabajar 
en ellos. La carpeta `changes/archive/` guarda el historial 
de todo lo que se hizo. Es como tener una bitácora automática 
de qué se cambió y cuándo.

3. El archivo `config.yaml` es donde le explicas al copiloto 
cómo es tu proyecto — tu tecnología, tus reglas, tu forma de 
trabajar. Lo escribes una vez y ya no tienes que repetírselo 
en cada conversación. Es como dejarle un manual de 
introducción para que siempre tenga el contexto listo.