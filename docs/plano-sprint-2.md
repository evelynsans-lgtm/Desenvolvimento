# Sprint 2 — Qualidade, revisão e validação

**Projeto:** Repositório Desenvolvimento  
**Componentes:** CARDEVS — Desenvolvimento de Software e CARPJI1 — Projeto Integrador 1  
**Plataforma de acompanhamento e entrega:** Ecad

## 1. Objetivo

Dar continuidade ao trabalho da Sprint 1, aplicando boas práticas de desenvolvimento colaborativo com Git e GitHub. A equipe deverá organizar as tarefas, melhorar a qualidade do código e validar o funcionamento do projeto.

## 2. Organização da aula

| Etapa | Atividade |
|---|---|
| Revisão | Retomar as entregas da Sprint 1, verificar pendências e atualizar a branch principal. |
| Orientação | Conversar sobre qualidade de código, commits, branches, Pull Requests e revisão. |
| Prática em equipe | Desenvolver melhorias em partes pequenas, registrar commits e solicitar feedback. |
| Validação | Revisar as alterações, testar o projeto e conferir a entrega. |

## 3. Boas práticas de trabalho

### Commits pequenos e completos
- Fazer commits que representem uma alteração específica.
- Usar mensagens claras, por exemplo: `Melhora a organização da página inicial`.
- Evitar juntar várias mudanças sem relação no mesmo commit.
- Conferir os arquivos alterados antes de confirmar o commit.

### Pull Requests em rascunho
- Abrir um Pull Request como rascunho quando a alteração ainda estiver em desenvolvimento.
- Explicar o que foi feito e o que ainda falta.
- Solicitar feedback antecipado da equipe.
- Marcar como pronto para revisão quando estiver concluído.

### Revisão cruzada
- Um integrante deve revisar o trabalho de outro.
- Conferir organização, indentação, nomes, links e consistência visual.
- Registrar sugestões e corrigir os problemas antes da integração.

## 4. Fluxo de desenvolvimento

1. Atualizar a branch principal:
   ```bash
   git switch main
   git pull origin main
   ```
2. Mudar para a branch de integração:
   ```bash
   git switch Desenvolvimento
   git pull origin Desenvolvimento
   ```
3. Criar uma branch específica para a tarefa:
   ```bash
   git switch -c feature/nome-da-melhoria
   ```
4. Fazer as alterações nos arquivos do projeto.
5. Conferir o que foi modificado:
   ```bash
   git status
   git diff
   ```
6. Registrar uma alteração por commit:
   ```bash
   git add arquivo-alterado
   git commit -m "Descreve a melhoria realizada"
   ```
7. Enviar a branch ao GitHub:
   ```bash
   git push -u origin feature/nome-da-melhoria
   ```
8. Abrir um Pull Request direcionado à branch `Desenvolvimento`, solicitar revisão e corrigir os apontamentos.
9. Após a aprovação, integrar a alteração à branch `Desenvolvimento`.
10. Testar novamente o projeto integrado e registrar a entrega no Ecad.

## 5. Resolução de conflitos

1. Ler os arquivos indicados pelo Git.
2. Localizar os trechos marcados como conflito.
3. Conversar com a equipe e decidir qual conteúdo deve permanecer.
4. Remover os marcadores de conflito e salvar o arquivo.
5. Testar o projeto.
6. Adicionar os arquivos corrigidos e concluir o commit ou a integração.

Não substituir alterações de colegas sem verificar o conteúdo com a equipe.

## 6. Checklist de validação

- [ ] Os arquivos do projeto estão organizados.
- [ ] As páginas ou funcionalidades principais abrem corretamente.
- [ ] Links, imagens e recursos utilizados funcionam.
- [ ] Não há erros evidentes de conteúdo ou formatação.
- [ ] O projeto foi testado nos cenários previstos pela equipe.
- [ ] As alterações foram revisadas por outro integrante.
- [ ] O Pull Request contém descrição e checklist.
- [ ] Os conflitos, se existirem, foram resolvidos.
- [ ] A equipe registrou a entrega e as evidências no Ecad.

## 7. Pontuação sugerida — 100 pontos

| Critério | Pontos |
|---|---:|
| Organização das tarefas e branches | 15 |
| Commits pequenos, completos e descritivos | 15 |
| Pull Request e solicitação de feedback | 20 |
| Revisão cruzada e correções | 20 |
| Testes integrados e validação do projeto | 20 |
| Registro e entrega no Ecad | 10 |
| **Total** | **100** |

## 8. Comandos de consulta rápida

| Comando | Finalidade |
|---|---|
| `git status` | Verificar o estado dos arquivos. |
| `git branch` | Listar branches locais. |
| `git switch nome-da-branch` | Trocar de branch. |
| `git pull origin nome-da-branch` | Atualizar a branch local. |
| `git diff` | Conferir alterações ainda não registradas. |
| `git log --oneline` | Consultar o histórico de commits. |
| `git push` | Enviar commits ao GitHub. |

## 9. Entrega

Ao final, a equipe deverá apresentar o projeto testado, as branches e os commits organizados, o Pull Request revisado e as evidências solicitadas pelo professor registradas na plataforma Ecad.

**Atenção:** esta documentação organiza o planejamento da Sprint 2. A execução dos testes, a revisão pelos colegas e o envio da atividade no Ecad precisam ser realizados pela equipe.
