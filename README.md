# Zack Neural Engine · portfólio em React

O portfólio combina seleção de idioma, exemplos de ERP e um formulário em etapas. [main.jsx](src/main.jsx) monta a aplicação e [App.jsx](src/App.jsx) concentra as interações.

## No terminal

Na raiz do repositório, execute os comandos abaixo.

```sh
npm install
# Compilar antes de iniciar o servidor de desenvolvimento
npm run build
npm run dev
```

## Notas de desenvolvimento

Abra o endereço que o Vite imprimir no terminal. Use Node.js e npm.

Escolha um ERP, mude o idioma e volte ao formulário. Se uma escolha desaparecer, acompanhe `activeERP`, `lang` e `formStep` no React DevTools. A validação de uma etapa não deve descartar dados das anteriores.

Para inspecionar a versão compilada, execute `npm run preview`. Confira as fontes também com a rede desativada, pois o CSS importa recursos externos.
