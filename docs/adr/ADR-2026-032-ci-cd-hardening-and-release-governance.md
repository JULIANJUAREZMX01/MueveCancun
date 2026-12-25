# ADR-2026-032: Gobernanza incremental de CI/CD y releases

- Estado: Propuesto (fase 1 en PR; aceptación pendiente de revisión).
- Fecha: 2026-12-25.
- Ámbito: MueveCancun; complementa ADR-2026-003, ADR-014 y ADR-2026-005.
- Solicitante: JAJA.DEV (Julián Juárez).

## Contexto

La revisión de main en `a357beb` comprobó que CI / Security & Quality ya existe en `.github/workflows/test.yml`, con Node 24, pruebas TypeScript/Rust, integridad de datos, gate de realidad funcional, build Vercel y auditoría visual. CodeQL ya analiza actions, JS/TS, Python y Rust con build-mode none. El workspace Cargo está en `rust-wasm/`, no en la raíz. Dependabot ya se ejecuta semanalmente. El kit de huella digital planteaba otra CI, Node 22 y referencias por tags, incompatibles con los controles actuales.

## Decisión fase 1

- Conservar las versiones y controles existentes; no duplicar CI ni omitir gates.
- Agrupar actualizaciones semanales de Astro/Vite/Vitest/esbuild y de mantenimiento minor/patch de frontend y Cargo. No automatizar un salto mayor de Astro: ADR-014 registra el fallo SSR anterior. Revisar las alertas de seguridad por separado.
- Añadir Dependabot de GitHub Actions. Mantener la exigencia de SHA completos para toda acción y revisar cambios de supply chain antes de fusionar.
- Enlazar una configuración explícita de CodeQL para evitar artefactos generados; conservar sus lenguajes y análisis de workflows.
- Preservar las políticas de PR limitado, memoria y autorización de merge del AGENTS.md.

## Fases siguientes (no desplegadas)

1. Diagnosticar alertas con `pnpm why astro vite esbuild` y `pnpm audit`; no parchear a ciegas ni elevar la versión mayor de Astro. Resolver pruebas en un PR independiente.
2. Revisar Neon y la automatización de agentes sin ampliar permisos de secretos, sin generar ramas mediante bots inactivos y sin convertir fallos reales en éxito artificial. Mantener el gate de revisión visual; corregir fallos ambientales.
3. Diseñar releases SemVer en PR propio, distinguiendo artefactos SSR y estáticos, con build y pruebas congeladas, `SHA256SUMS.txt` (integridad, no firma digital), notas categorizadas y validación de un tag posterior expresamente aprobado.

## Alternativas y consecuencias

Reemplazar la CI entera duplicaría controles, perdería nombres de jobs existentes, usaría rutas Cargo incorrectas y comprometería el pinning. La adaptación incremental conserva trazabilidad y limita el radio de explosión, a cambio de más PRs pequeños y revisión explícita.

## Criterios de verificación

- [x] Validar YAML y pinning completo de acciones de los archivos modificados.
- [ ] Ejecutar los comandos de AGENTS.md y gate de supervivencia; registrar salida real en memoria y PR.
- [ ] Revisar CI remota, configuración CodeQL y resultados de Dependabot tras aceptación.
- [ ] Completar fases 2–3 en PRs independientes; no afirmar que las alertas están resueltas ni que se publicó un release hasta comprobarlo.

Seguimiento de las fases: #611, #612 y #613.
