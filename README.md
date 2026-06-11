<div align="center">
  <img src="https://i.ibb.co/HDDLPz3y/Screenshot-1780483012.png" alt="deez-logo"/>
</div>

# Manual de Uso do Sistema de Locação

## 1. Visão geral

Este sistema foi desenvolvido para gerenciamento de locações imobiliárias com foco em:

- Cadastro de proprietários e inquilinos
- Cadastro e controle de imóveis
- Gestão de contratos de locação
- Controle financeiro das cobranças mensais
- Emissão e consulta de relatórios
- Administração de usuários, permissões e auditoria
- Monitoramento de notificações do sistema

O sistema utiliza autenticação com perfis de acesso, então cada usuário enxerga apenas os módulos para os quais possui permissão.

## 2. Acesso ao sistema

### 2.1 Tela de login

Para entrar no sistema:

1. Acesse a tela de login.
2. Informe e-mail e senha.
3. Clique em `Entrar`.

O redirecionamento para a tela anterior acontece automaticamente após o login.

## 3. Estrutura de navegação

A navegação principal fica na barra lateral. Os módulos visíveis dependem das permissões do usuário.

Menus disponíveis no sistema:

- Dashboard
- Locações
- Financeiro
- Proprietários
- Inquilinos
- Imóveis
- Relatórios
- Usuários
- Auditoria
- Configurações

Observação:

- O item `Documentos` existe no código, mas não está habilitado no menu lateral atual.
- Há uma rota de documentos, porém ela redireciona para a página inicial.

## 4. Módulos do sistema

### 4.1 Dashboard

Tela inicial com visão geral do sistema.

Usos esperados:

- Acompanhar indicadores principais
- Ver resumo operacional
- Identificar contratos e cobranças próximas do vencimento

### 4.2 Proprietários

Cadastro e manutenção dos proprietários dos imóveis.

Dados comuns:

- Nome
- Documento
- RG
- Telefone
- E-mail
- Endereço

Uso:

1. Acesse `Proprietários`.
2. Crie um novo cadastro ou edite um existente.
3. Salve as informações.

### 4.3 Inquilinos

Cadastro e manutenção dos locatários.

Os campos seguem a mesma lógica de cadastro de pessoas:

- Nome
- Documento
- RG
- Telefone
- E-mail
- Endereço

### 5.4 Imóveis

Gerencia os imóveis disponíveis para locação.

O cadastro inclui:

- Código interno
- Proprietário vinculado
- Endereço
- Valor do aluguel
- Valor de condomínio
- Valor de IPTU
- Número de matrícula
- Tipo do imóvel
- Status

Tipos de imóvel cadastrados no sistema:

- Casa
- Apartamento
- Comercial
- Terreno
- Galpão

Status disponíveis:

- Disponível
- Alugado
- Em manutenção
- Encerrado

### 4.5 Locações

Módulo central do sistema.

Permite:

- Criar contratos
- Relacionar proprietário, inquilino e imóvel
- Informar valor mensal
- Definir datas de início e fim
- Definir dia de vencimento
- Definir índice de reajuste
- Definir multa e juros
- Acompanhar status da locação
- Consultar pagamentos vinculados

Status de locação:

- Ativo
- Renovação pendente
- Encerrado

Status de pagamento da locação:

- Em dia
- Pendente
- Em atraso

Fluxo básico:

1. Acesse `Locações`.
2. Clique em `Nova locação`.
3. Selecione imóvel, proprietário e inquilino.
4. Preencha os dados contratuais.
5. Salve o contrato.

### 4.6 Financeiro

Controle das cobranças mensais vinculadas às locações.

O módulo permite:

- Criar cobranças manuais
- Vincular cobrança a uma locação
- Informar mês de referência
- Definir vencimento
- Registrar valor principal
- Registrar IPTU
- Registrar multa, juros e total atualizado
- Marcar pagamento como recebido, pendente, em atraso ou estornado

Status de cobrança:

- Pendente
- Em atraso
- Recebido
- Estornado

### 4.7 Relatórios

Área para consulta e exportação de relatórios.

Exemplos observados no sistema:

- Imóveis alugados

O módulo pode ser usado para:

- Visão consolidada de contratos
- Acompanhamento de imóveis ocupados
- Apoio à gestão financeira e operacional

### 4.8 Usuários

Permite administrar contas de acesso do sistema.

Funções:

- Criar usuários
- Editar usuários
- Excluir usuários
- Associar usuário a um perfil

### 4.9 Auditoria

Registra eventos relevantes do sistema, como:

- Login
- Logout
- Criação de registros
- Alteração de registros
- Exclusão de registros

Esse módulo é útil para rastreabilidade e controle interno.

### 4.10 Configurações

Área administrativa para ajustes do sistema, incluindo:

- Perfis de acesso
- Permissões
- Organização de regras do sistema

## 5. Documentos

O backend possui suporte a documentos e estrutura de pastas, mas o menu lateral não expõe esse módulo no estado atual.

Na prática:

- O sistema já possui entidades para documentos e pastas
- Há controle de relacionamento com propriedades, proprietários, inquilinos e locações
- O acesso visual principal ainda não está disponível no menu

## 6. Dados de exemplo

O sistema vem com registros de exemplo para facilitar testes:

- Proprietários
- Inquilinos
- Imóveis
- Locações
- Cobranças
- Uma notificação de renovação pendente

Esses dados ajudam a validar a navegação e os módulos logo após a instalação.

## 7. Regras importantes

- O acesso aos menus depende da permissão do usuário.
- Usuários sem permissão não veem o módulo na barra lateral.
- A exclusão de registros pode ser bloqueada em entidades do sistema.
- O sistema registra eventos de auditoria para ações importantes.

## 8. Fluxo recomendado de operação

### Operação diária

1. Entrar no sistema.
2. Verificar o Dashboard.
3. Conferir locações com vencimento próximo.
4. Validar cobranças pendentes no Financeiro.
5. Revisar notificações.

### Cadastro inicial

1. Criar proprietários.
2. Criar inquilinos.
3. Cadastrar imóveis.
4. Criar locações.
5. Gerar cobranças mensais.

### Administração

1. Revisar usuários e perfis.
2. Ajustar permissões conforme necessidade.
3. Consultar auditoria para rastrear alterações.

## 9. Observações técnicas úteis

- O sistema usa autenticação com sessão/token.
- A navegação principal está integrada ao frontend React.
- A aplicação foi estruturada com Laravel no backend.
- A interface é responsiva para desktop e mobile.

## 10. Suporte e manutenção

Se o sistema for ampliado, este manual deve ser atualizado sempre que houver:

- Novo menu
- Novo fluxo de cadastro
- Novo status
- Mudança de permissão
- Alteração no processo financeiro

