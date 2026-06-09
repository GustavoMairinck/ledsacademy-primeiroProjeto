# Prova de Conceito – Curso de Git e GitHub
 
**Aluno:** Gustavo Mairinck  
**Curso:** Git e GitHub – LEDS Academy  
**Data:** Junho de 2026
 
---
 
## Objetivo
 
Comprovar a realização do curso de Git e GitHub por meio da apresentação dos repositórios criados, das atividades desenvolvidas e das evidências práticas de uso dos principais conceitos aprendidos ao longo do curso.
 
---
 
## Repositórios no GitHub
 
| Repositório | Link | Descrição |
|---|---|---|
| Meu-projeto | [github.com/GustavoMairinck/Meu-projeto](https://github.com/GustavoMairinck/Meu-projeto) | Repositório pessoal criado do zero com `git init`, commits e histórico de versões |
| aprendendo-fork | [github.com/GustavoMairinck/aprendendo-fork](https://github.com/GustavoMairinck/aprendendo-fork) | Repositório clonado para praticar `git clone` e colaboração via fork |
| ledsacademy-primeiroProjeto | [github.com/GustavoMairinck/ledsacademy-primeiroProjeto](https://github.com/GustavoMairinck/ledsacademy-primeiroProjeto) | Projeto do LEDS Academy clonado e sincronizado com `git pull origin main` |
 
---
 
## Evidências das Atividades
 
### 1. Clonagem de Repositório — `git clone`
> Uso do comando `git clone` para baixar o repositório remoto `aprendendo-fork` para a máquina local. O terminal exibe a contagem e recepção dos objetos e a resolução dos deltas, confirmando que o clone foi concluído com sucesso.
 
### 2. Histórico de Commits — `git log --stat`
> Uso do comando `git log --stat` exibindo o histórico completo de commits do repositório `Meu-projeto`, com dois commits registrados: *"primeiro commit: adicionado main"* e *"nova funcionalidade adicionada"*, com autor, data e arquivos modificados.
 
### 3. Arquivos Versionados no Sistema de Arquivos
> Estrutura da pasta `Meu-projeto` contendo o diretório oculto `.git` e o arquivo `main.py`, comprovando que o projeto está devidamente inicializado e versionado localmente.
 
### 4. Inicialização e Configuração de Repositório Remoto
> Uso dos comandos `git init` para inicializar o repositório local e `git remote add origin` para vincular ao repositório remoto no GitHub. A verificação com `git remote -v` confirma que a URL foi configurada corretamente para operações de fetch e push.
 
### 5. Clonagem do Projeto LEDS Academy
> Clonagem do repositório `ledsacademy-primeiroProjeto` do GitHub, com o arquivo `README.md` aparecendo na árvore de arquivos do VS Code após a operação, e o terminal exibindo o resultado completo da clonagem.
 
### 6. Sincronização com o Repositório Remoto — `git pull`
> Uso do comando `git pull origin main` para buscar e integrar as atualizações do branch `main` do repositório remoto para a cópia local, demonstrando o fluxo de colaboração e sincronização com o GitHub.
 
---
 
## Principais Comandos Utilizados
 
```bash
# Inicializar um repositório
git init
 
# Clonar um repositório remoto
git clone <url>
 
# Adicionar arquivos ao stage
git add .
 
# Fazer um commit
git commit -m "mensagem do commit"
 
# Ver histórico de commits
git log --stat
 
# Configurar repositório remoto
git remote add origin <url>
git remote -v
 
# Sincronizar com o repositório remoto
git pull origin main
git push origin main
```
 
---
 
 
---
 
*Gustavo Mairinck · LEDS Academy – Curso de Git e GitHub · Junho de 2026*
