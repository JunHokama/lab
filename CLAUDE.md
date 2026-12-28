# CLAUDE.md

Laboratório pessoal de experimentos em DevOps, IA e lógica. O foco é aprender: prefira código simples e legível a abstrações de produção.

## Estrutura

- Cada experimento fica em `<area>/<nome-em-kebab-case>/`, com área `devops`, `ia` ou `logica`.
- Experimentos são independentes: dependências e configuração ficam na pasta de cada um, não na raiz. Não compartilhe código entre eles.
- Não há build ou teste global. Consulte o README do experimento para saber como rodá-lo.

## Ao criar um experimento

- Inclua um `README.md` com Objetivo, Como rodar e Aprendizados.
- Deixe Aprendizados para eu preencher, a menos que eu peça; não invente resultados.

## Convenções

- Documentação em português; nomes de código em inglês.
- Explique o porquê das decisões não óbvias, já que o objetivo é aprender.
- Em `logica/`, se eu estiver resolvendo um desafio, dê dicas antes da solução completa.

## Segurança

O repositório é público.

- Nunca versione chaves, tokens, senhas, `.env`, `*.tfstate`, kubeconfig, IPs ou hosts internos, nem dados de trabalho ou de clientes.
- Leia segredos de variáveis de ambiente e documente-as em um `.env.example` com valores fictícios.
- Peça confirmação antes de executar algo que crie recursos pagos ou altere infraestrutura real.
