# Gearu · Sistema de Gerenciamento de Usuários

Aplicativo desktop em **C# e WPF** com banco **MariaDB** para cadastro, login e administração de usuários. Comecei no curso de C# do SENAI, com prazo de cerca de duas semanas e meia, e continuei melhorando depois da avaliação para aprender mais sobre segurança, banco de dados e interface.

**Projeto individual** · cerca de 7.600 linhas (C# e XAML) · 60+ commits

## Funcionalidades

**Contas e acesso**
- CRUD completo de usuários, que aparecem automaticamente em cards na tela inicial.
- Cadastro do primeiro administrador quando o sistema ainda não tem usuários.
- Níveis de administrador: cada nível só pode editar, banir ou remover quem está abaixo dele.
- Edição do próprio perfil, com nome, e-mail, foto e senha.

**Segurança**
- Senhas guardadas com hash **BCrypt**, nunca em texto puro.
- Bloqueio temporário da conta depois de tentativas de senha erradas, e CAPTCHA no login.
- Validação dupla de senha e validação de cada campo do cadastro, com mensagens de erro específicas.
- Consultas parametrizadas em todo o acesso ao banco (proteção contra SQL injection) e transações com `SELECT ... FOR UPDATE` nas alterações de permissão.
- Opção "manter conectado" com token local.

**Auditoria e interface**
- Log de ações dos administradores (quem alterou quem, onde e o quê) e log de eventos do sistema.
- Status online e último acesso de cada usuário.
- Modo escuro e seleção de foto de perfil.

## Tecnologias

| Camada | Tecnologia |
| --- | --- |
| Linguagem | C# (.NET) |
| Interface | WPF / XAML |
| Banco de dados | MariaDB (compatível com MySQL) via MySql.Data |
| Segurança | BCrypt.Net |

## Como rodar

1. Instale o MariaDB (ou MySQL) na porta `3306`.
2. Crie o banco com o script [`database/gearu.sql`](database/gearu.sql).
3. Abra `Projeto-GerenciamentoDeUsuarios.slnx` no Visual Studio e rode o projeto.

Na primeira execução, o sistema pede o cadastro do administrador principal.

## Banco de dados

Três tabelas: `users` (dados, permissões, bloqueio, último acesso e preferências), `log` (alterações feitas por administradores) e `eventlog` (eventos do sistema e o resultado de cada um). O script completo está em [`database/gearu.sql`](database/gearu.sql).

## O que aprendi

Separar a lógica de acesso ao banco da interface, tratar concorrência com transações, guardar senha do jeito certo e pensar em permissões por nível desde o começo do projeto.

---

Arthur Henrique Kochan · Técnico em Desenvolvimento de Sistemas (SENAI) · [GitHub](https://github.com/KrathK9722)
