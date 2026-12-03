# Memória de contexto: Plugnostics-Hub

- ID: `PLUGNOSTICS_HUB`
- Escopo: somente este projeto.
- Índice: [Manual Memory System](https://github.com/mrserluiz/MANUAL-MEMORY-SYSTEM/blob/main/memories/INDEX.md).

## Updates

UPDATE > 02/12/26 - 23:02 - M001A

**Objetivo.** Facilitar diagnóstico de um servidor Paper com logs locais separados por tipo de ocorrência e, quando identificável, por plugin.

**Estado verificado no repositório.** A versão documentada é 0.2.2, para Paper 26.3 e Java 25. O projeto separa registros de plugins, atividade de jogadores e erros identificáveis do servidor. Usa leitura incremental e rotação de logs. Nesta versão, painel web, envio externo e configuração legada de GitHub não fazem parte do fluxo ativo documentado.

**Decisões e limites.** Um erro sem plugin identificável não prova que o Paper o causou. A proteção de dados nos logs é parcial; revisar qualquer trecho antes de compartilhar. A documentação indica testes de leitura, atribuição e rotação, mas não comprova o comportamento de uma instalação específica.

**Próxima validação.** Testar em um servidor de homologação com reinício, rotação, erro de plugin e erro sem atribuição. A memória fica em branch de documentação porque um push em `main` dispara o fluxo que publica o artefato experimental.

**Fontes.** [README](../README.md), [configuração](../src/main/resources/config.yml), [testes](../src/test/java/dev/plugnostics/LocalLogStoreTest.java) e [workflow](../.github/workflows/build.yml).

<END UPDATE>
