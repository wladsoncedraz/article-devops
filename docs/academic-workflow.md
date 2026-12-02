# Fluxo acadêmico para o artigo IFMT

## Alcance

Regras persistentes para apoio automatizado à produção e revisão acadêmica
do artigo *Observabilidade aplicada à cultura DevOps na Administração Pública*.
O enunciado de cada atividade e as decisões documentadas do grupo prevalecem
sobre sugestões genéricas de ferramentas.

## Pacotes externos de skills

- **RCS Skills Acadêmicas:** https://github.com/cardososampaio/rcs-skills-academicas
  — referência verificada: 8e0ae7169c13a07a5b3b0b48f38e783d96ccb73f.
- **Reviewers Against You:** https://github.com/viniciusNoleto/reviewers-against-you
  — referência verificada: 576013c33b288d38ab6732f57fc2c8785dc00189.

As skills não estão vendorizadas neste repositório. Para utilizá-las no
harness local, instalar suas pastas completas e dependências conforme os
READMEs oficiais; conferir licença e scripts antes de executar. **Não declarar
uma skill instalada ou executada apenas por conhecer seu protocolo.**

### Seleção proporcional

| Operação | Recurso principal | Condição |
|---|---|---|
| Redigir e revisar | escritaacademica | Preservar argumentos e fontes |
| Parecer acadêmico | parecerista-academico | Crítica localizada e qualitativa |
| Fichar trabalhos | fichamento-academico | Acesso ao material e localização recuperável |
| Atualizar literatura | busca-academica | Pesquisa autorizada e registrada |
| Ajustar instruções | melhorar-prompts-academicos | Necessidade concreta |
| Revisão adversarial | reviewers-against-you | Banca simulada, independente da produção |

## Integridade e rastreabilidade

1. Fixar a main/commit-base e ler o enunciado oficial.
2. Localizar o corpus e registrar se cada fonte foi lida integralmente,
   apenas por resumo ou teve só os metadados verificados.
3. Vincular problema, objetivos, método e evidências disponíveis por matriz.
4. Em redação, distinguir dados documentados, inferência argumentativa,
   hipótese e limitação. DOI não comprova o conteúdo de uma alegação.
5. Submeter mudanças substantivas a parecer independente. Toda crítica deve
   conter trecho/localização, problema, impacto e correção proporcional.
6. A banca adversarial testa também os próprios pareceres. Se não houver
   mecanismo de subagentes, identificar execução adaptada como simulação
   sequencial, não como instalação/execução do plugin original.
7. Testar os documentos LaTeX pertinentes; verificar avisos, bibliografia,
   remissões, paginação e legibilidade dos PDFs.
8. Abrir PR com escopo, justificativa, comandos executados, resultados e
   limitações. A revisão do grupo precede o merge.

## Delimitação atual

A pesquisa utiliza revisão bibliográfica e PRISMA 2020 como diretriz de
relato. O processo de busca e seleção ainda contém informações não
relatadas; não descrevê-las como realizadas. O material atualmente
selecionado não comprova efeitos causais de observabilidade em órgãos
públicos brasileiros. Não impor projeto experimental ou implantação de
arquitetura sem decisão explícita do grupo e redefinição metodológica.

## Confidencialidade

Não publicar nos relatórios de revisão trechos desnecessários de um
manuscrito não publicado. Notas da banca, fichamentos integrais e
materiais auxiliares devem ficar fora dos arquivos versionados, exceto
sínteses aprovadas pelo grupo. Aplicar as políticas institucionais
verificadas para eventual declaração do uso de IA.
