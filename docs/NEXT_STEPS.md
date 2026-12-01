# Honorare — Next Steps

A backlog ordered by precedence. Each slice delivers something verifiable.

## Phase 0 — Pre-code (do not skip)

Work that is **not code** but is a prerequisite. Highest priority.

### P0.1 — Trademark check (owner) ✅

- [x] INPI (busca.inpi.gov.br) — classes 9, 35, 36, 42 — "Honorare" available
- [x] registro.br — domains available; purchase pending (soon)
- [x] Google + app stores — no competitors with a similar name

**Result:** the name is approved. Register the domain before any public communication.

### P0.2 — Real UNIMED cases (owner + customer)

- [ ] Ask the customer for 15–20 real, already-paid UNIMED guias (with the payment statement)
- [ ] Document each one in `docs/test-cases-real.md` with: inputs, amount submitted, amount paid, glosas
- [ ] Identify the special cases among them (night-time urgency, apartamento, multiple assistants, etc.)

**Blocking:** without this, the calculation engine is speculation. Do not start Slice 4 without it.

### P0.3 — Local environment (owner)

- [ ] .NET 10 SDK installed
- [ ] Node 20 + pnpm 9 installed
- [ ] Docker Desktop or Rancher Desktop working
- [ ] PostgreSQL reachable (via Docker or natively)
- [ ] Editor configured (Rider / VS Code) with C# and Angular extensions

## Phase 1 — Foundation (3–4 weeks)

Work that precedes any feature. Each item is an isolated prompt for Claude Code.

### F1.1 — Monorepo skeleton

Folder structure, configs (`package.json`, `pnpm-workspace.yaml`, `Directory.Build.props`, etc.), READMEs and placeholder CLAUDE.md files. No application code.

**Definition of done:** `pnpm install` works, `git commit` is clean.

### F1.2 — Angular projects

Create `admin-web` and `medico-pwa` with the Angular CLI inside `apps/`. The physician PWA with `@angular/service-worker` configured. Each one with the right `<base href>` and basic routing.

**Definition of done:** `ng serve` works for both, showing "Hello world" on distinct routes.

### F1.3 — .NET solution with bounded contexts

Create `Honorare.sln` in `apps/backend/` with:

- An `App` project (the host)
- `Identity`, `Catalog`, `Faturamento`, `Reporting` projects (class libraries)
- Correct references (App references all of them; Reporting → Faturamento → Catalog → Identity)
- Each one with a placeholder class and its own `CLAUDE.md`

**Definition of done:** a clean `dotnet build`, and `dotnet run` on App answers on some route.

### F1.4 — Docker Compose with Postgres + backend

`infra/docker-compose.yml` bringing up Postgres with the `honorare_dev` database, the backend in dev mode, and Nginx routing the subpaths. Variables in `.env`.

**Definition of done:** `pnpm dev:up` brings the stack up and `localhost/api/health` answers.

### F1.5 — `/api/v1/health` endpoint and the OpenAPI client

A trivial endpoint answering `{ status: "ok" }`. Swashbuckle configured to generate OpenAPI. A `tools/generate-api-client.sh` script that regenerates `@honorare/api-contracts`. Both Angular apps consuming the generated client.

**Definition of done:** the full cycle: the backend changes → the script generates → the Angular type-check passes.

### F1.6 — Installable PWA

The `medico-pwa` manifest, icons, and service worker configured correctly for the `/app/` subpath. Test a real install on iPhone and Android (via ngrok or similar).

**Definition of done:** "Add to home screen" works on iOS and Android and opens fullscreen.

### F1.7 — End-to-end authentication ✅ (backend + Angular shell complete)

ASP.NET Core Identity with **Google OAuth 2.0** as the only method. JWT (15 min) + refresh token (7 days, SHA-256 hash). Three roles: `SaasAdmin`, `TenantAdmin`, `Medico`. Middleware blocks suspended tenants. The SaaS admin registers users by email; the `GoogleId` is associated on the first login.

**SaaS panel (admin-web):** the route shell, guard, tenant detail page, and user management are complete. **Pending:** the tenant listing page (`/saas/tenants`) — summary cards (active/suspended/physicians), a table with all tenants, and a tenant-creation modal.

## Phase 2 — Registries (2–3 weeks)

The domain starts here. Multi-tenant from the outset.

### F2.1 — User management (TenantAdmin) ✅

admin-web screens for the `TenantAdmin` to manage users within their tenant: list users, activate/deactivate a physician, edit a profile. A "My profile" screen for the admin themselves.

**Delivered:** `AdminService`, `AdminEndpoints` (`/api/v1/admin/`), the `ApplicationUser.Nome` field (nullable, max 100), the `AddNomeToApplicationUser` migration, the `AdminServiceTests` xUnit suite, the `UserList` and `ProfilePage` Angular components with Vitest tests, `adminGuard`, `homeRedirectGuard`, and post-login redirection by role.

**Not included:** email invitations (cut from the MVP — the SaaS admin registers users directly through the SaaS panel implemented in F1.7). Email invitations become a phase 2 item once there are multiple customers and onboarding turns into a bottleneck.

### F2.2 — Operadoras and procedures ✅

**Delivered:** the `Operadora` and `Procedimento` entities with `ITenantEntity`, the `TipoRuleSet` enum (Unimed / Nulo), EF Core configurations, the `AddCatalogEntities` migration, and a `Catalog.Tests` project with a Testcontainers fixture and a complete test suite (schema, CRUD, endpoints, CSV import). `CatalogService` with CRUD for `Operadora` and `Procedimento`, batch import via CSV (upsert by `CodigoTuss`, `;` separator, 10,000-row limit, per-row errors that do not abort the batch). REST endpoints at `/api/v1/admin/operadoras` and `/api/v1/admin/procedimentos` with the `TenantAccess` policy. Angular screens in `admin-web`: `OperadoraList`, `OperadoraForm`, `ProcedimentoList`, `ProcedimentoForm` with a CSV import modal; the sidebar updated with a "Cadastros" section.

### F2.3 — Tables and prestadores ✅

**Delivered:** the `Prestador`, `TabelaProcedimento`, and `DeflatorPrestador` entities with `ITenantEntity`, the `PosicaoExecutor` enum (Cirurgião, 1ºAux, 2ºAux, 3ºAux, Anestesista, ClínicoAssistente), EF Core configurations, and the `AddTabelasPrestadores` migration. `CatalogService` extended with CRUD for `Prestador` (list/get/create/update/delete), CRUD for `TabelaProcedimento` with CSV import (upsert by `(OperadoraId, CodigoTuss)`, `;` separator, 10,000-row limit, per-row errors that do not abort the batch), and CRUD for `DeflatorPrestador` (a 0–200 percentage per position). REST endpoints at `/api/v1/admin/prestadores`, `/api/v1/admin/tabelas`, and `/api/v1/admin/prestadores/{id}/deflatores` with the `TenantAccess` policy. Angular screens: `PrestadorList`, `PrestadorForm` (with an inline deflator section), `TabelaList` (mandatory filter by operadora), `TabelaForm`, and `TabelaCsvModalComponent`; the sidebar updated with "Tabelas de Valores" and "Prestadores".

### F2.4 — Beneficiários ✅

**Delivered:** the `Beneficiario` entity with `ITenantEntity` (fields: `Id`, `TenantId`, `Carteira` normalized to uppercase, `Nome`, `CriadoEm`), its EF Core configuration, the `AddBeneficiarios` migration, and a `DbSet` on `AppDbContext`. `CatalogService` extended with full CRUD (`ListarBeneficiariosAsync`, `ObterBeneficiarioPorIdAsync`, `CriarBeneficiarioAsync`, `AtualizarBeneficiarioAsync`, `ExcluirBeneficiarioAsync`) plus a `LookupOrCreateAsync` method — a lazy pattern that looks up by normalized carteira and creates the record if not found, returning a `Criado` flag. REST endpoints at `/api/v1/admin/beneficiarios` with the `TenantAccess` policy (`GET` paginated list with filters, `GET /{id}`, `POST /lookup-or-create` with `201 + Location` on creation, `PUT /{id}`, `DELETE /{id}`). Complete xUnit suites (`BeneficiarioCrudTests`, `BeneficiarioLookupTests`, `BeneficiarioEndpointTests`). The `/admin/catalog/beneficiarios` Angular screen with `BeneficiarioListComponent` (paginated list, filter, inline name editing, delete with confirmation). A reusable `BeneficiarioAutocompleteComponent` for F3.1: 400 ms debounce, search by carteira, an inline name field for new beneficiários, "Encontrado"/"Novo" badges, emitting `BeneficiarioItem | null` through `beneficiarioChange`. The sidebar updated with "Beneficiários".

### F2.5 — Prestador access to the portal ✅

**Delivered:** the `EmailAcesso string?` field on `Prestador` (immutable once set through `SetEmailAcesso()`), the `AddEmailAcessoPrestador` migration (`email_acesso varchar(256) NULL`). `CatalogService` updated with separate `CriarPrestadorCommand` and `AtualizarPrestadorCommand`: when a prestador is created with an email, an `ApplicationUser` with `MedicoId = Prestador.Id` and the `Medico` role is created atomically in the same transaction (409 on a duplicate email); deactivating/reactivating the prestador propagates to the linked user; deleting a prestador removes the user — except when a `GoogleId` is already associated (the physician has logged in at least once), in which case the deletion returns 409 to preserve auditability. `PrestadorDto` updated with `EmailAcesso` and `TemUsuario`. An xUnit suite with 11 new cases in `PrestadorCrudTests`. The `PrestadorFormComponent` Angular screen with an email field editable only at creation time and shown read-only with a "Com acesso ao portal" badge when editing; `PrestadorListComponent` with an access column/badge.

**Spec:** `docs/specs/SPEC-F2.4.md`

## Phase 3 — Operation (3–4 weeks)

The heart of the MVP.

### F3.1 — Manual guia entry and payment control ✅

**Delivered:** the `SituacaoGuia` (Apresentada/Liquidada/EmRecurso), `ViaAcesso`, `OrdemProcedimento`, and `Acomodacao` enums in `App/Faturamento/`; the `Guia` (table `guias`, ITenantEntity) and `ItemGuia` (table `itens_guia`, cascade delete) entities; EF Core configurations and the `AddGuias` migration; `GuiaService` with full CRUD (`CriarAsync`, `ListarAsync`, `ObterPorIdAsync`, `AtualizarAsync`, `ExcluirAsync`) — an update fully replaces the items; REST endpoints at `/api/v1/admin/guias` with the `TenantAccess` policy; delete guards in `CatalogService` (Prestador/Operadora/Procedimento blocked when they have associated guias). Angular layer: `guia.types.ts`, the Angular `GuiaService`, `ItemGuiaFormComponent` (TUSS autocomplete, a `valorApurado` field conditional on `ehPacote`), `GuiaFormComponent` (create/edit modes, an inline item list), `GuiaListComponent` (paginated table with color-coding by status, filters by prestador/period/status); the `/admin/guias`, `/admin/guias/nova`, `/admin/guias/:id` routes; the sidebar with a "Faturamento" → "Controle de Pagamentos" section. Package guias (`EhPacote = true`) have `ValorApurado` entered manually — the calculation engine is not invoked at this phase. Backend (`GuiaSchemaTests`, `GuiaCrudTests`, `GuiaListTests`, `GuiaEndpointTests`) and Angular (`guia.service.spec`, `item-guia-form.spec`, `guia-form.spec`, `guia-list.spec`, `faturamento.routes.spec`) test suites covering 29 cases.

### F3.2 — Calculation engine (UNIMED) ✅

**Delivered:** the `IPricingRuleSet` interface and the `ApurarGuiaContext`/`ApuracaoItemResult`/`PassoApuracao`/`SituacaoApuracao` types; `NullRuleSet` (returns `Indeterminado` for every item — operadoras with no UNIMED table); `UnimedRuleSet` with a 6-step pipeline (ValorBase → OrdemProcedimento → Videolaparoscopia → Acomodacao → Urgencia → PosicaoExecutor); static modifiers in `App/Faturamento/Calculo/Unimed/Modifiers/`; the `Calculo` + `PassoCalculo` entities with the `AddCalculo` migration (a full trace per guia); `PricingRuleSetFactory`; `GuiaService` integrated — the engine is invoked when creating/updating non-package guias, and the previous `Calculo` is deleted on recalculation via cascade delete. The anesthesiologist returns `SituacaoApuracao.Indeterminado` pending F3.3. 10 E2E scenarios passing in `UnimedPipelineTests`.

**Determination view (delivered):** the `GET /api/v1/admin/guias/{id}/calculo` endpoint returning `GuiaCalculoDto` with a list of `ItemCalculoDto` (status, `ValorApurado`, `PassoCalculoDto` calculation steps); the `CalculoDetalheComponent` Angular component with an accordion per item — a header with a status badge and the determined value, a body with a Rule/Factor/Resulting Value table (falling back to "Sem detalhes de cálculo" when there are no steps); an "Apuração" section in `GuiaFormComponent` in edit mode, loaded through `obterCalculo()` with error tolerance. Possible per-item statuses: `Calculado`, `SemTabela`, `SemDeflator`, `Indeterminado`, `Pacote`.

**Pending:** validate the pipeline's percentages against the 15–20 real cases (P0.2) before moving on to F3.3.

### F3.3 — Anesthesia ✅

**Delivered:** `TempoAnestesicoMin int?` on `ItemGuia` with the `AddTempoAnestesicoMin` migration; `AnestesiaCalculator` (pure, no DB) with a 6-step pipeline (ValorBase → UnimedAN×1.1719 → OrdemProcedimento → Acomodacao → Urgencia → TempoExtra) and a `TempoBasePorPorte` table for portes 1–8; integration in `UnimedRuleSet.ApurarAnestesistaAsync` — early exits for `SemTabela`/`SemDeflator`/`Indeterminado` (null PorteAnestesico), returning `Calculado` with a full trace; `ApurarItemInput` updated with `TempoAnestesicoMin`; 8 E2E scenarios passing in `UnimedAnestesiaPipelineTests`. The `tempoAnestesicoMin` field in the Angular `ItemGuiaFormComponent` with a signal, visible only when `posicaoExecutor === 'Anestesista'`, labeled "Tempo anestésico (min)", populated when loading an existing item; `guia.types.ts` updated with `tempoAnestesicoMin?: number | null`; 5 Vitest cases covering conditional visibility, emission, and loading an existing item.

**Pending:** validate the pipeline's percentages against real cases (P0.2).

**⚠ Superseded by F3.6:** `AnestesiaCalculator` was rewritten without `UnimedAN×1.1719`, without `Acomodacao` (it is already applied when selecting from `TabelaPorteAnestesico`), and without `TempoExtra`. `TempoBasePorPorte` no longer exists; `ItemGuia.TempoAnestesicoMin` remains in the database as an ignored field. See F3.6 below.

### F3.4 ✅ — Statements and manual reconciliation

**⚠ Superseded by RC-09:** the `Demonstrativo`/`ItemDemonstrativo` entities and all `/demonstrativos` endpoints were removed. `ValorLiquidado` and `MotivoGlosa` are written directly on `ItemGuia` — via `ImportacaoGuiaCsvService` or inline editing. See D-042 in `DECISIONS.md`.

**Delivered (historical):** the `Demonstrativo` (ITenantEntity, `OperadoraId` FK with Restrict) and `ItemDemonstrativo` (cascade delete on `DemonstrativoId`, `ItemGuiaId` FK with Restrict) entities with EF Core configurations and the `AddDemonstrativo` migration. `ItemGuia` gained `SetValorLiquidado(decimal?)` and `Guia` gained `Liquidar()` / `ReverterParaApresentada()`. `DemonstrativoService` with full CRUD (`CriarAsync`, `ListarAsync`, `ObterPorIdAsync`, `AtualizarAsync`, `ExcluirAsync`, `AdicionarItemAsync`, `RemoverItemAsync`) plus `ConciliarItemAsync` and `DesconciliarItemAsync`. Integrity guards: deleting a statement with a reconciled item, or removing a reconciled item, raises 409. Auto-settlement: on reconciliation, if every `ItemGuia` of the guia ends up with `ValorLiquidado IS NOT NULL`, the guia automatically advances to `Liquidada`; automatic reversal on un-reconciliation. Re-reconciliation un-reconciles the previous link before binding the new one. REST endpoints at `/api/v1/admin/demonstrativos` (`POST`, `GET` paginated list by operadora/period, `GET /{id}` with items, `PUT /{id}`, `DELETE /{id}`, `POST /{id}/itens`, `DELETE /{id}/itens/{itemId}`, `POST /{id}/itens/{itemId}/conciliar`, `DELETE /{id}/itens/{itemId}/conciliar`). `InvalidOperationException` mapped to HTTP 409 in the global exception handler. xUnit suites (`DemonstrativoSchemaTests`, `DemonstrativoCrudTests`, `ConciliacaoTests`) covering 18 cases. Angular screens: `DemonstrativoListComponent` (paginated table, filters by operadora and period, a reconciled badge, a conditional delete button), `DemonstrativoFormComponent` (create/edit the header + an inline item list with `valorGlosado` computed in the template, removal blocked for reconciled items), `ConciliacaoComponent` (an item panel with a Conciliado/Pendente badge, guia lookup by senha, inline link/unlink, an "X of Y reconciled" progress indicator); the sidebar updated with "Demonstrativos" under "Faturamento".

### F3.5 ✅ — Recurso generation (PDF)

**Delivered:** the `Recurso` entity (ITenantEntity, `OperadoraId` and `PrestadorId` FKs with Restrict) with an automatic number `Numero = DataEmissao.ToString("yyyyMM")` (informational, not unique), its EF Core configuration, and the `AddRecurso` migration. `Guia` received `RecursoId Guid?` and the `MarcarEmRecurso(Guid)` / `RemoverDoRecurso(bool)` methods — with automatic reversal to `Liquidada` or `Apresentada` depending on the presence of `ValorLiquidado`. `RecursoService` with full CRUD (`CriarAsync`, `ListarAsync`, `ObterPorIdAsync`, `AtualizarAsync`, `ExcluirAsync`), `AdicionarGuiaAsync` (409 if the guia is already in another recurso), `RemoverGuiaAsync`, and `ObterDadosPdfAsync` (a complete JOIN Recurso → Operadora, Prestador, Tenant, Guias → Beneficiário, ItemGuia → Procedimento, Calculo/PassoCalculo). `RecursoPdfDocument` (QuestPDF Community, `IDocument`) generating a structured PDF: a header with the tenant's logo and name; the title `[Prestador] - CRM [registration] - RECURSO [Operadora] [YYYYMM]`; per guia — a summary line (date, senha, carteira, patient, executor), an item table with the columns Cód. TUSS / Descrição / % / PAGO / CORRETO, bold **RESTA PAGAR** subtotals, and the note in red (`#CC0000`); final totals at the end of the document. The effective factor per item = the product of the `PassoCalculo.Fator` values excluding `ValorBase` (showing "—" for packages or when there are no steps). REST endpoints at `/api/v1/admin/recursos` (`POST`, `GET` paginated list, `GET /{id}` with guias, `PUT /{id}`, `DELETE /{id}` with a 409 guard, `POST /{id}/guias`, `DELETE /{id}/guias/{guiaId}`, `GET /{id}/pdf` returning `application/pdf`). xUnit suites (`RecursoSchemaTests`, `RecursoCrudTests`, `RecursoPdfDataTests`) covering 20 cases. Angular screens: `RecursoListComponent` (paginated table, filters by operadora and prestador with a 400 ms debounce, a guia-count badge, a "Gerenciar guias" button, a "PDF" button, a delete button), `RecursoFormComponent` (create/edit, the number computed in the template), `RecursoGuiasComponent` (linked guias with removal, inline lookup by senha filtered to `Apresentada/Liquidada`, addition via POST, PDF download through a blob URL); the sidebar updated with "Recursos" under "Faturamento".

**⚠ Amendment (D-046):** the recurso number is no longer automatic (`DataEmissao.ToString("yyyyMM")`); it is now **manual** — a digits-only field, `varchar(20)`, required and validated on the server, pre-filled in the form with the `YYYYMM` of the month before the issue date. Migration `AumentaRecursoNumeroParaVinteCaracteres`. See D-046 in `DECISIONS.md`.

### F3.6 — Anesthetic porte by letter (UNIMED) + position doubling

**Delivered (PA-01 to PA-09):** a new `TabelaPorteAnestesico` entity (ITenantEntity, unique on `(TenantId, OperadoraId, PorteLetra)`) with a fixed `(ValorEnfermaria, ValorApartamento)` pair and an optional `ValorAmbulatorial`; the `AddTabelaPorteAnestesico` migration; CSV import in the UNIMED JPA format (comma separator, 8 header lines, decimals with a comma inside quotes) through `CatalogService.ImportarTabelaUnimedAnestesistaAsync`; the `POST /api/v1/admin/tabelas-porte-anestesico/importar-unimed-csv` and `GET /api/v1/admin/tabelas-porte-anestesico` endpoints with the `TenantAccess` policy. `Procedimento.PorteAnestesico` migrated from `int?` (1–8) to `string?` (varchar(2), regex `^[A-NP-Z]$` — A–Z except O). `AnestesiaCalculator` rewritten without `UnimedAN×1.1719` and without `TempoExtra`: the pipeline `ValorBase → OrdemProcedimento → Urgencia` consuming a `valorReferencia` selected by accommodation (Apartamento → `ValorApartamento`; Ambulatorial → `ValorAmbulatorial ?? ValorEnfermaria`; everything else → `ValorEnfermaria`); `Indeterminado` / `SemTabela` / `SemDeflator` early exits in `UnimedRuleSet.ApurarAnestesistaAsync`. `AcomodacaoModifier` now receives `PosicaoExecutor` and applies `×2.0` **only for `Cirurgiao` in Apartamento** — assistants, the attending clinician, and the anesthesiologist get `×1.0` (fixing a bug where a 1st assistant in apartamento received 1.2× the correct value). admin-web frontend: the `porteAnestesico` signal in `procedimento-form` migrated to `string`, with a maxlength-1 text input + regex; a new `tabela-porte-anestesico-csv-modal` integrated into `tabela-list` (an "Importar Tabela Anestesista" button conditional on the selected operadora). Coverage ≥ 80% on both sides.

**Pending (PA-10):** an end-to-end check against the 25 real UNIMED JPA portes — a manual smoke test: import the CSV → check the list → create a guia with an anesthesiologist on TUSS `30101050` in Enfermaria (`ValorApurado == 292.50`) and Apartamento (`ValorApurado == 468.00`).

**Spec:** `docs/specs/SPEC-F3.6.md`

### F3.8 ✅ — Parameterizable PercentualOrdem + UNIMED analytical CSV import

**⚠ Partly superseded by RC-09:** `ImportacaoDemonstrativoService` was renamed to `ImportacaoGuiaCsvService`; the creation of `ItemDemonstrativo` was removed; the endpoint moved from `/demonstrativos/importar-csv` to `/guias/importar-csv`. The CSV parsing, guia/item find-or-create, and calculation-engine logic remain intact.

**Delivered (IO-01 to IO-05):** the `OrdemProcedimento` enum abolished — `ItemGuia.PercentualOrdem decimal` (0.01–1.00) replaced it, with the `RenameOrdemProcedimentoToPercentualOrdem` migration; `OrdemProcedimentoModifier` rewritten to apply the decimal directly, with no switch/case; `UnimedPipelineTests` updated. A new `TabelaOrdemOperadora` entity with full CRUD (`SalvarTabelaOrdemAsync`, `ListarTabelaOrdemAsync`, `ExcluirTabelaOrdemAsync`, `ResolverPercentualOrdemAsync`) and built-in defaults (MesmaVia 100%/50%/40%/30%/20%/10%; ViaDiferente 100%/70%/50%/40%/30%/10%); the `GET/PUT/DELETE /api/v1/admin/operadoras/{id}/tabela-ordem` endpoints; the `AddTabelaOrdemOperadora` migration; the `TabelaOrdemOperadoraTests` xUnit suite covering 6 cases. `Guia.NumeroGuia string?` with the `AddNumeroGuia` migration. `ImportacaoDemonstrativoService` with UNIMED analytical CSV parsing, upsert of `Guia + ItemGuia + ItemDemonstrativo`, the engine invoked at the end, and auto-settlement verified; the `POST /api/v1/admin/demonstrativos/importar-csv` endpoint with `somenteValidar=true` for a preview; an xUnit suite covering 10 cases (anesthesiologist, multiple items, glosa, new beneficiário, per-row error, upsert of an existing guia, ignored equipment item, urgency, invalid format, somenteValidar). Frontend: a "Tabela de Atos Múltiplos" section in `OperadoraFormComponent`; an order dropdown in `ItemGuiaFormComponent` fed by the operadora's table; `ImportarDemonstrativoModalComponent` with a 2-step flow (validate → confirm), a per-row list of errors/warnings, integrated into `DemonstrativoListComponent`.

**Spec:** `docs/specs/SPEC-F3.8.md`

### F3.9 ✅ — Recurso: candidate guias with filters and bulk addition

**Delivered (RC-01 to RC-04):** `ListarGuias` extended with the `OperadoraId`, `Senha`, `Beneficiario`, `SemRecurso`, and `SomenteComGlosa` filters (`SomenteComGlosa = true` returns only guias with `ValorApurado > ValorLiquidado` on some item); 6 new cases in `GuiaListTests`. A new `POST /api/v1/admin/recursos/{id}/guias/lote` endpoint with `AdicionarGuiasEmLoteCommand` — it applies the same filters server-side, pins `RecursoId == null` (ignoring guias already linked to any recurso), and returns `{ adicionadas: N }`; 4 new cases in `RecursoCrudTests`. A frontend bug fixed: `adicionarGuia` was using `POST .../guias` with a `{ guiaId }` body — corrected to `POST .../guias/{guiaId}` to match the backend route. `RecursoGuiasComponent` refactored with a filter panel pinned to the recurso's prestador/operadora, a candidates table loaded on demand (with a hint when no filter is applied), and an "Adicionar todas" button using the server-side bulk endpoint.

**Spec:** `docs/specs/SPEC-F3.9.md`

### F3.10 ✅ — Recurso: inline editing of the note and the determined value

**Delivered (RC-05 to RC-08):** `GuiaNoRecursoDto` expanded with `Observacao string?` and `Itens IReadOnlyList<ItemGuiaNoRecursoDto>` (replacing `TotalItens`); `ItemGuiaNoRecursoDto` exposes `CodigoTuss`, `DescricaoProcedimento`, `PosicaoExecutor`, `PercentualOrdem`, `ValorApurado`, `ValorLiquidado`. The `PATCH /api/v1/admin/guias/{id}/observacao` endpoint persists free text up to 2000 chars (an empty string clears it). The `PATCH /api/v1/admin/guias/{id}/itens/{itemId}/valor-apurado` endpoint allows a manual override of `ValorApurado` (null clears it; a value > 0 is required; an `itemId` from a different guia → 404); 3 cases in `GuiaCrudTests`. Frontend: expandable rows for linked guias in `RecursoGuiasComponent` — a note textarea with a "Salvar observação" button, a numeric input per item saved on `blur`/Enter, and a GLOSA column computed in the template (`ValorApurado − ValorLiquidado`); the local signal updates without a page reload; 2 new methods in `GuiaService` covered by `guia.service.spec`.

**Spec:** `docs/specs/SPEC-F3.10.md`

### RC-09 ✅ — Remove the statements module + import CSV directly into ItemGuia

**Delivered:** the `Demonstrativo` and `ItemDemonstrativo` entities removed; the `RemoveDemonstrativoAddMotivoGlosa` migration (DropTable + AddColumn `motivo_glosa`). `ItemGuia` received `MotivoGlosa string?` with `SetMotivoGlosa()`. `ImportacaoDemonstrativoService` → `ImportacaoGuiaCsvService` — it writes `ValorLiquidado` and `MotivoGlosa` directly on `ItemGuia` with no staging. The `POST /api/v1/admin/guias/importar-csv` endpoint (moved from `/demonstrativos/importar-csv`). The `PATCH /api/v1/admin/guias/{id}/itens/{itemId}/pagamento` endpoint for manual editing of `ValorLiquidado`/`MotivoGlosa`. Frontend: the `importar-csv-modal` integrated into `guia-list`; inline `valorLiquidado`/`motivoGlosa` editing in `guia-form` with auto-settlement and status reversal; types moved to `guia.types.ts`; the TypeScript client regenerated.

**Decision recorded:** D-042 (`DECISIONS.md`).

**Spec:** `docs/specs/SPEC-RC-09-remover-demonstrativos.md`

### F3.7 — Unify Procedures × Value Tables ✅

**Delivered (RP-01 to RP-07):** Backend: 3 endpoints under `/api/v1/admin/procedimentos/{procId}/valores` (GET lists every active operadora with a nullable value, PUT upserts with 201/200, DELETE is idempotent with 204) and `DELETE /api/v1/admin/tabelas-porte-anestesico/{id}`; the `ProcedimentoValoresEndpointsTests` xUnit suite covering 9 cases (inactive operadora, upsert without duplicating, negative value 422, tenant isolation 404). Frontend: a unified `importar-modal` with 3 import types (Procedimentos TUSS / Valores por Operadora / Tabela de Porte Anestésico), operadora selection conditional on the type, a dynamic expected-format block and a "Baixar arquivo de exemplo" button (a CSV blob), a spinner, and a result with counters; a `valores-operadora.component` sub-component with an inline editable table in the procedure detail (inline Define/Edit with an input + OK/Cancel, [X] with `window.confirm`, `valor > 0` validation, `Intl.NumberFormat pt-BR BRL` formatting, rendered only in edit mode); a "Porte Anestésico (UNIMED)" section in the operadora detail through the `portes-anestesicos.component` sub-component (read-only, visible only when `tipoRuleSet === 'Unimed'`, [X] with DELETE + confirmation); `procedimento-list` simplified — a single "Importar dados" button opens the modal, with `onFileChange`, `onArquivoSelecionado`, `downloadTemplate`, and the inline file input removed. Complete removal: the "Tabelas de Valores" sidebar item, the `/tabelas` route replaced by a redirect to `/procedimentos`, and the `tabela-list/`, `tabela-form/`, `tabela-csv-modal/`, and `tabela-porte-anestesico-csv-modal/` folders deleted. Coverage ≥ 80% on all new components and sub-components.

**Spec:** `docs/specs/SPEC-REFACTOR-PROCEDIMENTOS.md`

### LA — Place of service on the guia ✅

**Delivered (LA-01 to LA-05):** `Guia.LocalAtendimento string` (varchar 200, NOT NULL, default `''`, stored with `.Trim()`) with the `AddLocalAtendimentoGuia` migration; the guia commands/DTOs/endpoints and the `ListarAsync`/`ObterDetalheDtoInternalAsync` projections propagate the field; `Guia.AtualizarLocalAtendimento`. The CSV import (`ImportacaoGuiaCsvService`) reads the `LOCAL ATENDIMENTO` column and backfills **without overwriting** a guia that already has a value. Recurso: `GuiaNoRecursoDto` and `GuiaPdfData` expose `LocalAtendimento` (`ObterPorIdAsync`/`ObterDadosPdfAsync`); `RecursoPdfDocument.ComposeGuia` adds a per-guia "Local" segment only when it is non-empty (the Recurso has no field of its own). admin-web frontend: the field in `guia-form`, a "Local" column in `guia-list`, and per-guia display in `recurso-guias`; local types updated and the client regenerated.

**Decision recorded:** D-043 (`DECISIONS.md`).

**Spec:** `docs/specs/SPEC-local-atendimento-guia.md`

### ADDITEM — Add an item to a guia from the recurso screen ✅

**Delivered (TASK-ADDITEM-01 to 05):** Backend: `GuiaService.AdicionarItemAsync` (append-only — it creates the item, determines **only** that item, and appends its `PassoCalculo` entries to the existing `Calculo`; it never uses `AtualizarAsync`/`RecalcularAsync`) exposed at `POST /api/v1/admin/guias/{id}/itens`; it rejects a `SemTabela`/`Indeterminado` item on a non-package guia and requires a manual `ValorApurado` on a package guia (D-038 semantics); `GuiaNoRecursoDto` gained `bool EhPacote`. xUnit suites covering the new item's determination, preservation of the existing items' `ValorLiquidado`/`MotivoGlosa`, the rejections, and the package case. admin-web frontend: `GuiaService.adicionarItem` + `ehPacote` on the recurso type; `AdicionarItemModalComponent` (wrapping `app-item-guia-form`, with its own backdrop and no CDK); a "+ Adicionar item" button on the guia's expanded card in `recurso-guias` that opens the modal and reloads the recurso when done.

**Decision recorded:** D-045 (`DECISIONS.md`).

**Spec:** `docs/specs/adicionar-item-guia-recurso.md`

### TCFG ✅ — Tenant settings (rename + logo in the PDF)

**Delivered (TASK-TCFG-01 to 06):** the `IFileStorage` abstraction with an on-disk `LocalFileStorage`, the `honorare_storage` Docker volume, and `StorageOptions` bound from `appsettings`. `Tenant` gained `Rename(string)`, `SetLogoKey(string)` / `ClearLogoKey()`, and `LogoKey string?` with the `AddTenantLogoKey` migration. `TenantSettingsService` with `ObterAsync` / `RenomearAsync` / `SalvarLogoAsync` / `ObterLogoAsync` / `RemoverLogoAsync`; endpoints under `/api/v1/admin/tenant` (the `TenantAccess` policy, with the tenant resolved through `ICurrentUser`): `GET /settings`, `PUT /settings/nome`, `POST /logo` (multipart upload, PNG/JPEG magic number, 2 MB limit), `GET /logo`, `DELETE /logo`. The logo is rendered in the recurso PDF header (`RecursoPdfDocument`); with no logo it shows the tenant name only. admin-web frontend: the Angular `TenantSettingsService`; the `/admin/configuracoes` page with a rename form and a logo section (preview, upload through a file input, removal); the sidebar with a "Configurações" item under "Administração".

**Decision recorded:** D-047 (`DECISIONS.md`).

**Spec:** `docs/specs/configuracoes-tenant.md`

### NREC ✅ — Non-disputable procedures

**Delivered (TASK-NREC-01 to 06):** `Tenant.CodigosNaoRecorriveis List<string>` mapped as `text[]` (the `AddCodigosNaoRecorriveis` migration); the `AddToNaoRecorriveis` / `RemoveFromNaoRecorriveis` methods. `GuiaDto.NaoRecorrivel bool` in `GuiaService.ListarAsync`. The `GET/PUT /api/v1/admin/tenant/codigos-nao-recorriveis` endpoint (the `TenantAccess` policy). `RecursoService.AdicionarGuiasEmLoteAsync` skips guias with `NaoRecorrivel=true`; the individual `AdicionarGuiaAsync` works as an escape hatch. Frontend: a "Procedimentos Não Recorríveis" section on the Settings page with catalog autocomplete; a "Não recorrível" badge in the `recurso-guias` candidates table.

**⚠ Refined by GMIX:** the semantics of `NaoRecorrivel` changed from "any NR item" to "all items NR", and `MistaComNaoRecorriveis` was added for guias with only some NR items. See GMIX below and D-049.

**Spec:** `docs/specs/procedimentos-nao-recorriveis.md`

### EIR ✅ — Exclude/re-include recurso items

**Delivered (TASK-EIR-01 to 03):** `ItemGuia.IncluidoNoRecurso bool` (default `true`, the `AddIncluidoNoRecursoItemGuia` migration); the `ExcluirDoRecurso()` / `ReincluirNoRecurso()` methods with the invariant that excluding the last included item raises `InvalidOperationException` (→ 409); `Guia.RemoverDoRecurso()` resets the flag on every item. `RecursoService.AlterarInclusaoItemAsync` exposed at `PATCH /api/v1/admin/recursos/{id}/guias/{guiaId}/itens/{itemId}/inclusao` with `{ "incluido": bool }`. `ObterPorIdAsync` exposes `incluidoNoRecurso` per item; `ObterDadosPdfAsync` filters items with `IncluidoNoRecurso=false` out of the PDF. xUnit suites covering exclusion, re-inclusion, the last-item invariant, and the reset when a guia is removed. Frontend: an item with `incluidoNoRecurso=false` renders struck through with a "Reincluir" button; a normal item shows an "Excluir" button with `confirm()`.

**Decision recorded:** D-048 (`DECISIONS.md`).

**Spec:** `docs/specs/excluir-item-recurso.md`

### GMIX ✅ — Mixed guia with non-disputable procedures

**Delivered (TASK-GMIX-01 to 03):** `GuiaDto` now exposes two mutually exclusive flags: `NaoRecorrivel=true` only when **every** item is NR; `MistaComNaoRecorriveis=true` when **some** (not all) are NR. `GuiaService.ListarAsync` computes `countNrPorGuia` with a group-by and derives both sets. `RecursoService.AdicionarGuiasEmLoteAsync` blocks only fully NR guias; mixed guias are added with their NR items automatically marked `IncluidoNoRecurso=false` through `ExcluirDoRecurso()` (the invariant is guaranteed by the very definition of a mixed guia). Frontend: a "Contém não recorrível" badge (amber/neutral) for mixed guias, distinct from the (blocking) "Não recorrível" badge for fully NR guias.

**Decision recorded:** D-049 (`DECISIONS.md`).

**Spec:** `docs/specs/guia-mista-nao-recorrivel.md`

## Phase 4 — Visualization (2–3 weeks)

### F4.1 ✅ — Physician portal (PWA)

**Delivered:** the `GET /api/v1/medico/guias` (paginated list with operadora/period filters, excluding `Liquidada`, with a hard `PrestadorId == currentUser.MedicoId` filter) and `GET /api/v1/medico/guias/{id}` (detail with items and a per-item `situacaoCalculo`, 404 when the guia does not belong to the physician) endpoints in `App/Faturamento/Endpoints/MedicoEndpoints.cs`, registered in `Program.cs`; the `MedicoAccess` policy on every handler; the `MedicoGuiaSummaryDto`/`MedicoListarGuiasResult` and `MedicoGuiaDetalheDto`/`MedicoItemGuiaDto` DTOs (`situacaoCalculo` derived from the most recent `Calculo` per item, `"NaoCalculado"` when there is none). The `MedicoGuiaTests.cs` xUnit suite covering 8 cases (isolation per physician, exclusion of settled guias, filters, 404, and `situacaoCalculo`). In `medico-pwa`: `medico-guia.types.ts` with the `SituacaoGuia`, `SituacaoCalculo`, `MedicoGuiaSummaryItem`, `MedicoGuiaDetalheDto`, and `MedicoItemGuiaDto` types; `MedicoGuiaService` with `listar()` and `obterPorId()`; `PainelComponent` — a mobile-first shell with a top bar (wordmark + the JWT's email), `BottomNavComponent` (a fixed bottom navigation bar with 2 tabs, Guias and Perfil, inline SVG icons, an active state in terracotta through `routerLinkActive`, and `env(safe-area-inset-bottom)` for the iOS notch) and a `<router-outlet>`; `PerfilComponent` at `/perfil` with the JWT's email and a "Sair da conta" button (calling `AuthService.logout()` and navigating to `/auth/login`); `GuiaListComponent` (a responsive list, 400 ms debounced filters, previous/next pagination, an amber/rust badge by status, a note icon, a click navigating to `/guias/:id`) with 7 Vitest tests; `GuiaDetalheComponent` (a header, an always-visible note block on a light-amber background, an item table with a green/rust/amber badge by `situacaoCalculo`, footer totals, and a Back button) with 9 Vitest tests; `BottomNavComponent` with 5 Vitest tests; `PerfilComponent` with 4 Vitest tests; the `/guias`, `/guias/:id`, and `/perfil` routes in `app.routes.ts` inside `PainelComponent`.

**Not included:** the financial summary (total submitted vs. paid vs. outstanding) — the physician sees status and notes in the MVP; totals are left for phase 2.

### F4.2 — Admin screen with discrepancy auditing

A list of discrepancies classified by severity. A detail view for each with an explanation (from the trace). A "mark as disputed" button.

### F4.3 — Tenant suspension (manual delinquency)

A `Tenant.Status` field (Ativo, Suspenso, Cancelado). An admin screen to change it. Middleware blocks access while suspended. A friendly message.

**Estimate:** 3–5 days. Do not leave it until after the second customer — implement it before.

## Phase 5 — Reports (1–2 weeks)

### F5.1 — Report per physician (period)

Total submitted, paid, outstanding. A breakdown. CSV/PDF export.

### F5.2 — Report per operadora

The same thing, grouped by operadora.

### F5.3 — Discrepancy report

For the admin, a prioritized list of glosas with dispute potential.

## Phase 6 — Pre-production (2 weeks)

### F6.1 — Access logs (LGPD)

`LogAcesso` for relevant events (login, export, permission change). Do not log everything — only what matters for answering "who saw what".

### F6.2 — Backup and monitoring

Automatic Postgres backups. Application Insights / Seq for application logs. Basic alerts (500 errors, high latency).

### F6.3 — Customer documentation

A user manual and an FAQ. Short videos of the main flows.

### F6.4 — E2E tests of the critical flows

Playwright or Cypress for the critical flows:

- The admin creates a guia and the calculation comes out right
- The physician sees their own guias and not other people's
- Reconciliation detects a discrepancy

## Possible cuts

If the schedule gets tight, cut in this order:

1. F5 (aggregate reports) — the recurso (F3.5) already delivers the essentials; analytical reports can wait
2. F4.1 (physician PWA) — the physician uses the responsive admin web, and the PWA moves to phase 2
3. F2.4 (beneficiários as an entity) — a free-text field on the guia instead

**Do not cut:** F0, F1.7 (auth), F2.2/F2.3 (operadoras/procedures/tables), F3.1/F3.2 (guia + calculation), **F3.5 (recurso generation)**, F4.3 (suspension).

The calculation engine (F3.2) **cannot be cut** — it is what produces the VL CORRETO that appears in the recurso and justifies the dispute before the operadora. Without it the system is just a spreadsheet with a PDF.

## Total estimate

- Phase 0: 1 week (in parallel with F1)
- Phase 1: 3–4 weeks
- Phase 2: 2–3 weeks
- Phase 3: 3–4 weeks
- Phase 4: 2–3 weeks
- Phase 5: 1–2 weeks
- Phase 6: 2 weeks

**Full MVP: 12–16 focused weeks with Claude Code helping.**
**Lean MVP (no PWA + no polished reports): 8–10 weeks.**
