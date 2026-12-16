# Laboratorio #6 — Estructuras de Control en Java

## Encabezado

**Materia:** Desarrollo Web | **Lab:** #6 | **Módulo:** 3 | **Modalidad:** Individual | **Duración:** 60-90 min

**Repositorio base:** https://github.com/SarmientoEdu/Laboratorio6-java (rama main)

## Objetivos

Al finalizar el laboratorio el estudiante podrá:

1. Implementar estructuras if/else if/else y switch para tomar decisiones en Java.
2. Construir ciclos while, do-while y for para procesar datos en repetición.
3. Aplicar try/catch/finally para capturar y tratar errores en tiempo de ejecución.
4. Seguir el flujo Git profesional: fork, rama, commits, Pull Request.

## Requisitos previos

- Java JDK instalado y en el PATH.
- Git instalado y configurado.
- Cuenta activa en GitHub.
- Haber visto Módulo 2 §2.9 (JOptionPane y BufferedReader).

## Restricciones

Está **prohibido** usar en este laboratorio:

- `ArrayList`, `HashMap` u otras colecciones de Java.
- `Scanner` para entrada de datos (no visto aún).
- Expresiones lambda o Streams (Java 8+).
- Librerías externas no incluidas en el JDK estándar.
- Resultados escritos a mano (hardcode) para pasar el autograde: el sistema prueba múltiples semillas.
- Modificar el archivo `autograde.java` o el workflow `.github/workflows/autograde.yml`.
- Código generado íntegramente por IA sin comprensión propia.

> Si tienes dudas sobre si algo está permitido, consulta al profesor **antes** de usarlo.

## Flujo Git

Sigue **exactamente** estos pasos. Cada acción en GitHub/terminal es obligatoria.

### Paso 1 — Fork del repositorio

1. Ve a https://github.com/SarmientoEdu/Laboratorio6-java
2. Haz clic en **Fork** (esquina superior derecha).
3. Deja la configuración por defecto y confirma. Ahora tienes tu copia en `https://github.com/<tu-usuario>/Laboratorio6-java`.

### Paso 2 — Habilitar GitHub Actions en tu fork

1. En tu fork ve a la pestaña **Actions**.
2. Haz clic en **I understand my workflows, go ahead and enable them**.

### Paso 3 — Clonar el repositorio

```bash
git clone https://github.com/<tu-usuario>/Laboratorio6-java.git
cd Laboratorio6-java
```

### Paso 4 — Configurar identidad Git (solo si no lo hiciste antes)

```bash
git config --global user.name "Apellido Nombre"
git config --global user.email "tu-correo@universidad.edu"
```

### Paso 5 — Crear tu rama de trabajo

El nombre de la rama debe seguir el formato `lab6-apellido-nombre` (todo en minúsculas, sin tildes).

```bash
git checkout -b lab6-tunombre
# Ejemplo: git checkout -b lab6-gonzalez-maria
```

### Paso 6 — Commits por ejercicio

Después de completar **cada ejercicio** realiza un commit con el prefijo indicado:

| Ejercicio | Prefijo del commit |
| --- | --- |
| Ejercicio 1 | `ej1: descripción breve` |
| Ejercicio 2 | `ej2: descripción breve` |
| Ejercicio 3 | `ej3: descripción breve` |
| Ejercicio 4 | `ej4: descripción breve` |
| Ejercicio 5 | `ej5: descripción breve` |

Ejemplo:

```bash
git add src/Ejercicio1.java imagenes/ej1_captura.png
git commit -m "ej1: calculadora de descuentos con if-else"
```

> Mínimo de tiempo entre el primer y el último commit: **25 minutos**. Commits muy rápidos activan una alerta de plagio.

### Paso 7 — Subir tu rama

```bash
git push origin lab6-tunombre
```

### Paso 8 — Abrir un Pull Request

1. Ve a tu fork en GitHub. Aparecerá el aviso *"Your branch has recent pushes"* → haz clic en **Compare & pull request**.
2. Verifica que la **base** sea `SarmientoEdu/Laboratorio6-java` → `main`.
3. Título: `[Lab6] Apellido, Nombre — Cédula`
4. En la descripción responde: ¿cuál ejercicio te costó más y por qué?
5. Haz clic en **Create pull request**.

> **Los PR no se fusionan.** Solo sirven como entrega. No los cierres.

### Paso 9 — Capturas de pantalla

Por cada ejercicio sube **una captura de la consola** con el resultado a la carpeta `imagenes/` antes del commit correspondiente. Formato: `ej1_resultado.png`, `ej2_resultado.png`, etc. Resolución mínima: 800 × 400 px.

## Ejercicios

Cada ejercicio usa una **semilla** derivada de los **últimos 3 dígitos de tu número de cédula**. Con esa semilla se generan tus datos personales. El autograde probará el programa con 15 semillas distintas.

---

## Ejercicio 1 — Clasificador de Temperatura con `if/else if/else` (20 pts)

**Archivo:** `src/Ejercicio1.java`

Escribe un programa que lea una temperatura en grados Celsius (número decimal con `JOptionPane`) y clasifique el clima según la siguiente tabla:

| Temperatura (°C) | Clasificación |
| --- | --- |
| < 0 | Congelante |
| 0 – 9.99 | Frío |
| 10 – 19.99 | Fresco |
| 20 – 29.99 | Templado |
| 30 – 39.99 | Caluroso |
| ≥ 40 | Peligroso |

La temperatura de tu semilla se calcula así:

```
base = (semilla % 60) - 10          // rango: -10 a 49
temp = base + (semilla % 7) * 0.5   // ajuste decimal
```

**Formato de salida exacto** (JOptionPane de mensaje):

```
Temperatura: XX.X °C
Clasificacion: Caluroso
Computadora: <nombre-PC> | Fecha: YYYY-MM-DD HH:MM:SS
```

> Reemplaza `XX.X` con el valor real. No imprimas tildes en la clasificación.

---

## Ejercicio 2 — Calculadora de Descuentos con `switch` (20 pts)

**Archivo:** `src/Ejercicio2.java`

Una tienda ofrece descuentos según la categoría del producto. Usa `switch` para determinarlo.

| Código | Categoría | Descuento |
| --- | --- | --- |
| 1 | Electrónica | 10 % |
| 2 | Ropa | 15 % |
| 3 | Alimentos | 5 % |
| 4 | Muebles | 20 % |
| otro | No aplica | 0 % |

Datos de tu semilla:

```
precio   = 10.0 + (semilla % 90) + (semilla % 11) * 0.5    // $10.00 – $99.50
codigo   = (semilla % 5) + 1                                // 1–5
```

**Fórmula:**

```
descuento_monto = precio * (descuento_pct / 100.0)
precio_final    = precio - descuento_monto
```

**Formato de salida exacto:**

```
Precio original : $ XX.XX
Descuento (XX%) : $ XX.XX
Precio final    : $ XX.XX
Computadora: <nombre-PC> | Fecha: YYYY-MM-DD HH:MM:SS
```

> Tolerancia aceptada en dinero: ±0.01.

---

## Ejercicio 3 — Suma de Serie con `while` (15 pts)

**Archivo:** `src/Ejercicio3.java`

Calcula la suma de los primeros **N** múltiplos de **K**, donde:

```
N = 5 + (semilla % 10)     // 5 – 14
K = 2 + (semilla % 8)      // 2 – 9
```

Serie: K, 2K, 3K, … N·K

**Formato de salida exacto:**

```
Serie: K, 2K, 3K, ... (N terminos)
Suma total: XXXX
Computadora: <nombre-PC> | Fecha: YYYY-MM-DD HH:MM:SS
```

Ejemplo con N=5, K=3:

```
Serie: 3, 6, 9, 12, 15 (5 terminos)
Suma total: 45
Computadora: LAPTOP-01 | Fecha: 2025-11-16 10:30:00
```

---

## Ejercicio 4 — Validador de Contraseña con `do-while` (15 pts)

**Archivo:** `src/Ejercicio4.java`

Usa `do-while` para pedir una contraseña al usuario (con `JOptionPane`) **hasta** que cumpla todas las reglas:

- Mínimo **8 caracteres**.
- Al menos **un dígito** (0-9).
- Al menos **una letra mayúscula** (A-Z).

Mostrará con `JOptionPane` el mensaje de error correspondiente (el primer requisito que falle) si no cumple, o `Contrasena aceptada` si es válida.

> **Nota para el autograde:** el sistema simulará intentos con contraseñas inválidas y luego una válida derivada de la semilla.

**Formato del mensaje de éxito:**

```
Contrasena aceptada
Intentos realizados: X
Computadora: <nombre-PC> | Fecha: YYYY-MM-DD HH:MM:SS
```

---

## Ejercicio 5 — Tabla de Multiplicar con `for` y Manejo de Excepciones (30 pts)

**Archivo:** `src/Ejercicio5.java`

Muestra la tabla de multiplicar de un número **M** desde 1 hasta **L**, leyendo M con `JOptionPane` (tipo texto). Aplica manejo de excepciones:

- Si el usuario ingresa un valor no numérico → captura `NumberFormatException` e imprime `Error: entrada no numerica`.
- Si M está fuera del rango \[1, 20\] → lanza y captura una excepción con mensaje `Error: numero fuera de rango [1-20]`.
- En el bloque `finally` siempre imprime: `Proceso finalizado`.

Datos de tu semilla:

```
M = 2 + (semilla % 19)   // 2 – 20
L = 5 + (semilla % 8)    // 5 – 12
```

**Formato de salida normal (JOptionPane de mensaje):**

```
Tabla del M
M x 1  = M
M x 2  = 2M
...
M x L  = resultado
Proceso finalizado
Computadora: <nombre-PC> | Fecha: YYYY-MM-DD HH:MM:SS
```

**Formato de salida con error:**

```
Error: entrada no numerica
Proceso finalizado
Computadora: <nombre-PC> | Fecha: YYYY-MM-DD HH:MM:SS
```

## Rúbrica

| Criterio | Puntos | Descripción |
| --- | --- | --- |
| **Ej 1 — if/else if/else** | 20 | Salida exacta, lógica correcta con semilla, captura de temperatura |
| **Ej 2 — switch** | 20 | Salida exacta, descuento correcto ±0.01, caso default |
| **Ej 3 — while** | 15 | Serie correcta, suma correcta, formato exacto |
| **Ej 4 — do-while** | 15 | Ciclo hasta contraseña válida, mensajes correctos |
| **Ej 5 — for + excepciones** | 30 | Tabla correcta, manejo NumberFormatException, rango, finally |
| **Git** | *(incluido)* | Mínimo 5 commits con prefijos, rama correcta, PR abierto |
| **Capturas** | *(incluido)* | 5 imágenes en `imagenes/` con resolución ≥ 800×400 |
| **TOTAL** | **100** |  |

> La nota mínima para aprobar el autograde es **60/100**. Si obtienes menos de 60, el job de GitHub Actions marcará el PR como fallido.

### Notas importantes

- El autograde ejecuta tu código con **15 semillas diferentes**. No puedes adivinar todos los valores.
- La nota de Git se deduce si: la rama no tiene el formato correcto, hay menos de 5 commits, o no existe el PR.
- Las capturas se validan en cantidad y extensión de archivo; si faltan, se descuenta del ejercicio correspondiente.

## Autograde

Cuando haces push o abres un PR, el workflow `.github/workflows/autograde.yml` se ejecuta automáticamente.

### Dónde ver el resultado

1. Ve a la pestaña **Actions** en tu fork.
2. Haz clic en la ejecución más reciente.
3. Abre el job **autograde**.
4. Al final verás el **Job Summary** con tu nota y las observaciones.

También se generará el artefacto `resultado_autograde.json` descargable desde la misma página del job (sección *Artifacts*).

### Qué significa cada campo

| Campo | Significado |
| --- | --- |
| `nota_total` | Tu nota sobre 100 |
| `detalles[]` | Puntos obtenidos por ejercicio |
| `observacion_plagio` | NINGUNA / BAJA / MEDIA / ALTA |
| `banderas[]` | Lista de indicios detectados |
| `computadora` | Nombre de la PC donde se ejecutó |
| `fecha_ejecucion` | Fecha y hora UTC de la ejecución |

> **Importante:** `observacion_plagio` son **indicios**, no pruebas. El profesor tomará la decisión final. Una observación MEDIA o ALTA puede derivar en una defensa oral.

### Cómo mejorar tu nota

- Corrige el código, haz commit con el prefijo del ejercicio y push.
- El workflow volverá a ejecutarse automáticamente.
- El PR se actualizará con la nueva nota en el Job Summary.

## Integridad Académica

### Política de integridad académica

Este laboratorio es **individual**. Está prohibido:

- Compartir o copiar código de otro estudiante.
- Publicar tu solución en repositorios públicos durante el período de entrega.
- Usar código generado íntegramente por una IA sin comprensión ni modificación propia.
- Modificar el autograde o el workflow para alterar la nota.

Las violaciones pueden resultar en nota de cero y reporte a la dirección académica.

### Solución de problemas comunes

| Problema | Solución |
| --- | --- |
| `java: command not found` | Verifica que el JDK esté en el PATH: `java -version` |
| Actions no se ejecuta | Ve a pestaña Actions → habilita workflows en tu fork |
| `Permission denied` al push | Verifica que clonaste con HTTPS y tus credenciales de GitHub |
| Nota 0 en el autograde | Revisa que el archivo tenga el nombre exacto en `src/` |
| JOptionPane no muestra nada | Asegúrate de no ejecutar en modo headless (terminal sin GUI) |
| El workflow falla en descarga | Usa la copia local; el sistema lo indica automáticamente |

### Contacto

Si tienes preguntas sobre el laboratorio, escribe al profesor antes de la fecha límite de entrega. No se aceptan solicitudes de prórroga el día de la entrega.
