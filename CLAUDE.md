# Jarvis + Life Dashboard

Sistema pessoal do usuário: painel da semana (tarefas, hábitos, XP), o assistente Jarvis e a memória no Obsidian. Veja `README.md` e `docs/`.

## Segundo cérebro (os livros do usuário)

O vault do Obsidian fica em `~/SEGUNDO CÉREBRO` (caminho no `.env`, em `OBSIDIAN_VAULT_PATH`). Ele tem dois cérebros, feitos só com os livros da biblioteca do usuário:

- `biblioteca/principal/`: marketing, negócios, mentalidade, desenvolvimento pessoal. É a base para aulas, produtos, funis, páginas de venda e comunicação.
- `biblioteca/academico/`: livros de faculdade, para artigos, mestrado e doutorado.

Quando o usuário pedir para construir algo "com base no cérebro" (ou no Obsidian, ou nos livros):

1. Leia `~/SEGUNDO CÉREBRO/CLAUDE.md` e `~/SEGUNDO CÉREBRO/biblioteca/Catálogo.md` e siga as regras do vault.
2. Busque nos livros com `grep -ril` dentro de `biblioteca/` e leia os trechos relevantes. Cada pasta de livro tem um índice (`<Título>.md`) e partes numeradas (`001 - ...md`).
3. Diga de qual livro veio cada ideia: título, autor e `[p. X]`. `[p. X]` é a página do PDF, não a impressa: em trabalho acadêmico, avise que a página precisa ser conferida.
4. Não invente o que os livros dizem. Se não encontrar, diga que não encontrou.

Livros novos entram pelo fluxo de `/Volumes/Dev/projetos/Macbook/ferramentas/LEIA-ME.md`.

## Ao mexer no código

- `npm test` precisa continuar passando. O projeto não tem dependências externas (sem `npm install`).
- O Jarvis só lê `biblioteca/`; ele grava apenas em `ideias/`, `projetos/`, `decisoes/`, `desempenho/` e `rotinas/`.
- A busca do vault guarda as notas em memória e só relê as que mudaram.
- Explique ao usuário em português, de forma curta e uma ideia por vez: ele tem TDAH.
