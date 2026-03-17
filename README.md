# DevClub - Previsão do Tempo

Projeto simples de previsão do tempo em tempo real usando a API do OpenWeatherMap, criado para fins didáticos.

## 🧩 Estrutura do projeto

- `index.html`: interface com input para cidade, botão de busca e área de exibição de dados.
- `style.css`: estilo responsivo e visual com fundo e caixa centralizada.
- `scripts.js`: lógica de requisição à API e atualização dinâmica do HTML.

## ⚙️ Como usar

1. Abra o arquivo `index.html` no navegador (duplo clique ou `ctrl+o`).
2. Digite o nome de uma cidade no campo `Digite a cidade`.
3. Clique no ícone de lupa.
4. O app buscará a previsão atual e mostrará:
   - Nome da cidade
   - Temperatura (°C)
   - Ícone das condições meteorológicas

## 🔑 API Key

A chave do OpenWeatherMap já está embutida em `scripts.js`:

```js
let chave = 'cebcd482eda57fa9a6714c1c2ba91885'
```

- Para produção, recomenda-se mover a chave para backend ou variável de ambiente.
- Caso a chave expire, crie outra em https://home.openweathermap.org/users/sign_up e atualize o valor em `scripts.js`.

## 🛠️ Detalhes técnicos

- Endpoint usado: `https://api.openweathermap.org/data/2.5/weather`
- Parâmetros:
  - `q`: nome da cidade
  - `appid`: chave da API
  - `units=metric`: para Celsius

- Funções principais em `scripts.js`:
  - `cliqueiNoBotao()`: pega input e chama `buscarCidade()`
  - `buscarCidade(cidade)`: faz `fetch()` e converte para JSON
  - `colocarNaTela(dados)`: atualiza DOM com `cidade`, `temp`, e `icone`

## 📌 Observações

- Este projeto é ideal para estudar fetch API, DOM e integração com serviços externos.
- Não há tratamento detalhado de erros (cidade inválida, falha de rede etc.) - pode ser extensão futura.

## 🚀 Melhorias sugeridas

- Exibir um spinner de carregamento.
- Mostrar mensagem de erro para cidade não encontrada.
- Adicionar mais dados: umidade, vento, pressão, previsão 5 dias.
- Adaptar para mobile com media queries e animações.
