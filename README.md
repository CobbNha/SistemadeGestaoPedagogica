# Sistema de Gestão Pedagógica do ISPOTEC

Plataforma institucional integrada para gestão académica, financeira e pedagógica. O sistema será desenvolvido como um monólito modular MERN: uma aplicação React, uma API Node.js/Express e uma base de dados MongoDB partilhada, organizados num único repositório.

## Documentação

- [Arquitectura técnica](docs/arquitetura-tecnica.md) — estrutura do repositório, modelo de dados, API, permissões, segurança e plano de implementação.

## Estado do projecto

Repositório inicializado com a documentação técnica de referência. A implementação da aplicação será feita por fases, começando pela fundação descrita no documento.

## Princípios

- Registos institucionais únicos, reutilizados por todos os módulos.
- Regras de negócio e autorização aplicadas na API, não apenas na interface.
- Alterações académicas e financeiras rastreáveis por auditoria.
- Segredos, dados reais de estudantes e documentos privados nunca são versionados no Git.