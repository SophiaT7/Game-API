# API de Jogos

Projeto do trabalho final de Programação para Internet (UENP). Uma API em Django para cadastrar os jogos de videogame de uma coleção pessoal (nome, plataforma, ano e se já foi zerado), e uma página web que consome essa API com `fetch`.

## Como rodar
1. python -m venv venv
2. venv\Scripts\activate  (no Linux/macOS: source venv/bin/activate)
3. pip install -r requirements.txt
4. python manage.py migrate
5. python manage.py runserver

Depois acesse:
- Página: http://127.0.0.1:8000/
- API: http://127.0.0.1:8000/api/jogos/
- Admin: http://127.0.0.1:8000/admin/

## Admin
Usuário: admin
Senha: admin123

## Dados de teste
O banco `db.sqlite3` foi enviado junto com o repositório, já com o usuário admin e 3 jogos cadastrados.

## Model
| Campo      | Tipo          | Observação                 |
|------------|---------------|----------------------------|
| nome       | CharField     | obrigatório                |
| plataforma | CharField     | obrigatório                |
| ano        | IntegerField  | obrigatório, número        |
| zerado     | BooleanField  | padrão: false              |

## Rotas da API
| Método | URL              | Descrição          | Respostas     |
|--------|------------------|--------------------|---------------|
| GET    | /api/jogos/      | Lista os jogos     | 200           |
| POST   | /api/jogos/      | Cadastra um jogo   | 201, 400      |
| GET    | /api/jogos/<id>/ | Busca um jogo      | 200, 404      |
| PUT    | /api/jogos/<id>/ | Altera um jogo     | 200, 400, 404 |
| DELETE | /api/jogos/<id>/ | Exclui um jogo     | 204, 404      |

## Exemplo de uso (console do navegador)
```js
const resposta = await fetch("/api/jogos/", {
    method: "POST",
    headers: { "Content-Type": "application/json" },
    body: JSON.stringify({ nome: "Celeste", plataforma: "PC", ano: 2018 })
});
console.log(resposta.status, await resposta.json());
```
