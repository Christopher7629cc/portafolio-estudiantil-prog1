# Taller #5 — Programación 1
## Entrada y Salida en Java

---

## 1. Datos del laboratorio

| Campo | Valor |
|---|---|
| **Materia** | Programación 1 |
| **Tema** | 2.9 Entrada y salida |
| **Subtema** | 2.9.1 Entrada con JOptionPane · 2.9.2 Salida con JOptionPane · 2.9.3 Entrada con BufferedReader · 2.9.4 Salida con BufferedReader |
| **Modalidad** | Individual |
| **Tecnología** | Java (JDK 17 o superior) |
| **Duración estimada** | 60–90 minutos de trabajo real |
| **Repositorio base** | `https://github.com/SarmientoEdu/Taller5-java` |
| **Rama de entrega** | `lab10-apellido-nombre` |
| **Entrega** | Pull Request hacia `SarmientoEdu/Taller5-java:main` |

---

## 2. Objetivos

Al finalizar este taller podrás:

1. Leer datos del usuario con `JOptionPane.showInputDialog` y con `BufferedReader`.
2. Mostrar resultados con `JOptionPane.showMessageDialog` y `System.out`.
3. Aplicar clases, objetos, métodos, constructores, getters/setters y modificadores de acceso (`public`/`private`).
4. Usar el flujo de trabajo profesional con Git y GitHub (fork, rama, commits por ejercicio, Pull Request).

---

## 3. Requisitos previos (lo que ya viste en clase)

- 2.4 Construcción de clases y objetos
  - 2.4.1 Definición de una clase
    - 2.4.1.1 Miembros de una clase
    - 2.4.1.2 Declaración de atributos
- 2.5 Métodos
  - 2.5.1 Declaración de métodos
  - 2.5.2 Paso de parámetros (por valor y por referencia)
  - 2.5.3 Tipo de retorno del método
  - 2.5.4 Método especial (constructor)
  - 2.5.5 Sobrecarga de métodos
  - 2.5.6 Métodos de seguridad (getters/setters)
- 2.6 Modificadores de acceso a los miembros de una clase
- 2.7 Declaración y creación de un objeto
- 2.8 Acceso a datos y métodos

---

## 4. Lo que NO debes usar (el autograde lo detecta automáticamente)

| Estructura prohibida | Por qué | Qué usar en su lugar |
|---|---|---|
| `Scanner` | No se ha visto en clase | `BufferedReader` o `JOptionPane` |
| `System.console()` | No se ha visto | `BufferedReader` |
| `FileReader`, `FileWriter`, `BufferedWriter` | No se ha visto | Solo `BufferedReader` para entrada por teclado |
| `ArrayList`, `HashMap`, `HashSet`, `LinkedList` | No se han visto | No se requieren en este taller |
| `extends`, `implements`, `interface`, `abstract` | No se han visto | Composición simple |
| Librerías externas | Fuera del alcance | Solo `javax.swing.JOptionPane`, `java.io.BufferedReader`, `java.io.InputStreamReader`, `java.io.IOException` |
| `try-with-resources` avanzado | No se ha visto | `try/catch` clásico si lo necesitas |
| Hardcodear resultados | No es solución real | Calcular desde la entrada |

> **Advertencia:** el autograde penaliza con −20 puntos el uso de estructuras prohibidas y marca bandera de plagio. Si dudas, pregunta al profesor.

---

## 5. Paso a paso de Git y GitHub

### 5.1 Fork del repositorio base

1. Abre `https://github.com/SarmientoEdu/Taller5-java` en tu navegador.
2. Haz clic en **Fork** (esquina superior derecha).
3. Selecciona tu cuenta como destino. Se creará `https://github.com/TU-USUARIO/Taller5-java`.

### 5.2 Habilitar GitHub Actions en tu fork

1. Ve a **Settings → Actions → General**.
2. En **Workflow permissions**, selecciona **Read repository contents and packages permissions**.
3. Guarda.

### 5.3 Clonar tu fork

    ```bash
    git clone https://github.com/TU-USUARIO/Taller5-java.git
    cd Taller5-java

### 5.4 Crear tu rama de trabajo
Sustituye apellido y nombre por los tuyos, en minúsculas y sin espacios:

    ```bash
    git checkout -b lab10-apellido-nombre

### 5.5 Configurar tu identidad
Si es la primera vez que usas Git en esta computadora:

    ```bash
    git config user.name "Tu Nombre Completo"
    git config user.email "tu-correo@ejemplo.com"

### 5.6 Commits por ejercicio
Cada ejercicio debe tener al menos un commit con prefijo claro:

    ```bash
    git commit -m "ej1: calculadora de propina con JOptionPane"
    git commit -m "ej2: promedio de tres notas con BufferedReader"
    git commit -m "ej3: área y perímetro de rectángulo con JOptionPane"
    git commit -m "ej4: conversión Celsius-Fahrenheit con BufferedReader"
    git commit -m "ej5: clase Estudiante + E/S mixta"
    git commit -m "evidencias: capturas de los 5 ejercicios y del job de Actions"
    git commit -m "informe: datos del estudiante y reflexión"
  
⚠️ Deja al menos 25 minutos entre tu primer y último commit. Si el autograde detecta menos tiempo, marcará bandera "commits muy juntos" y abrirá un issue.

### 5.7 Push
      ```bash
      git push origin lab10-apellido-nombre

### 5.8 Abrir Pull Request
Ve a tu fork en GitHub. Aparecerá un botón Compare & pull request.

Base: SarmientoEdu/Taller5-java — rama main.

Compare: TU-USUARIO/Taller5-java — rama lab10-apellido-nombre.

Agrega un título como Taller 5 — Apellido, Nombre y describe brevemente lo que hiciste.

Crea el Pull Request. No lo fusiones — solo sirve para entregar y calificar.

## 6. Ejercicios

Todos los ejercicios van en el paquete `taller5`. Los archivos ya existen como esqueleto en `src/taller5/`; solo completa las zonas `// TODO`.

> ⚠️ **Importante: métodos obligatorios**
>
> El autograde invoca por reflexión los métodos de lógica con firmas exactas (esto permite probar 15 semillas sin depender de la interfaz gráfica). Los `main` siguen siendo la parte interactiva con el usuario.
>
> **Si cambias las firmas o los nombres, no se califica la lógica.**

| Ejercicio | Métodos obligatorios |
|------------|----------------------|
| 1 | `public static double calcularPropina(double monto, double porcentaje)`<br>`public static double calcularTotal(double monto, double porcentaje)` |
| 2 | `public static double calcularPromedio(double n1, double n2, double n3)`<br>`public static String obtenerEstado(double promedio)` |
| 3 | `public static double calcularArea(double base, double altura)`<br>`public static double calcularPerimetro(double base, double altura)` |
| 4 | `public static double convertirFahrenheit(double celsius)` |
| 5 | Constructor `Estudiante(String nombre, int edad, double nota1, double nota2, double nota3)`<br>Método `public double getPromedio()` |

---

## Ejercicio 1 — Calculadora de propina (JOptionPane)

**Archivo:** `src/taller5/Ejercicio1.java`

### Enunciado

Pide al usuario el monto de la cuenta y el porcentaje de propina usando `JOptionPane.showInputDialog`.

Calcula la propina y el total.

Muestra el resultado con `JOptionPane.showMessageDialog`.

### Fórmulas

```text
propina = monto * porcentaje / 100
total = monto + propina
```

### Formato EXACTO de salida

```text
Propina: $X.XX
Total: $Y.YY
```

### Ejemplo

**Entrada**

```text
monto = 100
porcentaje = 10
```

**Salida**

```text
Propina: $10.00
Total: $110.00
```

**Tolerancia:** ±0.01

---

## Ejercicio 2 — Promedio de tres notas (BufferedReader)

**Archivo:** `src/taller5/Ejercicio2.java`

### Enunciado

Usa `BufferedReader` para leer tres notas (decimales) desde la consola.

Calcula el promedio y muestra el resultado.

Si el promedio es mayor o igual a 70, muestra **APROBADO**; si no, **REPROBADO**.

### Fórmulas

```text
promedio = (n1 + n2 + n3) / 3.0

estado = promedio >= 70
         ? "APROBADO"
         : "REPROBADO"
```

### Formato EXACTO de salida

```text
Promedio: X.XX
Estado: APROBADO
```

### Ejemplo

**Entrada**

```text
80
90
70
```

**Salida**

```text
Promedio: 80.00
Estado: APROBADO
```

**Tolerancia:** ±0.01

---

## Ejercicio 3 — Área y perímetro de un rectángulo (JOptionPane)

**Archivo:** `src/taller5/Ejercicio3.java`

### Enunciado

Pide base y altura con `JOptionPane.showInputDialog`.

Calcula área y perímetro.

Muestra el resultado con `JOptionPane.showMessageDialog`.

### Fórmulas

```text
área = base * altura

perímetro = 2 * (base + altura)
```

### Formato EXACTO de salida

```text
Área: X.XX
Perímetro: Y.YY
```

### Ejemplo

**Entrada**

```text
base = 5
altura = 3
```

**Salida**

```text
Área: 15.00
Perímetro: 16.00
```

**Tolerancia:** ±0.01

---

## Ejercicio 4 — Conversión Celsius a Fahrenheit (BufferedReader)

**Archivo:** `src/taller5/Ejercicio4.java`

### Enunciado

Lee una temperatura en Celsius con `BufferedReader`.

Convierte a Fahrenheit y muestra el resultado con `System.out.printf`.

### Fórmula

```text
F = C * 9.0 / 5.0 + 32.0
```

### Formato EXACTO de salida

```text
Fahrenheit: X.XX
```

### Ejemplos

**Entrada**

```text
0
```

**Salida**

```text
Fahrenheit: 32.00
```

**Entrada**

```text
100
```

**Salida**

```text
Fahrenheit: 212.00
```

**Tolerancia:** ±0.01

---

## Ejercicio 5 — Clase Estudiante (JOptionPane + BufferedReader)

**Archivos:**

- `src/taller5/Ejercicio5.java`
- `src/taller5/Estudiante.java`

### Enunciado

Crea una clase `Estudiante` con atributos privados:

- `nombre` (`String`)
- `edad` (`int`)
- `nota1` (`double`)
- `nota2` (`double`)
- `nota3` (`double`)

Incluye:

- Constructor
- Getters
- Setters

En `Ejercicio5` (con `main`):

- pide nombre y edad con `JOptionPane`
- pide las tres notas con `BufferedReader`
- crea un objeto `Estudiante`
- muestra el resumen final

### Fórmula

```text
promedio = (nota1 + nota2 + nota3) / 3.0
```

### Formato EXACTO de salida

```text
Nombre: [nombre]
Edad: [edad]
Promedio: X.XX
```

### Ejemplo

**Entrada**

```text
nombre = Ana
edad = 20
notas = 85, 90, 78
```

**Salida**

```text
Nombre: Ana
Edad: 20
Promedio: 84.33
```

**Tolerancia:** ±0.01

---

# 7. Evidencias requeridas

Debes subir a la carpeta `evidencias/` de tu repositorio **6 imágenes** en formato PNG o JPG, con resolución mínima de **800×600 píxeles**.

| Archivo | Contenido |
|----------|------------|
| `ej1.png` | Ejecución del ejercicio 1 mostrando la ventana de JOptionPane |
| `ej2.png` | Ejecución del ejercicio 2 en consola |
| `ej3.png` | Ejecución del ejercicio 3 |
| `ej4.png` | Ejecución del ejercicio 4 en consola |
| `ej5.png` | Ejecución del ejercicio 5 |
| `actions.png` | Captura del Job Summary de GitHub Actions con tu nota y observación |

### Regla obligatoria

Cada captura debe mostrar:

- El nombre de la computadora donde se ejecutó.
- La fecha y hora de la ejecución.

Puedes lograrlo:

- Capturando también la barra de tareas del sistema operativo.
- Ejecutando `hostname` + `date` en la terminal junto con el programa.
- Usando una captura de pantalla completa del escritorio.

---

# 8. Formato de entrega

En tu repositorio (rama `lab10-apellido-nombre`) debe haber:

```text
Taller5-java/
├── src/taller5/
├── evidencias/
│   ├── ej1.png
│   ├── ej2.png
│   ├── ej3.png
│   ├── ej4.png
│   ├── ej5.png
│   └── actions.png
├── informe.md
└── README.md
```

## Contenido obligatorio de informe.md

```markdown
# Informe — Taller #5

**Nombre completo:** [tu nombre]
**Cédula:** [ej: 8-123-4567]
**Semilla (últimos 3 dígitos):** [ej: 567]
**Rama:** lab10-apellido-nombre
**Fecha:** [YYYY-MM-DD]

## Reflexión (máximo 5 líneas)

[Qué aprendiste sobre JOptionPane, BufferedReader y el flujo Git/GitHub.]
```

> ⚠️ La cédula es crítica: el autograde la lee de `informe.md` para derivar tu semilla personal.
>
> Sin ella, la semilla por defecto es `000` y tus datos de prueba serán genéricos.

---

# 9. Rúbrica (sobre 100 puntos)

| Criterio | Puntos |
|-----------|---------|
| Ejercicio 1 — cálculos de propina y total correctos | 15 |
| Ejercicio 2 — promedio y estado correctos | 15 |
| Ejercicio 3 — área y perímetro correctos | 15 |
| Ejercicio 4 — conversión correcta | 15 |
| Ejercicio 5 — clase Estudiante, constructor, getters/setters, getPromedio | 20 |
| Uso correcto de E/S (JOptionPane y BufferedReader, no Scanner) | 10 |
| Git: rama correcta, commits con prefijo, ≥ 25 min entre primer y último commit, PR abierto | 10 |
| Evidencias e informe | 10 |
| **TOTAL** | **100** |

## Penalizaciones automáticas

- Uso de estructura prohibida: **−20 puntos**
- Modificación del workflow o del autograde: **−5 puntos** y bandera de plagio

---

# 10. Cómo leer el autograde

Después de cada push:

1. Ve a la pestaña **Actions** de tu fork.
2. Entra al último run del workflow **Autograde Taller 5**.
3. Revisa el **Job Summary**.
4. Descarga el artifact **resultado-autograde**.

Si la nota es menor a 60, el run aparecerá en rojo (es normal; corrige y vuelve a hacer push).

### Ejemplo de Job Summary

```json
{
  "nota": 85,
  "observacion_plagio": "BAJA",
  "cedula_semilla": "567",
  "rama": "lab10-perez-juan",
  "banderas": ["commits_muy_juntos:18min"],
  "detalle_ejercicios": {
    "ej1": 15,
    "ej2": 15,
    "ej3": 15,
    "ej4": 15,
    "ej5": 20,
    "git": 7,
    "evidencias": 8
  },
  "semillas_probadas": 15
}
```

---

# 11. Integridad académica

El taller es individual.

El autograde compara tu código con el de otros estudiantes usando tokens normalizados (elimina comentarios, strings y renombra variables).

### Observaciones posibles

- NINGUNA
- BAJA
- MEDIA
- ALTA

Las banderas son indicios, no pruebas, pero niveles **MEDIA** o **ALTA** implican defensa oral obligatoria.

### No se tolera

- Copiar de internet.
- Copiar de compañeros.
- Hardcodear resultados.
- Modificar el autograde o el workflow.
- Falsificar fechas de commit con `--date`.

### Banderas detectadas por el autograde

- Estructuras prohibidas (Scanner, herencia, colecciones, etc.).
- Hardcode.
- Commits insuficientes (< 4).
- Commits muy juntos (< 25 min).
- Más de un autor en los commits.
- Cédula o nombre ausente en `informe.md`.
- Autograde o workflow modificados.

---

# 12. Solución de problemas

| Problema | Causa probable | Solución |
|-----------|----------------|-----------|
| Error de compilación | Falta `package taller5;` o imports | Revisa la primera línea |
| JOptionPane no aparece | Entorno sin GUI | Ejecuta en un IDE de escritorio |
| IOException no capturada | Falta `throws IOException` | Agrégalo al `main` |
| El autograde dice que modifiqué el workflow | Editaste `.github/` o `autograde/` | `git checkout origin/main -- .github autograde` |
| El PR no se crea | Falta push o la rama está vacía | Verifica `git log` y `git push` |
| Nota 0 por ClassNotFound | Archivo o clase renombrada | Mantén los nombres exactos |
| Evidencias no válidas | Menos de 6 imágenes o resolución insuficiente | Verifica y vuelve a subir |

---

# 13. Checklist final antes de hacer el PR

- [ ] Mi rama se llama `lab10-apellido-nombre`.
- [ ] Los 6 archivos `.java` están completos y compilan.
- [ ] Uso `JOptionPane` y `BufferedReader`, nunca `Scanner`.
- [ ] Implementé los métodos obligatorios con las firmas exactas.
- [ ] `informe.md` incluye mi nombre, cédula y reflexión.
- [ ] Hay 6 imágenes en `evidencias/`, todas ≥ 800×600, con hostname y fecha visibles.
- [ ] Hay al menos 6 commits con prefijos (`ej1:`, `ej2:`, etc.).
- [ ] El tiempo entre mi primer y último commit es ≥ 25 minutos.
- [ ] No modifiqué `.github/workflows/` ni `autograde/`.
- [ ] Abrí el Pull Request hacia `SarmientoEdu/Taller5-java:main`.

---

**Éxito en tu taller. Recuerda: la meta no es solo pasar, es entender cómo se comunica un programa con el usuario.**