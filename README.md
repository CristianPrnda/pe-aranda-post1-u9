# penaranda-post1-u9

**Patrones de Diseño de Software — Unidad 9: Pruebas Unitarias y de Integración**  
**Estudiante:** Cristian Alonso Peñaranda Parra — 02230131010  
**Programa:** Ingeniería de Sistemas — UDES  
**Año:** 2026

---

## Descripción

Microservicio de gestión de productos construido con Spring Boot 3.3.x que implementa una suite completa de pruebas unitarias con JUnit 5 y Mockito. El proyecto cubre escenarios exitosos (happy path), casos negativos, pruebas parametrizadas y verificación avanzada con `ArgumentCaptor`.

---

## Tecnologías

- Java 21
- Spring Boot 3.3.4
- Spring Data JPA + H2 (in-memory)
- Lombok
- JUnit 5 + Mockito (via `spring-boot-starter-test`)
- Maven 3.8+

---

## Estructura del Proyecto

```
src/
├── main/
│   └── java/com/universidad/productosservice/
│       ├── ProductosServiceApplication.java
│       ├── domain/
│       │   └── Producto.java              ← Entidad JPA
│       ├── repository/
│       │   └── ProductoRepository.java    ← JpaRepository
│       ├── service/
│       │   ├── ProductoService.java       ← Interfaz
│       │   └── ProductoServiceImpl.java   ← Implementación con validaciones
│       └── controller/
│           └── ProductoController.java    ← REST Controller
└── test/
    └── java/com/universidad/productosservice/
        └── service/
            └── ProductoServiceImplTest.java  ← Suite de pruebas (9 tests)
```

---

## Pruebas Implementadas

| # | Método de prueba | Tipo | Descripción |
|---|---|---|---|
| 1 | `crear_datosValidos_retornaProductoGuardado` | Happy path | Verifica creación exitosa y llamada a `save()` |
| 2 | `buscarPorId_existente_retornaProducto` | Happy path | Retorna producto cuando existe |
| 3 | `buscarPorId_noExistente_lanzaRuntimeException` | Negativo | Lanza excepción si el id no existe |
| 4 | `crear_nombreInvalido_lanzaIllegalArgumentException` | Parametrizado | Cubre null, vacío, espacios, tab, newline |
| 5 | `crear_precioInvalido_lanzaIllegalArgumentException` | Parametrizado | Cubre 0.0, -1.0, -100.0, -0.01 |
| 6 | `crear_stockNegativo_lanzaIllegalArgumentException` | Negativo | Stock < 0 lanza excepción |
| 7 | `crear_nombreConEspacios_guardaNombreNormalizado` | ArgumentCaptor | Verifica que `strip()` se aplica antes de persistir |
| 8 | `eliminar_productoExistente_llamaDeleteById` | Verificación | Confirma que `findById` y `deleteById` son llamados exactamente una vez |
| 9 | `eliminar_productoNoExistente_lanzaRuntimeException` | Negativo | Nunca llama `deleteById` si el producto no existe |
| 10 | `actualizarStock_valido_retornaProductoActualizado` | Happy path | Actualiza correctamente el stock |
| 11 | `actualizarStock_stockNegativo_lanzaIllegalArgumentException` | Negativo | Stock negativo en actualización lanza excepción |

---

## Cómo ejecutar

### Requisitos previos
- JDK 21 instalado y en el PATH
- Maven 3.8+ instalado

### Compilar el proyecto
```bash
mvn compile
```

### Ejecutar todas las pruebas
```bash
mvn test
```

### Resultado esperado
```
[INFO] Tests run: 11, Failures: 0, Errors: 0, Skipped: 0
[INFO] BUILD SUCCESS
```

---

## Evidencia de Pruebas

> *(Agregar captura de pantalla del resultado de `mvn test` con BUILD SUCCESS aquí)*

![Pruebas en verde](screenshots/mvn-test-success.png)

---

## Endpoints REST disponibles

| Método | Ruta | Descripción |
|--------|------|-------------|
| POST | `/api/productos` | Crear producto |
| GET | `/api/productos/{id}` | Buscar por ID |
| PATCH | `/api/productos/{id}/stock` | Actualizar stock |
| DELETE | `/api/productos/{id}` | Eliminar producto |
