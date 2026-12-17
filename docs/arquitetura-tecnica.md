# Arquitectura técnica — Sistema de Gestão Pedagógica do ISPOTEC

**Estado:** proposta técnica inicial, sujeita à validação das regras institucionais.  
**Objectivo:** orientar a implementação incremental do sistema num único repositório e evitar decisões incompatíveis entre módulos.

## 1. Princípios e âmbito

- **Monólito modular:** uma aplicação web e uma API, separadas por módulos de negócio. Não começar com microserviços.
- **Dados institucionais partilhados:** estudantes, docentes, cursos e anos lectivos são registados uma vez e referenciados pelos restantes módulos.
- **Responsabilidades claras:** React trata da apresentação; a API valida entradas, permissões e regras; MongoDB persiste os dados.
- **Segurança no servidor:** esconder menus não concede nem revoga permissões. Cada operação e cada recurso consultado são autorizados na API.
- **Evolução por fases:** implementar primeiro a fundação; activar módulos e portal do estudante em etapas.
- **Rastreabilidade:** operações sensíveis, em particular alterações de notas e movimentos financeiros, deixam registo auditável.

A proposta não define ainda regras institucionais como escalas de avaliação, limites de faltas, prazos, taxas, retenção documental ou fórmula de médias. Estes valores devem ser aprovados pelo ISPOTEC e configurados explicitamente; não devem ser inferidos nem fixados no código sem validação.

## 2. Arquitectura da aplicação

```text
Navegador
  └── React (client)
       └── HTTPS /api/v1
            └── Node.js + Express (server)
                 ├── autenticação, autorização e validação
                 ├── módulos e serviços de negócio
                 └── MongoDB (base de dados institucional)

GitHub: código, documentação, revisões e automações CI
Armazenamento privado: documentos enviados, fora do Git e da base MongoDB
```

O frontend e a API podem ser publicados como aplicações separadas ou atrás do mesmo domínio. Preferir o mesmo domínio/origem para simplificar cookies seguros e protecção CSRF. O MongoDB deve estar numa rede privada, com cópias de segurança e recuperação testada. Ficheiros (justificativos, documentos académicos e recibos) devem ficar num serviço privado de object storage; a base de dados guarda apenas metadados e uma chave opaca do objecto.

### Tecnologias propostas

- **Frontend:** React, TypeScript e Vite; componentes acessíveis e layouts adaptáveis a computador, tablet e telemóvel.
- **Backend:** Node.js, Express e TypeScript; API REST versionada em `/api/v1`.
- **Persistência:** MongoDB com Mongoose (ou camada equivalente escolhida antes de iniciar os modelos), migrações/versionamento de índices e validação explícita.
- **Testes:** testes unitários de serviços e permissões, testes de integração da API e testes de interface para percursos críticos.
- **CI:** GitHub Actions para instalação reproduzível, lint, verificação de tipos e testes; não publicar segredos nos logs.

As versões concretas devem ser escolhidas no início da implementação, fixadas nos ficheiros de dependências/lockfile e actualizadas com revisão.

## 3. Estrutura proposta do repositório

```text
SistemadeGestaoPedagogica/
├── client/
│   ├── src/
│   │   ├── app/                 # arranque, providers e configuração
│   │   ├── components/          # componentes reutilizáveis
│   │   ├── layouts/             # navegação e estrutura visual
│   │   ├── modules/
│   │   │   ├── dashboard/
│   │   │   ├── cadastros/       # cursos, ciclos, disciplinas e turmas
│   │   │   ├── academico/       # estudantes, matrículas, notas e presenças
│   │   │   ├── financeiro/
│   │   │   ├── docentes/
│   │   │   ├── graduacao/
│   │   │   ├── projetos/
│   │   │   ├── eventos/
│   │   │   └── relatorios/
│   │   ├── services/            # cliente HTTP e integração com API
│   │   ├── routes/
│   │   └── styles/
│   └── package.json
├── server/
│   ├── src/
│   │   ├── config/              # ambiente, MongoDB e configuração
│   │   ├── middleware/          # autenticação, autorização, erros e validação
│   │   ├── modules/
│   │   │   ├── auth/
│   │   │   ├── users/           # utilizadores, perfis e permissões
│   │   │   ├── students/
│   │   │   ├── teachers/
│   │   │   ├── courses/         # cursos, ciclos, anos, disciplinas e turmas
│   │   │   ├── academic/        # matrículas e avaliações
│   │   │   ├── attendance/
│   │   │   ├── finance/
│   │   │   ├── graduation/
│   │   │   ├── projects/
│   │   │   ├── events/
│   │   │   ├── follow-up/
│   │   │   └── reports/
│   │   ├── shared/              # logger, erros, paginação e utilitários
│   │   ├── app.ts
│   │   └── server.ts
│   └── package.json
├── docs/
│   └── arquitetura-tecnica.md
├── .github/workflows/           # CI e verificações
├── .env.example                 # nomes de variáveis, sem valores secretos
├── .gitignore
├── package.json                 # scripts/workspaces, se necessário
└── README.md
```

Cada módulo do servidor deve manter próximos os seus routes/controllers, schemas, validação, serviços, políticas e testes. Controllers devem ser finos: traduzem HTTP para chamadas de serviço e respostas; regras de negócio não pertencem aos componentes React nem aos controllers.

## 4. Modelo de dados MongoDB

Usar colecções separadas para entidades que crescem, têm ciclo de vida próprio ou são consultadas independentemente. Referenciar documentos através de IDs; incorporar apenas dados pequenos, estáveis e frequentemente lidos em conjunto. Não duplicar informação de estudante, docente ou curso dentro de cada módulo. Usar `createdAt`, `updatedAt`, estado e, quando aplicável, `archivedAt`/`archivedBy` nos registos de negócio.

### Colecções iniciais

| Colecção | Conteúdo e relações principais |
| --- | --- |
| `users` | Conta, hash da palavra-passe, estado e referência opcional a `student` ou `teacher`; nunca guardar palavra-passe em texto simples. |
| `roles` | Perfis atribuíveis e respectivas permissões. |
| `permissions` | Acções autorizáveis, por exemplo `finance.payments.create` ou `academic.grades.approve`. |
| `students` | Ficha institucional e número de estudante único. |
| `teachers` | Ficha do docente e identificador institucional, se aplicável. |
| `academicYears` | Ano lectivo, datas e estado. |
| `courses` | Cursos, código e estado. |
| `cohorts` | Ciclo/turma de ingresso, ligado a curso e ano lectivo. |
| `subjects` | Catálogo de disciplinas. |
| `classes` | Turma/grupo ligado ao ciclo e ano lectivo. |
| `enrollments` | Relação estudante–ciclo/ano e situação académica. |
| `teachingAssignments` | Atribuição de docente, disciplina e turma. |
| `assessments` | Avaliações definidas para uma atribuição de ensino. |
| `grades` | Resultado de avaliação por matrícula; autor, estado e histórico de validação. |
| `attendanceSessions` | Aula realizada, ligada à atribuição de ensino. |
| `attendanceRecords` | Presença/ausência por sessão e matrícula; justificativo referenciado por metadados privados. |
| `feePlans` | Regras/taxas por curso, ano lectivo e período, aprovadas pela instituição. |
| `charges` | Valores devidos por estudante/matrícula, com saldo derivável dos movimentos. |
| `payments` | Recebimentos imutáveis, referência/recibo e utilizador que os registou. |
| `paymentAllocations` | Aplicação de um pagamento a uma ou mais cobranças/prestações. |
| `debtAgreements` | Acordos associados às cobranças de um estudante. |
| `installments` | Prestações do acordo, datas e estado de liquidação. |
| `graduationProcesses` | Processo de conclusão ligado à matrícula e respectivos estados. |
| `teacherObservations` | Observações/avaliações de docentes, acesso restrito. |
| `projects`, `events` | Projectos institucionais, eventos e responsáveis. |
| `followUpPlans` | Acções, responsáveis e prazos resultantes de acompanhamento. |
| `notifications` | Avisos dirigidos a utilizadores; não substituem registos de negócio. |
| `auditLogs` | Actor, data, acção, recurso, identificador do recurso e alterações permitidas. |
| `systemSettings` | Parâmetros institucionais versionados e auditados. |

Os nomes e a granularidade são uma proposta de partida, não uma migração já executada. Campos pessoais, financeiros e disciplinares devem ser minimizados e acessíveis apenas a quem deles necessita.

### Relações centrais

```text
Course ──< Cohort ──< Class
   │          │           └──< TeachingAssignment >── Teacher
   └──< Subject                     │
                                    └── Subject
Student ──< Enrollment >── Cohort / AcademicYear
                   ├──< Grade >── Assessment >── TeachingAssignment
                   ├──< AttendanceRecord >── AttendanceSession
                   ├──< Charge >── FeePlan
                   └── GraduationProcess
Enrollment/Charge ──< PaymentAllocation >── Payment
Charge ──< DebtAgreement ──< Installment
```

A matrícula é a ligação explícita do percurso do estudante a um ciclo e ano lectivo; notas, assiduidade, cobranças e graduação devem apontar para essa matrícula, não apenas para o estudante. As relações devem ser verificadas pelo servidor para evitar referências a estudante, turma ou ano incompatíveis.

### Índices e consistência

- Índices únicos em `users.email` normalizado, `students.studentNumber` e códigos institucionais aplicáveis.
- Índices compostos únicos para impedir duplicação de matrícula (por exemplo, estudante + ano lectivo + ciclo), avaliação por matrícula e registo de presença por sessão + matrícula.
- Índices de consulta em `academicYearId`, `courseId`, `cohortId`, `classId`, `studentId`, `teacherId`, datas e estados, de acordo com filtros dos ecrãs/relatórios.
- Definir explicitamente campos obrigatórios, enumerações, valores monetários em unidades inteiras mínimas ou formato decimal seguro, e validações de referência.
- Usar transacções MongoDB para operações que actualizam vários documentos relacionados, como registar pagamento e alocar saldo. O ambiente MongoDB deve suportar transacções (replica set/cluster). Se uma transacção falhar, devolver erro e não apresentar sucesso parcial.
- Pagamentos e alterações de notas aprovadas não são apagados silenciosamente. Correcções devem seguir um fluxo explícito de estorno/revisão, com actor, motivo e auditoria.
- Saldo deve ser calculável a partir de cobranças, pagamentos e alocações; qualquer valor materializado deve ser reconciliável.

## 5. API e regras de negócio

Todas as rotas privadas exigem sessão autenticada e autorização. Usar JSON, códigos HTTP consistentes, validação de payload e paginação/filtros para listas. Respostas de erro não devem expor stack traces nem dados pessoais. Datas devem usar ISO 8601 e a política de fuso horário institucional deve ser definida antes dos relatórios.

### Rotas REST iniciais

| Área | Exemplos de endpoints |
| --- | --- |
| Sessão | `POST /api/v1/auth/login`, `POST /auth/logout`, `GET /auth/me` |
| Utilizadores/perfis | `GET/POST /users`, `PATCH /users/:id`, `GET/POST /roles`, `GET /permissions` |
| Cadastros | `/academic-years`, `/courses`, `/cohorts`, `/subjects`, `/classes` |
| Estudantes/docentes | `/students`, `/teachers` |
| Académico | `/enrollments`, `/teaching-assignments`, `/assessments`, `/grades` |
| Presenças | `/attendance-sessions`, `/attendance-sessions/:id/records` |
| Financeiro | `/fee-plans`, `/charges`, `/payments`, `/debt-agreements`, `/installments` |
| Coordenação | `/teacher-observations`, `/projects`, `/events`, `/follow-up-plans` |
| Graduação | `/graduation-processes` |
| Transversal | `/reports`, `/notifications`, `/audit-logs` (leitura restrita) |

Os métodos exactos devem reflectir a operação e a política de autorização. Por exemplo, validar uma nota pode ser uma acção explícita (`POST /grades/:id/approve`), distinta de editar. Operações financeiras sensíveis devem aceitar uma chave de idempotência para impedir duplicação por repetição de pedido.

### Eventos entre módulos

Começar com serviços de aplicação síncronos no backend e notificações persistidas; não introduzir fila distribuída antes de existir necessidade operacional. Exemplos de regras a confirmar/configurar:

- Registo de pagamento → criar o recebimento, alocar às cobranças, recalcular saldo, emitir referência de recibo e registar auditoria na mesma operação transaccional.
- Presença/nota → recalcular indicadores de risco apenas com fórmulas e limiares aprovados, criar alerta e encaminhamento para o perfil competente.
- Acordo/prestação vencida → actualizar estado e notificar o sector financeiro; não alterar pagamentos existentes.
- Defesa confirmada → criar/actualizar evento de agenda sem duplicação.
- Observação docente aprovada → criar plano de acompanhamento com responsável e prazo, conforme política de acesso.

Alertas são derivados dos registos de origem e devem ser deduplicáveis; a falha ao enviar uma notificação não pode desfazer um pagamento já confirmado.

## 6. Autenticação, autorização e auditoria

### Sessões

Recomenda-se autenticação individual com palavra-passe armazenada através de algoritmo de hash adequado (por exemplo, Argon2id ou bcrypt com parâmetros actuais). Usar sessões do lado do servidor e cookie `HttpOnly`, `Secure` em produção, `SameSite` apropriado, expiração e rotação após autenticação. Proteger operações mutáveis contra CSRF; limitar tentativas de login e registar eventos de acesso relevantes. Recuperação de acesso e MFA podem ser definidos como requisito institucional antes da publicação.

### RBAC e âmbito do recurso

Permissões com acções distintas: `read`, `create`, `update`, `approve`, `archive` e, quando indispensável, `export`. O servidor aplica a permissão em cada rota e verifica também o âmbito do recurso (por exemplo, docente apenas nas atribuições que lhe pertencem; estudante apenas na própria matrícula). A interface pode ocultar acções não permitidas, mas isso é apenas apresentação.

| Perfil | Acesso de referência (ajustável pelo Super Administrador) |
| --- | --- |
| Super Administrador | Configuração e acesso total, com auditoria obrigatória; evitar uso quotidiano partilhado. |
| Direcção Geral | Consulta institucional e relatórios; aprovações específicas só se atribuídas. |
| Coordenação Pedagógica | Supervisão académica, acompanhamento e observações; sem registo de pagamentos por defeito. |
| Registo Académico | Cadastros académicos, matrículas, notas e graduação, segundo o fluxo de validação. |
| Sector Financeiro | Cobranças, pagamentos, acordos, recibos e relatórios financeiros. |
| Docente | Turmas/disciplinas atribuídas, lançamento de notas e presenças dentro do período autorizado. |
| Estudante | Apenas consulta dos próprios dados; fase posterior, sem acesso ao portal na primeira entrega. |

Cada alteração de permissões e cada operação sensível deve ser auditada. Os logs não devem guardar palavras-passe, tokens, documentos completos nem dados de pagamento desnecessários. Acesso a dados financeiros, observações e documentos deve ser restrito e testado explicitamente.

## 7. Segurança, privacidade e operação

- HTTPS/TLS em todos os ambientes publicados; configuração segura de Express, cabeçalhos, limites de pedido e CORS restritivo.
- Validar e normalizar entradas no servidor; proteger contra injecção, força bruta e enumeração de contas; aplicar limites de taxa em autenticação e operações sensíveis.
- Segredos apenas em variáveis seguras do ambiente/gestor de segredos. `.env.example` contém nomes e valores fictícios; `.env` e ficheiros reais são ignorados pelo Git.
- Não publicar dados reais de estudantes, documentos, recibos, backups ou credenciais no repositório, issues ou logs de CI.
- Object storage privado com autorização temporária e curta para downloads, validação de tipo/tamanho e política de retenção aprovada.
- Backups cifrados, acesso mínimo, monitorização e testes documentados de recuperação; retenção definida pelo ISPOTEC.
- Arquivamento lógico quando apropriado, com política de retenção e correcção definida para cada classe de registo; não prometer eliminação/retensão automática sem aprovação institucional.
- Registos de auditoria protegidos contra edição por utilizadores comuns e com acesso restrito.
- Aplicar actualizações de dependências com revisão e verificações de segurança no CI.

## 8. Organização do GitHub e fluxo de alterações

- `main`: versão estável; proteger contra push directo e exigir revisão e CI verde.
- `develop`: integração das funcionalidades aprovadas para a próxima versão.
- `feature/<assunto>`: alterações focadas, abertas como Pull Request para `develop`.
- Promover `develop` para `main` através de Pull Request após validação funcional e operacional.
- Cada Pull Request descreve âmbito, testes e alterações a dados/API; não incluir dados pessoais ou segredos.
- GitHub Actions deve executar lint, verificação de tipos, testes e build. Deploy deve ocorrer apenas em ambiente configurado, com credenciais protegidas.

## 9. Plano de implementação e critérios de conclusão

### Fase 1 — Fundação e piloto

1. Criar estrutura `client/` e `server/`, scripts de desenvolvimento, formatação, lint e verificação de tipos.
2. Configurar ambientes e ligação MongoDB; health check sem expor segredos; definir estratégia de migração e índices.
3. Implementar tratamento central de erros, validação de payload, logging seguro e testes.
4. Implementar sessão, login/logout, utilizadores, perfis, permissões e primeiro utilizador Super Administrador por configuração segura; não incluir credenciais no código.
5. Implementar cadastros de anos lectivos, cursos, ciclos, disciplinas, turmas, estudantes e docentes, com índices e validação de referências.
6. Criar layout institucional ISPOTEC responsivo e navegação protegida; indicadores só podem ser ligados a dados reais.
7. Validar o piloto de Enfermagem com utilizadores autorizados e dados de teste anonimizados.

**Aceitação:** aplicação e API arrancam; MongoDB conecta; login/logout e autorização funcionam no servidor; registos base são validados e consultáveis; testes cobrem acesso negado e duplicados; nenhum segredo/dado real está no Git.

### Fase 2 — Gestão académica

Matrículas, atribuições docentes, avaliações/notas, aprovações, presenças, cálculo de resultados e histórico. Aprovar previamente escalas, fórmulas, períodos de lançamento e limites de faltas.

### Fase 3 — Gestão financeira

Planos de taxas, cobranças, pagamentos, alocações, recibos, dívidas, acordos e extractos. Definir regras contabilísticas, cancelamentos/estornos e aprovações; testar transacções, idempotência e reconciliação de saldos.

### Fase 4 — Coordenação e conclusão

Observações docentes, projectos, eventos, acompanhamento, processos de conclusão e graduação, com acesso por âmbito e fluxos de aprovação.

### Fase 5 — Relatórios e inteligência

Painéis derivados de dados reais, relatórios por curso/ciclo, exportações controladas, notificações e auditoria centralizada. Verificar que relatórios respeitam o mesmo controlo de acesso das páginas de origem.

### Fase 6 — Portal do estudante

Activar conta e acesso próprio, consulta de notas, assiduidade, situação financeira, recibos e conclusão. Fazer revisão de segurança e testes de autorização por propriedade antes da publicação.

## 10. Decisões a validar antes do desenvolvimento

1. Confirmar responsáveis institucionais para aprovar regras académicas, financeiras e de retenção de dados.
2. Definir moeda, fuso horário, formatos de identificadores, calendário lectivo e regras de numeração de recibos.
3. Confirmar escala/fórmula de notas, política de faltas, estados de matrícula e fluxos de aprovação.
4. Definir perfis efectivos, separação de funções financeiras, necessidade de MFA e processo de recuperação de contas.
5. Escolher fornecedor de alojamento, MongoDB com suporte a transacções, armazenamento privado, backups e ambientes de teste/produção.
6. Determinar se estudantes terão acesso já no piloto ou apenas na fase do portal.

Estas decisões devem ser registadas e revistas antes de transformar esta proposta em regras obrigatórias de implementação.