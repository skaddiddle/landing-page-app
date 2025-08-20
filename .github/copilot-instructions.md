# Copilot Instructions for AI Coding Agents

## Visão Geral
Este projeto é uma aplicação web criada com [Create React App]. O código principal está em `src/`, com arquivos estáticos em `public/`. O fluxo segue o padrão React SPA, sem backend integrado.

## Estrutura de Diretórios
- `src/`: Código-fonte principal. Componentes, estilos e testes.
  - `App.js`: Componente raiz da aplicação.
  - `index.js`: Ponto de entrada, renderiza `App`.
  - `App.css`, `index.css`: Estilos globais.
  - `App.test.js`, `setupTests.js`: Testes com Jest/React Testing Library.
- `public/`: Arquivos estáticos e manifestos.

## Fluxos de Desenvolvimento
- **Rodar localmente:**
  - `npm start` — inicia servidor de desenvolvimento em `localhost:3000`.
- **Testes:**
  - `npm test` — executa testes em modo interativo.
- **Build de produção:**
  - `npm run build` — gera artefatos otimizados em `build/`.
- **Eject:**
  - `npm run eject` — expõe configurações internas do CRA (irreversível).

## Padrões e Convenções
- Componentes React são definidos como funções (ver `App.js`).
- Estilos são importados diretamente nos componentes.
- Testes ficam próximos ao código (`App.test.js`).
- Não há rotas ou gerenciamento de estado avançado por padrão.
- O projeto segue a estrutura e scripts do Create React App, sem customizações detectadas.

## Integrações e Dependências
- Principais dependências: `react`, `react-dom`, `react-scripts` (ver `package.json`).
- Não há integração com APIs externas ou backend.
- Para adicionar dependências, use `npm install <pacote>`.

## Exemplos de Padrão
- Componente principal:
  ```js
  // src/App.js
  function App() {
    return (
      <div className="App">
        {/* Conteúdo */}
      </div>
    );
  }
  export default App;
  ```
- Teste básico:
  ```js
  // src/App.test.js
  test('renders learn react link', () => {
    // ...test code...
  });
  ```

## Recomendações para Agentes
- Siga a estrutura de componentes e estilos do CRA.
- Mantenha arquivos de teste próximos ao código.
- Use scripts npm para build, testes e execução.
- Consulte o [README.md] para detalhes de comandos e links úteis.

---
Seções incompletas ou dúvidas? Solicite feedback para ajustes.
