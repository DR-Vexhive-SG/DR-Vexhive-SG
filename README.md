# DR-Vexhive-SG

Construyo herramientas de agente y código de rendimiento: harness de agentes, kernels de GPU y el
empaquetado que hace que eso funcione fuera de macOS. Me interesa el punto donde el software deja de ser una
demo y pasa a ejecutarse en una máquina real, con dependencias reales.

## En qué estoy trabajando ahora

- **DeepSeek Harness para Linux**: la AppImage `linux-x64` (~417 MB) ya arranca la GUI y abre una sesión de
  agente; estoy cerrando el empaquetado reproducible y la conversación con el upstream para que el target
  de Linux deje de ser un fork.
- **Portabilidad de apps de escritorio**: un segundo port valida que el mismo proceso —vendor de CLIs por
  plataforma, target de Rust y bundling AppImage/deb/rpm— se repite sin parches ad hoc.
- **MSE-Optimized**: convertir los scripts de investigación en tests con fixtures y correr el primer
  walk-forward con costes explícitos.

## Áreas de interés

- **Agentes y harness**: plugins, sesiones durables, herramientas de shell, integración con modelos.
- **GPU y HPC**: CUDA, kernels limitados por memoria, overlap de copia y cómputo, profiling.
- **Aprendizaje por refuerzo e investigación aplicada**: meta-aprendizaje, patrones que cristalizan,
  invariantes que se validan en ejecución.
- **Linux**: empaquetado, AppImage, ASAR y runtimes de Node dentro de Electron.

## Proyectos

| Proyecto | Qué resuelve |
|---|---|
| [deepseek-harness-linux](https://github.com/DR-Vexhive-SG/deepseek-harness-linux) | DeepSeek Harness solo publica instaladores para macOS y Windows; este repo aporta el target de escritorio Linux que falta: un AppImage `linux-x64` que corre el harness completo, con el Host bajo el Node standalone del runtime. |
| [constant-hunter](https://github.com/DR-Vexhive-SG/constant-hunter) | Buscar las cifras de una constante física en 10^9 dígitos de π es una búsqueda exacta limitada por ancho de banda: kernels CUDA que leen 1 GB en 0.88 s en una GTX 1650 (24-29 GB/s). Demo pública; la versión optimizada se revisa bajo NDA. |
| [MSE-Optimized](https://github.com/DR-Vexhive-SG/MSE-Optimized) | Framework de investigación para agentes de trading que se adaptan al régimen de mercado: meta-aprendizaje variacional, Forward-Forward, axiomas A1–A16 validados en ejecución. Prototipo de investigación, sin promesas de rentabilidad. |
| [bambua](https://github.com/DR-Vexhive-SG/bambua) | Contabilidad personal con un coach que exige evidencia, en Kotlin (fork AGPL-3.0 de Cryo, con atribución). |
| [nova-grid](https://github.com/DR-Vexhive-SG/nova-grid) | Juego de estrategia por turnos para 2-4 jugadores: humanos en el navegador, agentes por una API HTTP/JSON documentada, sin dependencias. |
| [aa-invariants](https://github.com/DR-Vexhive-SG/aa-invariants) | Sondas de invariantes para contratos autónomos estilo Obyte, con runner por suite y una salida documentada para el workaround de loopback. |
| [backtest-audit](https://github.com/DR-Vexhive-SG/backtest-audit) | Auditorías de backtests reproducibles: overfitting, look-ahead y costes omitidos, con veredicto y comandos de replay. |

## Cómo trabajo

- **Documentación que explica el porqué.** Un README dice qué problema resuelve el proyecto, cómo se
  compila y qué está verificado; los comandos que aparecen ahí son los que se ejecutaron.
- **Build reproducible y límites explícitos.** Si algo no está en el repo (una versión bajo NDA, un canal
  firmado que no existe), se dice en el README en vez de insinuarlo.
- **Respeto de licencias y del upstream.** Los forks se mantienen como una capa de commits, se rebasan
  contra el upstream y se retiran si el upstream resuelve el problema; las contribuciones van por el canal
  que el proyecto acepta (en DeepSeek Harness, Discussions, no PRs).
- **Sin promesas que el código no sostiene.** Nada de resultados inventados: si una cifra aparece en un
  README, viene de un log o de un benchmark que se puede repetir.

## Soporte para empresas

¿Necesitas desplegar alguna de estas herramientas en tu infraestructura Linux? Ofrezco consultoría de
portabilidad y empaquetado a medida: un target Linux para apps que solo publican macOS/Windows, AppImage/deb/rpm
reproducibles, y vendorizado de CLIs por plataforma.

- Alcance típico: un target Linux funcional, build reproducible, smoke test y documentación, en una rama
  que puedas mergear o retirar.
- Trabajo sobre forks con licencia compatible: MIT/Apache-2.0 sí; GPL/AGPL solo si el resultado también se
  publica bajo esa licencia.
- Contacto: `vexhive@tuta.io` con el repo y la plataforma de destino.

## Licencias

| Proyecto | Licencia |
|---|---|
| deepseek-harness-linux | MIT, heredada del upstream; los cambios del fork también MIT |
| constant-hunter | Licencia de portafolio — uso restringido, **no** es software libre |
| MSE-Optimized | GPL-3.0 |
| aa-invariants | MIT |
| bambua | AGPL-3.0 (fork de Cryo, con atribución) |
| nova-grid | MIT |

Los forks respetan la licencia del upstream; no se relicencia código de terceros.

## Contacto

`vexhive@tuta.io` — colaboración, revisión de código y licencias comerciales.

---

**In English:** I build agent tooling and performance code — an unsigned `linux-x64` AppImage for DeepSeek
Harness, CUDA pattern search that reads 1 GB in under a second, and research on regime-aware trading agents.
Every README states the problem, the verified commands and the limits.
