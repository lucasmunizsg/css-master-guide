# CLAUDE.md — CSS Master Guide

## Visão Geral do Projeto

Este repositório é um guia de referência completo sobre CSS, cobrindo desde propriedades básicas até técnicas avançadas como animações, transformações 3D, Flexbox e Grid. O conteúdo é organizado em módulos progressivos dentro de pastas numeradas.

## Fluxo de Desenvolvimento

### Spec-Driven Development (speckit)

Adote o fluxo de desenvolvimento orientado a especificações inspirado no [speckit](https://github.com/dceoy/speckit-agent-skills) e no [autospec](https://github.com/ariel-frischer/autospec):

- **Antes de implementar** qualquer novo módulo CSS ou feature, crie um arquivo de especificação descrevendo o objetivo, os exemplos de uso e os critérios de aceite.
- Use `/spec` ou skills de especificação para rascunhar a estrutura antes de escrever código.
- Especificações devem descrever comportamento observável (o quê), não implementação (como).
- Mantenha specs em sincronia com o código: se a implementação muda, atualize a spec.

### Stack de Ferramentas (gstack)

O fluxo de trabalho segue os princípios do [gstack](https://github.com/garrytan/gstack) — um conjunto de ferramentas e papéis opinionados para desenvolvimento com Claude Code:

- **CEO / Estratégia**: Defina claramente o objetivo antes de pedir implementação.
- **Designer**: Para mudanças visuais em CSS, descreva o resultado esperado visualmente.
- **Eng Manager**: Quebre tarefas grandes em incrementos revisáveis e commitable.
- **Release Manager**: Faça commits atômicos e descritivos; use branches por feature.
- **Doc Engineer**: Documente exemplos de uso nos arquivos `.md` do módulo correspondente.
- **QA**: Valide mudanças abrindo os arquivos HTML em browser antes de commitar.

## Habilidades Disponíveis (Skills)

Use as seguintes skills via `/` no Claude Code:

| Skill | Quando usar |
|---|---|
| `/run` | Abrir arquivos HTML no browser para validar mudanças visuais |
| `/verify` | Confirmar que uma alteração CSS produziu o resultado esperado no browser |
| `/code-review` | Revisar diff antes de commitar novos módulos ou refatorações |
| `/security-review` | Revisar mudanças que envolvam inputs de usuário, formulários ou scripts inline |
| `/simplify` | Limpar CSS duplicado, remover regras desnecessárias ou consolidar seletores |
| `/deep-research` | Pesquisar compatibilidade de propriedades CSS, especificações W3C ou casos de uso |
| `/review` | Revisar Pull Requests abertos neste repositório |
| `/init` | Reinicializar este CLAUDE.md caso a estrutura do projeto mude significativamente |

## Segurança — OWASP Top Ten

Este é um projeto educacional com HTML e CSS estáticos. Mesmo assim, aplique as diretrizes do [OWASP Top Ten](https://github.com/OWASP/www-project-top-ten) onde aplicável:

- **A03 — Injection**: Nunca interpole variáveis externas em CSS gerado dinamicamente ou em atributos `style` via JavaScript sem sanitização.
- **A05 — Security Misconfiguration**: Não adicione scripts inline (`<script>`) nos arquivos de exemplo sem necessidade explícita.
- **A07 — Identification & Authentication Failures**: Se o projeto evoluir para incluir formulários, nunca armazene dados sensíveis em CSS custom properties expostas ao DOM.
- **A09 — Security Logging & Monitoring**: Ao adicionar exemplos com `fetch()` ou recursos externos, use apenas origens confiáveis e HTTPS.

Execute `/security-review` antes de qualquer merge que introduza JavaScript, formulários ou recursos de terceiros.

## Estrutura de Arquivos

```
css-master-guide/
├── 01.get-start-css/       # Fundamentos e sintaxe
├── 02.css-with-text/       # Propriedades de tipografia
├── 03.box-layout/          # Box model
├── 04.css-background/      # Backgrounds e imagens
├── 05.css-list-table/      # Listas e tabelas
├── 06.css-border/          # Bordas e border-radius
├── 07.css-position/        # Posicionamento
├── 08.css-shadow/          # Sombras
├── 09.css-transition/      # Transições
├── 10.css-2d-transform/    # Transformações 2D
├── 11.css-3d-transforms/   # Transformações 3D
├── 12.css-animation/       # Animações
├── 13.css-multiple-columns/# Multi-colunas
├── 14.css-filters/         # Filtros CSS
├── 15.css-flex/            # Flexbox
├── 16.css-user-interface/  # UI e interatividade
├── 17.media/               # Media queries
├── 18.css-gradient/        # Gradientes
├── master.css              # Arquivo de referência central
└── all-css-properties.md   # Referência completa de propriedades
```

## Padrões de Commit

```
feat(módulo): adiciona exemplo de <propriedade>
fix(módulo): corrige comportamento de <seletor> em <browser>
docs(módulo): atualiza exemplos e explicações
refactor(módulo): consolida regras duplicadas
```

## Referências Externas

- [speckit-agent-skills](https://github.com/dceoy/speckit-agent-skills) — Skills de agente para fluxo spec-driven
- [gstack](https://github.com/garrytan/gstack) — Setup opinionado de Claude Code com papéis especializados
- [OWASP Top Ten](https://github.com/OWASP/www-project-top-ten) — Referência de segurança para desenvolvimento web
- [MDN CSS Reference](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference) — Documentação oficial CSS
- [W3Schools CSS](https://www.w3schools.com/css/) — Referência e playground CSS
