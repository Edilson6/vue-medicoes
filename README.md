# Medições em Vue.js

Projecto simples em Vue 3 (Composition API, sem TypeScript) para praticar:

- `ref` e `computed`: estado e valores que se calculam sozinhos.
- `v-model`: ligação entre um campo e uma variável.
- `v-for`, `v-if` e `v-else`: listas e condições no template.
- `props` e `emit`: o componente pai envia dados ao filho, e o filho avisa o pai.

## Como correr

Requisito: Node.js (versão LTS).

```bash
npm install     # instala o Vue e o Vite
npm run dev     # abre http://localhost:5173
```

Para criar a versão final: `npm run build` (cria a pasta `dist`).

## Onde está cada coisa

- `src/App.vue`: estado, lógica e página principal.
- `src/components/MedicaoItem.vue`: um item da lista, que recebe dados por `props` e envia o evento `remover`.
- `src/main.js`: arranque da aplicação.

## Exercícios

1. **Contador de acima do normal:** cria um `computed` chamado `acimaDoNormal` que conta as medições cujo nível não é `Normal`, e mostra-o junto ao total.
2. **Botão para limpar tudo:** acrescenta um botão que esvazia a lista.
