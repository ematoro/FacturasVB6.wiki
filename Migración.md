Temas relacionados a tareas de mantenimiento correctivo y evolutivo de sistemas legacy en VB6:
* Análisis de código heredado.
* Mejores prácticas de desarrollo en entornos antiguos.
* Uso de formularios, controles ActiveX, y acceso a bases de datos (ADO, DAO, RDO).
* Problemas comunes: `crystl32.ocx`, referencias rotas, compatibilidad con sistemas operativos modernos (Windows 10/11).
* Uso de herramientas de desarrollo como **MZ-Tools**, **CodeSmart**, etc.

Temas relacionados con migración de código legacy VB6:

* Estrategias de migración: rehosting, reengineering, reemplazo total, wrappers.
* Herramientas: **Upgrade Wizard (Microsoft)**, **ArtinSoft (ahora Mobilize.Net)**, **VB Migration Partner**, **VB6Porter**, y herramientas internas.
* Evaluación de equivalencias en .NET: formularios, clases, módulos, y lógica de negocio.
* Propuestas alternativas: migración a **C#**, **VB.NET**, **Avalonia**, **Blazor**, **JavaScript SPA**, **Odoo**, o plataformas **low-code/meta**.
* Separación de capas (UI, lógica, acceso a datos) como paso previo a migrar.

---

### 🔄 Enfoques comunes de migración

| Estrategia             | Descripción                                                          | Pros                                          | Contras                                             |
| ---------------------- | -------------------------------------------------------------------- | --------------------------------------------- | --------------------------------------------------- |
| **Reescritura total**  | Desarrollar la app desde cero en otra tecnología                     | Código limpio, diseño moderno                 | Costosa, requiere mucho testing                     |
| **Migración asistida** | Usar herramientas automáticas o semiautomáticas para traducir a .NET | Ahorra tiempo inicial, mantiene lógica        | Puede generar código ilegible o difícil de mantener |
| **Encapsulado (wrap)** | Encapsular componentes VB6 como COM e integrarlos en una app nueva   | Evolución gradual, útil para módulos estables | Mezcla tecnologías, complejidad en el mantenimiento |
| **Rehosting**          | Ejecutar VB6 sin modificar, en contenedores o VMs                    | Rápido, conserva comportamiento exacto        | No resuelve obsolescencia, no escalable             |

---

### 🛠 Herramientas útiles

* **VB6Porter**: Analiza y exporta formularios y código a otras plataformas.
* **twinBASIC**: Lenguaje compatible con VB6 moderno, puede ser una evolución parcial.
* **Avalonia Visual Basic 6**: POC de entorno similar a VB6 con XAML y .NET moderno.
* **SharpDevelop / VS Code**: Para migrar lógicas a C# o VB.NET.

---