# Anhanguera ADS - Projeto de Software: Gerenciamento de Configuração com Git e GitHub

Repositório criado para a **Aula Prática U4 A1 - Gerenciamento de Configuração**, da disciplina **Projeto de Software** (Unidade 4 - Projeto de Software avançado), do curso de Análise e Desenvolvimento de Sistemas da Anhanguera.

## Propósito

Este repositório tem finalidade **didática**. Ele simula um cenário de equipe de desenvolvimento em que várias pessoas alteram artefatos de software ao mesmo tempo e precisam de um **repositório único e remoto** como fonte oficial da versão mais atual.

Aqui eu pratico o ciclo básico da gestão de configuração de software (SCM):

1. Criar um repositório remoto no GitHub.
2. Obter os artefatos para o computador local (`git clone`).
3. Modificar um artefato existente e criar um novo.
4. Registrar e publicar as mudanças (`git status`, `git add`, `git commit`, `git push`).
5. Conferir no GitHub o resultado, o histórico e a rastreabilidade das alterações.
6. Sincronizar mudanças do remoto de volta para o computador local (`git pull`).

## Estrutura

| Arquivo | Descrição |
|---|---|
| `README.md` | Documentação do projeto (este arquivo). |
| `nova_funcionalidade.py` | Artefato criado durante a prática para demonstrar a inclusão de um novo arquivo no repositório. |

## Como obter este projeto

```bash
git clone https://github.com/VitorPantojaDev/Anhanguera_ADS_ProjetoDeSoftware.git
cd Anhanguera_ADS_ProjetoDeSoftware
```

## Regras de colaboração

Para manter o projeto organizado, o fluxo de trabalho segue estas regras:

- A branch `main` guarda a versão estável do projeto.
- Antes de começar a trabalhar, atualize sua cópia local com `git pull`.
- Faça commits pequenos, com mensagens que descrevam o que mudou e por quê.
- Mudanças maiores devem ser feitas em uma branch própria e integradas à `main` por Pull Request, com revisão.
- Cada pessoa é responsável pelos artefatos que altera, incluindo documentação.

## Histórico de alterações

O histórico completo está na aba **Commits** do GitHub ou pode ser consultado localmente com:

```bash
git log --oneline
```

## Autor

**Vitor A Pantoja** - [@VitorPantojaDev](https://github.com/VitorPantojaDev)
Estudante de Análise e Desenvolvimento de Sistemas - Anhanguera
Atualizado em: [DATA E HORA DA ALTERAÇÃO]