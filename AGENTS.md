## Higiene de artefatos locais

- Grave logs, caches, builds, exportações intermediárias e arquivos de teste no local temporário documentado pelo projeto ou em uma pasta fora do repositório. Quando precisar usar uma pasta do repositório, confirme que ela está ignorada pelo Git.
- Ao concluir a tarefa, retire os temporários que ela gerou. Reaproveite dependências instaladas nos projetos ativos e limpe os ambientes que saírem de uso. Preserve fontes, dados locais necessários, entregas finais e os arquivos necessários para reproduzi-las.
- Mova artefatos únicos ou históricos para o armazenamento autorizado do projeto e confira a integridade e a abertura da cópia antes de liberar o espaço local. Para projetos versionados, confira `git status --short` e inclua no commit apenas os arquivos da tarefa.
