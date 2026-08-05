# Dashboard Sou Abrasel

Dashboard web para acompanhar ativos, inativos, entradas, saídas, saldo, distribuição por UF e desempenho por seccional/regional.

## Publicação no GitHub Pages

Envie todos os arquivos e pastas para a raiz do repositório:

- `index.html`
- `css/`
- `js/`
- `data/`

## Atualização atual

O arquivo `data/dashboard.json` foi gerado a partir do Excel `Acesso_API.xlsx`. O painel verifica esse arquivo a cada 60 segundos, mas ele só terá dados novos quando o JSON for substituído.

## Atualização realmente automática

Um navegador não deve acessar o SQL diretamente, pois isso exporia usuário, senha e o banco. Use uma destas opções:

1. **API interna**, recomendada: um endpoint seguro consulta o SQL e devolve JSON. Depois altere `DATA_URL` no início de `js/script.js` para a URL da API.
2. **GitHub Actions**: um robô executa uma consulta ou script em horário definido, gera `dashboard.json` e publica automaticamente. O banco precisa permitir conexão segura a partir do GitHub ou fornecer uma API.
3. **Power Automate / servidor interno**: exporta a consulta para JSON e atualiza o repositório ou uma hospedagem interna.

## Estrutura esperada da API

```json
{
  "generatedAt": "2026-08-05T18:00:00-03:00",
  "records": [
    {
      "date": "2026-08-05",
      "status": "ativo",
      "sr": "Minas Gerais",
      "name": "Exemplo Restaurante",
      "cnpj": "00000000000100",
      "city": "Belo Horizonte",
      "uf": "MG",
      "hasSouEmail": true,
      "hasPersonalEmail": true
    }
  ]
}
```

## Privacidade

Este projeto não publica telefone, e-mail pessoal, endereço ou contato. Se o repositório for público, os dados em `dashboard.json` também serão públicos. Para dados internos detalhados, utilize hospedagem privada com autenticação.
