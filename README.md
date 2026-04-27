# 🚗 RL-SecOS (Rocket League Security OS)

## 📌 Qual é a ideia do projeto?
Esse é o meu Projeto Final pro Hackathon! Eu decidi juntar o tema de Cybersec com Rocket League. 

Criei um sistema interativo no terminal que funciona como uma "auditoria de segurança". Na prática, ele analisa o nível de risco e a projeção de rank do alvo baseado no carro que ele usa no jogo. Se o cara joga de Fennec, o sistema diz que ele tá seguro. Se joga de Octane, o sistema já acusa vulnerabilidade crítica na hitbox do carro!  

A ideia foi fazer algo criativo e divertido, mas com estética de terminal hacker de verdade.

## 🛠️ O que eu usei de novo (A carta na manga)
Para cumprir a regra de trazer algo que **não foi ensinado nas aulas** (pesquisa e autonomia), eu fui atrás de uma biblioteca externa chamada `rich`. 

Queria fugir daquele `print` branco e sem graça do Python. Com a `rich`, eu consegui:
* Criar barras de carregamento reais no terminal (pra simular o scan da rede do alvo).
* Colocar cores dinâmicas nos relatórios (Verde pro que é seguro, Vermelho pra alertas críticos).
* Envolver os textos em painéis estilizados, dando aquela imersão de "sistema operacional de segurança".

De resto, usei o feijão com arroz das aulas: funções pra deixar o código limpo, laços de repetição (`while` e `for`) e condicionais (`if/elif/else`).

## ⚠️ Aviso Legal (Regra de Cybersec)
Como o projeto tem a temática de segurança cibernética, coloquei um Disclaimer logo ao rodar o script. O projeto é 100% *White Hat*, voltado apenas para fins educacionais (e pra zoar a mecânica da galera nas rankeadas do RL de forma amigável). Sem black hat por aqui.

## 🚀 Como testar aí no seu PC
Pra ver o código rodando susa, é só fazer o seguinte:
1. No seu terminal, instale a biblioteca rodando: `pip install rich`
2. Inicie o sistema com: `python main.py`
3. Digita o nome do carro (fennec, octane, dominus, merc...) e aguarda a análise!
