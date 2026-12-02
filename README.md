# Painel RodriguesWeb

Checklist diário do cronograma e metas da semana da RodriguesWeb.

## Como publicar na Vercel

1. Crie um repositório no GitHub (de preferência **privado**) e envie esta pasta inteira: `index.html`, `img/marca.png` e este `README.md`.
2. Na Vercel, clique em **Add New → Project**, escolha o repositório e clique em **Deploy**. Não precisa configurar nada: é um site estático.
3. Pronto: a Vercel gera um link do tipo `seu-projeto.vercel.app`.

## Onde os dados ficam salvos

As tarefas marcadas, o cronograma editado e as metas ficam salvos no **navegador** (localStorage).
Isso significa:

- os dados aparecem sempre que você abrir o painel no mesmo navegador e no mesmo aparelho;
- no celular e no computador os dados são separados;
- limpar os dados do navegador apaga o histórico.

## Sobre o acesso

Um site na Vercel é público: qualquer pessoa com o link consegue abrir a página.
Como os dados ficam no navegador de cada um, ninguém vê as suas marcações, mas a página em si pode ser aberta.
Para ter login e dados sincronizados entre aparelhos, é preciso ligar o painel a um banco com autenticação (por exemplo, Supabase).
