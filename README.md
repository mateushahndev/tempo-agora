# Tempo Agora

Aplicação web front-end para consulta de condições climáticas em tempo real, utilizando integração com API externa.

O projeto consome dados da API pública da OpenWeatherMap para exibir temperatura, descrição do clima, ícone representativo e umidade de uma cidade informada pelo usuário.

## Visão Geral

A aplicação permite que o usuário digite o nome de uma cidade e obtenha informações meteorológicas atualizadas.  

O foco principal do projeto é demonstrar:

- Consumo de API REST
- Uso de `fetch`
- Manipulação de dados assíncronos com `async/await`
- Manipulação dinâmica do DOM
- Tratamento básico de erros (cidade inexistente)

## Tecnologias Utilizadas

- HTML5
- CSS3
- JavaScript (ES6+)
- API pública da OpenWeatherMap

## Funcionalidades

- Busca de clima por nome da cidade
- Exibição de:
  - Temperatura em Celsius
  - Descrição do clima
  - Ícone dinâmico baseado na condição climática
  - Umidade relativa do ar
- Tratamento de erro para cidade inexistente
- Layout responsivo

## Como Executar Localmente

1. Clone o repositório:

git clone https://github.com/mateushahndev/tempo-agora.git


2. Crie um arquivo `config.js` dentro da pasta `/js` baseado no `config.example.js`:

```js
const API_KEY = "SUA_CHAVE_AQUI";
