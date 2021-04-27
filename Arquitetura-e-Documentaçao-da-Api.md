`💡 Este tópico fará uma exposição da arquitetura da aplicação e da estrutura dos jsons retornados nos processos de requisição e resposta para os principais módulos da aplicação.`

Como uma decisão arquitetural, decidimos criar uma aplicação a qual consome uma [API](https://www.redhat.com/en/topics/api/what-are-application-programming-interfaces) [Rest](https://www.ics.uci.edu/~fielding/pubs/dissertation/rest_arch_style.htm). Abaixo mostraremos a maneira com que está estruturada a arquitetura da aplicação e organizado um [json](https://developer.mozilla.org/en-US/docs/Learn/JavaScript/Objects/JSON) nas fases de requisição e resposta de alguns módulos da aplicação. Escolhemos este padrão de arquitetura por sua rapidez e escalabilidade.   

## Arquitetura da Aplicação

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/arquitetura_30secongs.png" alt="testing_routine" height="550px" />

- *Como o Back-end e o Front-end se comunicam?*

    <br />
    A comunicação ocorre por meio de requisições `HTTP`, via `REST`. Um arquivo Json carregará as informações necessárias para as requisições e respostas. Por último, os eventos são sincronizados via socket.

## Modelo Conceitual do Banco de Dados

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/Modelo_Conceitual_30secongs.png" alt="testing_routine" height="400px" />

## Modelo Lógico do Banco de Dados

<img src="https://github.com/bihellzin/if977/blob/master/wiki_images/Modelo_Logico_30secongs.png" alt="testing_routine" height="360px" />

## Autenticação

### URI: https://thirtysecongs-api.herokuapp.com/auth
- Requisição

```jsonc
{
  "method": "POST",
  "path": "/auth",
  "headers": {
    "Content-Type": "application/json",
  },
  "body": {
    "nickname": "João",
    "avatar": "avatar.png"
  }
}
```

- Resposta quando for bem sucedida
  
```jsonc
{
  "headers": {
    "Content-Type": "application/json"
  },
  "status": 201,
  "body": {
    "data": {
      "nickname": "João",
      "avatar": "avatar.png",
      "id": 1
    },
    "token": "GENERATED_JWT_TOKEN"
  }
}
```

- Resposta quando houver um erro de validação
  
```jsonc
{
  "headers": {
    "Content-Type": "application/json"
  },
  "status": 400,
  "body": {
    "error": {
      "nickname": "Nickname must be longer than or equal to 3 characters"
    }
  }
}
```

## Listar Gêneros

### URI: https://thirtysecongs-api.herokuapp.com/genre?offset=0&limit=25

- Requisição

```jsonc
{
  "method": "GET",
  "path": "/genre?offset=0&limit=25",
  "headers": {
    "Authorization": "Bearer GENERATED_JWT_TOKEN"
  }
}
```

- Resposta quando for bem sucedida


```jsonc
{
  "headers": {
    "Content-Type": "application/json"
  },
  "status": 200,
  "body": {
    "total": 3,
    "offset": 0,
    "limit": 5,
    "data": [
      {
        "id": 1,
        "name": "Pop"
      },
      {
        "id": 2,
        "name": "Sertanejo"
      },
      {
        "id": 3,
        "name": "Brasileiras"
      }
    ]
  }
}
```

- Resposta quando o token expirar ou ser inválido
  
```jsonc
{
  "headers": {
    "Content-Type": "application/json"
  },
  "status": 401,
  "body": {
    "error": "Invalid Token!"
  }
}
```

## Criar Salas

### URI: https://thirtysecongs-api.herokuapp.com/room

- Requisição

```jsonc
{
  "method": "POST",
  "path": "/room",
  "headers": {
    "Accept": "application/json",
    "Authorization": "Bearer GENERATED_JWT_TOKEN"
  },
  "body": {
	"genreId": 1
  }
}
```

- Resposta quando for bem sucedida


```jsonc
{
  "headers": {
    "Content-Type": "application/json"
  },
  "status": 201,
  "body": {
    "data": {
      "genre": {
        "id": 1,
        "name": "Pop"
      },
      "owner": {
        "id": 2,
        "nickname": "João",
        "avatar": null,
        "room": {
          "id": 1,
          "startedAt": "2021-04-26T21:14:34.722Z",
          "genre": {
            "id": 1,
            "name": "Pop"
          },
          "music": null,
          "playerCount": 1
        },
        "score": 0,
        "wins": 0
      },
      "music": null,
      "id": 2,
      "startedAt": "2021-04-26T21:14:56.606Z"
    }
  }
}
```

## Mandar Mensagens em uma Sala

### URI: https://thirtysecongs-api.herokuapp.com/message

- Requisição

```jsonc
{
  "method": "POST",
  "path": "/message",
  "headers": {
    "Accept": "application/json",
    "Authorization": "Bearer GENERATED_JWT_TOKEN"
  },
  "body": {
	"genreId": 1,
	"musicId": 1,
    "content": "Olá mundo!"
  }
}
```

- Resposta quando for bem sucedida

```jsonc
{
  "headers": {
    "Content-Type": "application/json"
  },
  "status": 201,
  "body": {
    "data": {
      "content": "Olá mundo",
      "user": {
        "id": 2,
        "nickname": "João",
        "avatar": null,
        "room": {
          "id": 2,
          "startedAt": "2021-04-26T21:14:56.606Z",
          "genre": {
            "id": 1,
            "name": "Pop"
          },
          "music": null,
          "playerCount": 1
        },
        "score": 0,
        "wins": 0
      },
      "room": {
        "id": 1,
        "startedAt": "2021-04-26T21:14:34.722Z",
        "genre": {
          "id": 1,
          "name": "Pop"
        },
        "music": null,
        "playerCount": 0
      },
      "id": 1,
      "createdAt": "2021-04-27T00:21:44.874Z"
    }
  }
}
```

## Mandar Mensagens Respostas em uma Sala

### URI: https://thirtysecongs-api.herokuapp.com/play

- Requisição

```jsonc
{
  "method": "POST",
  "path": "/play",
  "headers": {
    "Accept": "application/json",
    "Authorization": "Bearer GENERATED_JWT_TOKEN"
  },
  "body": {
	"genreId": 1,
	"musicId": 1,
    "answer": "Nós"
  }
}
```

- Resposta quando for bem sucedida

```jsonc
{
  "headers": {
    "Content-Type": "application/json"
  },
  "status": 201,
  "body": {
    "data": {
      "answer": "Nós",
      "user": {
        "id": 2,
        "nickname": "João",
        "avatar": null,
        "room": {
          "id": 2,
          "startedAt": "2021-04-26T21:14:56.606Z",
          "genre": {
            "id": 1,
            "name": "Pop"
          },
          "music": null,
          "playerCount": 1
        },
        "score": 0,
        "wins": 0
      },
      "room": {
        "id": 1,
        "startedAt": "2021-04-26T21:14:34.722Z",
        "genre": {
          "id": 1,
          "name": "Pop"
        },
        "music": {
          "id": 1,
          "name": "Anunciação",
          "author": "Alceu Valença",
          "url": "brasileiras/alceu_valenca-anunciacao.m4a"
        },
        "playerCount": 0
      },
      "music": {
        "id": 1,
        "name": "Anunciação",
        "author": "Alceu Valença",
        "url": "brasileiras/alceu_valenca-anunciacao.m4a"
      },
      "accuracy": 10,
      "id": 1,
      "createdAt": "2021-04-26T21:24:24.254Z"
    }
  }
}

```

## Placar da Sala

### URI: https://thirtysecongs-api.herokuapp.com/user?roomId=2

- Requisição

```jsonc
{
  "method": "GET",
  "path": "/user?roomId=2",
  "headers": {
    "Accept": "application/json",
    "Authorization": "Bearer GENERATED_JWT_TOKEN"
  }
}
```

- Resposta quando for bem sucedida

```jsonc
{
  "headers": {
    "Content-Type": "application/json"
  },
  "status": 200,
  "body": {
    "total": 1,
    "offset": 0,
    "limit": 5,
    "data": [
      {
        "id": 2,
        "nickname": "João",
        "avatar": null,
        "room": {
          "id": 2,
          "startedAt": "2021-04-26T21:14:56.606Z",
          "genre": {
            "id": 1,
            "name": "Pop"
          },
          "music": null,
          "playerCount": 1
        },
        "score": 0,
        "wins": 0
      }
    ]
  }
}
```
