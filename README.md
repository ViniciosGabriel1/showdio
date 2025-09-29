# Validador de CPF - Azure Functions

Este projeto é uma **Azure Function** em C# que valida CPFs fornecidos pelo usuário, retornando se o CPF é válido ou inválido.  

## Funcionalidades

- Aceita requisições **GET** e **POST**.
- Valida CPF com 11 dígitos e dígitos verificadores corretos.
- Retorna resposta em **JSON**:  
  ```json
  { 
    "cpf": "12345678909", 
    "message": "CPF válido" 
  }

  
Suporta CPFs com ou sem formatação (pontos e traço).

Tecnologias
C# (.NET 8+)

Azure Functions (HTTP Trigger)

Newtonsoft.Json

Como rodar localmente
Clonar o repositório:

bash
Copiar código
git clone <URL_DO_REPOSITORIO>
cd <NOME_DO_PROJETO>
Instalar dependências e ferramentas:

.NET 6 SDK

Azure Functions Core Tools v4 via npm:

bash
Copiar código
npm install -g azure-functions-core-tools@4 --unsafe-perm true
Rodar a função localmente:

bash
Copiar código
func start
Testar via GET:

bash
Copiar código
http://localhost:7071/api/fnValidaCpf?cpf=12345678909
Testar via POST (JSON):

json
Copiar código
{
  "cpf": "12345678909"
}
Estrutura do projeto
pgsql
Copiar código
CpfValidatorFunc/
├── fnValidaCpf.cs
├── host.json
├── local.settings.json
└── README.md
Feedback
Projeto concluído e funcionando. Validação de CPF implementada corretamente, retornando mensagens claras para usuários e aceitando CPFs com formatação. Próximos passos podem incluir logs detalhados e testes unitários para diferentes cenários de CPF.
