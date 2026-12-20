# Tramply

Protótipo universitário para microempreendedores individuais (MEIs) explorarem trilhas de aprendizado, simularem receitas e despesas e encontrarem oportunidades de formação.

**[Abrir demonstração](https://tramply-mvp-2-0.vercel.app/)** · [Escopo do projeto](docs/escopo.md) · [Sistema visual Tramply Vision](docs/DESIGN.md)

![Painel do Tramply com a trilha Crescer em 35%, o próximo módulo de precificação e os atalhos para o simulador e a comunidade](docs/painel.png)

## Experimente uma projeção de receita

1. Na tela de login, use um e-mail fictício como `demo@example.com` e uma senha de exemplo. Selecione **Entrar no Hub**.
2. No painel, abra **Simulador Financeiro** e escolha **Receitas e Vendas**.
3. Mantenha as duas receitas de exemplo e clique em **Calcular projeção**.
4. Compare os cenários **Conservador**, **Provável** e **Otimista**. Com os dados iniciais, o conservador exibe **R$ 5.850,00**.

O protótipo simula o login e as respostas da mentora. Use apenas dados fictícios. As projeções seguem [regras fixas da interface](src/pages/SimuladorRendaResultado.jsx) e servem para demonstrar a experiência. Recarregar a página restaura as [receitas de exemplo](src/store/useSimuladorStore.js).

## Como o projeto está organizado

As [27 telas](src/App.jsx) se dividem em quatro jornadas. A rota inicial redireciona para o login.

| Jornada | O que explorar |
| --- | --- |
| Perfil | Cadastro, diagnóstico do negócio e objetivos de aprendizado |
| Aprendizado | Painel com ou sem trilha ativa, módulos e progresso |
| Finanças | Projeção de receitas e análise de despesas |
| Oportunidades | Estudos de caso, comunidade, ferramentas e eventos |

O frontend usa React 19 e Vite. O React Router 7 carrega as telas sob demanda. O [layout compartilhado](src/layouts/MainLayout.jsx) reúne a navegação das áreas internas, enquanto o login e o questionário ocupam a tela inteira. O Zustand mantém os dados da simulação entre telas.

## Executar localmente

Use Node.js 22 e npm 10, versões verificadas neste projeto. A interface carrega Tailwind CSS, fontes e ícones pela internet, conforme o [HTML de entrada](index.html).

```bash
git clone https://github.com/Moura1908/Tramply-MVP2.0.git
cd Tramply-MVP2.0
npm ci --no-audit --no-fund
npm run dev -- --strictPort
```

Abra [localhost:3000](http://localhost:3000/). A [configuração do Vite](vite.config.js) define a porta 3000. Com `--strictPort`, o servidor avisa se ela estiver ocupada.

Para conferir a versão de produção, encerre o servidor com **Ctrl+C** e execute os comandos abaixo. O primeiro gera a pasta `dist/`. O segundo serve os arquivos gerados no endereço indicado pelo terminal.

```bash
npm run build
npm run preview
```
