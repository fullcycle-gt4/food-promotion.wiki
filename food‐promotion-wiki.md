📖 Wiki - Food Promotion


Bem-vindo à documentação oficial do projeto Food Promotion! Este sistema foi desenvolvido para gerenciar e automatizar descontos em produtos próximos ao vencimento, otimizando o estoque de mercados/mercearias e reduzindo o desperdício de alimentos.

🚀 1. Visão Geral do Projeto
O Food Promotion separa claramente as responsabilidades entre Backend e Frontend:

Backend: Concentra toda a inteligência de negócios, validação de datas, cálculo dinâmico de descontos e filtragem de produtos vencidos.

Frontend: Responsável exclusivamente pela interface de usuário (UI), consumindo a API pronta e exibindo as ofertas de forma visual e intuitiva para o cliente final.

💼 2. Regras de Negócio (Descontos por Vencimento)
A precificação dinâmica é calculada automaticamente pelo servidor com base na diferença entre a data atual e a data de vencimento do produto:

Faixa de Dias para o Vencimento	Desconto Aplicado	Status / Descrição
16 a 30 dias	20%	Desconto preventivo inicial
8 a 15 dias	40%	Desconto moderado
3 a 7 dias	6%	Desconto agressivo
1 a 2 dias	75%	Oferta Relâmpago ⚡
Vence hoje (0 dias)	80%	Liquidação Total (Foco em zerar estoque)
Vencido (< 0 dias)	-	Produto indisponível e removido automaticamente do catálogo.

⚠️ Segurança Alimentar: Produtos com dias restantes negativos são ocultados automaticamente da listagem pública para garantir que nenhum item vencido seja exibido aos clientes.

🛠️ 3. Arquitetura e Tecnologias
Backend: Node.js / Express (Lógica de datas, regras de negócio e rotas de API).

Frontend: React / Vue / JavaScript puro (Consumo de API e renderização de cards de produtos).

Banco de Dados (Mock): Estrutura flexível pronta para integração com PostgreSQL, MySQL ou MongoDB.

⚙️ 4. Guia de Instalação e Execução
Siga os passos abaixo para rodar o projeto localmente em sua máquina:

Pré-requisitos
[Node.js](https://nodejs.org/) instalado (versão 18+ recomendada).

Git instalado.

Passo a Passo
Clone o repositório:

Bash
git clone https://github.com/fullcycle-gt4/food-promotion.git
cd food-promotion
Instale as dependências:

Bash
npm install
Inicie o servidor de desenvolvimento:

Bash
npm run dev
Acesse a aplicação:
Abra o navegador em http://localhost:3000 (ou a porta configurada no seu ambiente).

🔌 5. Endpoints Principais da API
GET /api/produtos

Descrição: Retorna a listagem atualizada de produtos disponíveis no catálogo público.

Filtro automático: Remove todos os itens vencidos e já retorna os preços finais calculados com os respectivos descontos e badges de status.

