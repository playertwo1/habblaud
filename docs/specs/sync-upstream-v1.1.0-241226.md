# chore(sync): atualizar fork para Habblaud v1.1.0 (claude stop + aliases em inglês CLI)

**B1 · habblaud · 24/12/2026**

## Fonte e escopo
- Comparar o fork com [Habblaud v1.1.0](https://github.com/marmottajr/habblaud/releases/tag/v1.1.0) e preservar todas as customizações locais. Confirmar ancestrais/commits equivalentes antes de aplicar; usar o menor conjunto necessário e documentar o mapeamento.
- Importar aliases CLI em inglês mantendo as opções em português ([a4ef3a4](https://github.com/marmottajr/habblaud/commit/a4ef3a4)). Importar encerramento da sessão em segundo plano em `claude stop` ([ac5aaa7](https://github.com/marmottajr/habblaud/commit/ac5aaa7)).
## Fora de escopo
- Sem reset do fork, reescrita da main, descarte de customizações ou encerramento de processos de outras sessões.
## Aceite
- Testar aliases equivalentes, stop com e sem sessão ativa e preservação de sessão alheia com processos de teste. Documentar diff restante em relação à tag. Gerar EXE versionado com changelog somente se houver empacotamento desktop suportado; não rotular um pacote CLI como instalador desktop.

## Entrega
- Antes de editar, verificar o estado atual na branch principal e ler a orientação existente no repo. Mapear arquivos, evitar duplicar mudanças já presentes e executar testes, lint e build pertinentes.
- Documentar comandos, SHA, versões e PASS / FAIL / NOT RUN. Para mudança funcional com APK/EXE, manter identidade/assinatura existentes, incrementar a versão e documentar o changelog; não publicar binário sem as validações requeridas.

Esta PR contém somente a especificação. Implementação, testes, build e release: NOT RUN nesta etapa.
