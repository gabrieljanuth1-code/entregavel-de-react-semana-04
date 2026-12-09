# Semana 04 — Gerenciador de Tarefas (Lifting State Up + useEffect)

Entregável 4 de **Desenvolvimento de Interfaces Dinâmicas e Reativas**.

App com vários componentes que **compartilham estado via lifting state up** e usam **`useEffect`** para efeitos colaterais: atualizar o título da aba do navegador e contar o tempo com a página aberta. Estilizado com **Tailwind CSS**.

## Como rodar

```bash
npm install
npm run dev
```

Depois abra o endereço que aparecer no terminal (normalmente `http://localhost:5173`).

## Estrutura do projeto

```
src/
├── components/
│   ├── Exercicio/                ← Parte 1
│   │   ├── PainelCurtidas.jsx    (pai: guarda o estado)
│   │   ├── BotaoCurtir.jsx       (filho)
│   │   └── TotalCurtidas.jsx     (filho irmão)
│   ├── Formulario/Formulario.jsx ← Parte 2 (Filho 1)
│   ├── Lista/Lista.jsx           ← Parte 2 (Filho 2)
│   └── Cronometro/Cronometro.jsx ← Parte 3
├── App.jsx                       ← Parte 2 (Pai: estado das tarefas + título da aba)
├── index.css
└── main.jsx
```

## O que foi feito em cada parte

### Parte 1 — Manipulação e Validação de Dados (Exercício Guiado)

**Antes:** o estado `curtido` ficava dentro do filho `BotaoCurtir`. O irmão `TotalCurtidas` não tinha como saber se o botão tinha sido clicado, porque irmãos não conseguem ler o estado um do outro.

```jsx
// ANTES: estado preso dentro do filho
function BotaoCurtir() {
  const [curtido, setCurtido] = useState(false)
  return <button onClick={() => setCurtido(!curtido)}>Curtir</button>
}

function TotalCurtidas() {
  return <p>41 curtidas</p> // nunca atualiza
}
```

**Depois:** o estado **subiu** para o pai `PainelCurtidas`, que passa o valor e a função por props para os dois filhos.

```jsx
// DEPOIS: o pai guarda o estado e compartilha com os irmãos
function PainelCurtidas() {
  const [curtido, setCurtido] = useState(false)
  const total = 41 + (curtido ? 1 : 0)

  return (
    <>
      <BotaoCurtir curtido={curtido} onCurtir={() => setCurtido((c) => !c)} />
      <TotalCurtidas total={total} />
    </>
  )
}
```

Agora, ao clicar em "Curtir", o botão muda e o total ao lado passa de 41 para 42.

### Parte 2 — Mini Projeto (Gerenciador de Tarefas)
- **`App` (pai):** guarda o array `tarefas` com `useState` e define as funções `adicionarTarefa`, `alternarTarefa`, `removerTarefa` e `limparConcluidas`, todas sem mutar o estado (spread, `map` e `filter`).
- **`Formulario` (Filho 1):** recebe a função `onAdicionar` via props. Se o campo estiver vazio, mostra borda vermelha e mensagem de erro.
- **`Lista` (Filho 2):** recebe o array `tarefas` via props e as funções `onAlternar` e `onRemover`.
- **`useEffect` do título:** atualiza `document.title` para algo como **"2 tarefas pendentes"**, ou "Tudo feito! ✔" quando não sobra nenhuma. O array de dependências é `[pendentes]`, então o efeito só roda quando esse número muda.

```jsx
useEffect(() => {
  document.title = `${pendentes} tarefas pendentes`
}, [pendentes])
```

### Parte 3 — Tarefa de Casa (Desafio)
O componente **`Cronometro`** usa `useEffect` com `setInterval` para somar 1 segundo por vez, e **limpa o timer no `return`** (cleanup):

```jsx
useEffect(() => {
  const intervalo = setInterval(() => {
    setSegundos((anterior) => anterior + 1)
  }, 1000)

  return () => clearInterval(intervalo) // cleanup
}, [])
```

- O array vazio `[]` faz o efeito rodar **uma única vez**, quando o componente aparece.
- O `clearInterval` no `return` desliga o timer quando o componente sai da tela, evitando vazamento de memória.
- Foi usada a forma `setSegundos((anterior) => anterior + 1)` para sempre somar a partir do valor mais recente.

## Parte 4 — Reflexão (Para Pensar)

> **O que acontece se omitirmos o array de dependências do `useEffect`? Como funciona o fluxo de dados no lifting state up?**

### Sem o array de dependências

O segundo argumento do `useEffect` controla **quando** o efeito roda:

| Forma | Quando o efeito roda |
|---|---|
| `useEffect(fn)` (sem array) | depois de **toda** renderização |
| `useEffect(fn, [])` | só **uma vez**, quando o componente aparece |
| `useEffect(fn, [a, b])` | na primeira vez e sempre que `a` ou `b` mudarem |

Se o array for omitido, o efeito roda **depois de cada renderização**, por qualquer motivo. Isso causa problemas:

- **Trabalho desnecessário:** o título da aba seria reescrito a cada tecla digitada no formulário, mesmo sem a quantidade de tarefas mudar.
- **Loop infinito:** se o efeito atualizar um estado (`setAlgo`), ele causa uma nova renderização, que roda o efeito de novo, que atualiza o estado de novo... e a página trava.
- **Timers duplicados e recriados:** no cronômetro, sem o `[]`, a cada segundo o componente renderizaria, o cleanup apagaria o intervalo e um novo seria criado. Funcionaria, mas recriando o timer o tempo todo. Se ainda por cima o cleanup fosse esquecido, vários `setInterval` ficariam rodando ao mesmo tempo, o tempo passaria cada vez mais rápido e a memória iria vazar.

Por isso o array deve listar **exatamente os valores que o efeito usa**: assim ele roda só quando precisa.

### Fluxo de dados no lifting state up

No React, os dados seguem **um único sentido: de cima para baixo** (do pai para os filhos, via props). Irmãos não conversam diretamente. Quando dois componentes precisam do mesmo dado, o estado é **"levantado"** para o ancestral comum mais próximo:

1. **O estado mora no pai.** O `App` guarda `tarefas` com `useState`.
2. **Dados descem por props.** O `App` passa o array para a `Lista` (`tarefas={tarefas}`).
3. **Eventos sobem por funções.** O `App` também passa funções (`onAdicionar`, `onAlternar`, `onRemover`). Quando o usuário age no `Formulario` ou na `Lista`, o filho **chama a função recebida**, avisando o pai.
4. **O pai atualiza o estado** com a função atualizadora (`setTarefas`).
5. **O React renderiza de novo** o pai e todos os filhos recebem os dados novos. A `Lista`, os contadores e o título da aba ficam sincronizados.

```
           App (estado: tarefas)
          /          |           \
  onAdicionar     tarefas,       pendentes
     ↑ ↓        onAlternar ↑↓        ↓
 Formulario        Lista        useEffect (título)
```

Resumindo: **dados para baixo, eventos para cima**. Existe uma única "fonte da verdade" (o estado no pai), o que evita dados duplicados ou fora de sincronia entre componentes.
