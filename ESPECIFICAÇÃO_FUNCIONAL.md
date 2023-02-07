
![cópia-banner-com logos](https://user-images.githubusercontent.com/124386955/217050140-21f92826-3ebc-4b1c-8bd0-d3272a57c511.png)





**DADOS DO REQUERIMENTO**

Requerimento
07 – Compartilhamento de Postes

Solicitante(s)
Fórum Reunião Funcional – CPFL 

**Aplicações Envolvidas**

  PP – Projetos Particulares;
  CCS - SAP;
	
**CONTROLE DE VERSÃO**
 
  Versão	Responsável	Descrição	Data
54	Rafael Piedade Oliveira	Elaboração do documento	283/09/2022
0	Gustavo Souza da Rosa	Elaboração do documento	29/08/2022


 **PROFISSIONAIS ENVOLVIDOS**

Nome	Contato
Rafael Piedade Oliveira	rafael.piedadeoliveira@nttdata.com

Gustavo Souza da Rosa	gustavo.souzarosa@everis.nttdata.com





**LEGENDAS DE PENDÊNCIAS NO DOCUMENTO**
	
	É possível realizar um CONTROL F (busca) pelos Prefixos abaixo e encontrar as pendências no documento.
	
Prefixo no Documento	Cor	Entendimento
[NECESSITA DEV SAP]:	Amarelo	Necessário desenvolvimento SAP/CCS/ECC.
[NECESSITA ALINHAMENTO ADR/AGV]:	Verde	Necessário alinhamento AGV.
[A DEFINIR]:	Azul	Necessário posicionamento da área de negócio ou detalhamento pendente.
[FORA DE ESCOPO]:	Azul-petróleo	Não contemplado no escopo do projeto e deverá ser tratado como change.



### ÍNDICE

``
LEGENDAS DE PENDÊNCIAS NO DOCUMENTO-2 - 
PONTOS DE ATENÇÃO-4 - 
DETALHAMENTO-5
``

```

1.0 Criação do Projeto-5
1.1 Login-5
1.2 Escolher Serviço-5
1.3 Contrato Novo ou Existente?-6
2.0 Criação do Contrato-8
2.1 Confirmar Dados Para Contrato-16
2.2 Anexar Arquivos – Contrato-16
3.0 Criação do Projeto-19
3.1 Confirmar Envio do Projeto	22
3.2 Anexar Arquivos - Projeto-22
4.0 Análise de Documentos-24
4.1 Assinatura de Contratos-28
4.2 Revisão do Pedido-30
5.0 Verificação de Contrato-30
6.0 Análise Comercial-32
7.0 Aguardando Negociação Com Cliente-35
8.0 Análise do Projeto-36
9.0 Envio Para Levantamento em Campo-41
10.0 Solicitação de Orçamento-42
10.1 Realização do Orçamento-44
10.2 Orçamento, Aprovação do Orçamento-46
10.3 Orçamento e Emissão de Fatura-51
10.4 Escolha do Cliente, Obra Pela Distribuidora ou Por Terceiros-55
10.5 Distribuidora irá executar a obra-60
10.6 Execução de Obra pela Distribuidora-61
10.6.1 Execução de Obra de Manutenção pela Distribuidora-63
10.7 Cliente irá Executar a Obra-64
10.8 Cliente irá Enviar os Documentos da Empresa Contratada-68
10.8.1 Solicitar Dados do Comitê-71
10.9 Comissionamento da Obra-74
10.9.1 Incorporação de Ativos e Restituição-77
11.0 Autorização Para Ocupação-83
12.0 Cadastro Técnico-88
13.0 Vistoria da Ocupação-89
14.0 Vistoria Autorização Vencida-92
15.0 Cancelar Autorização-93
16.0 Ação Administrativa-96
17.0 Gerar Nota de Corte-98
17.1 Gerar Pedido Autorização de Corte-100
17.2 Realizar Corte-103
```


### PONTOS DE ATENÇÃO

01: Este documento será utilizado para guiar o desenvolvimento da atividade 07 em seu primeiro GO LIVE para produção do projeto modernização. Além do objetivo inicial, futuramente esta EF servirá como base de conhecimento para novas solicitações, auxílio em atendimentos de chamados etc. Por este motivo, é importante destacar que sempre que houver uma alteração no fluxo da atividade 07, esta alteração seja refletida com atenção neste documento.  

	02: Diferente do diagrama originalmente apresentado, iremos colocar a etapa de confirmação antes da etapa de anexos, assim iremos continuar tendo a funcionalidade de projetos incompletos na modernização, igual no PP antigo. Importante: na modernização, em caso de projetos incompletos, não executar/disparar protocolo e/ou interfaces CCS. Criar um protocolo provisório para projetos incompletos (do site), exemplo: 0001INC, 0002INC etc. Em projetos incompletos, nos detalhes do projeto, exibir no topo da tela o informativo abaixo:

Informativo	Esta solicitação não foi finalizada, portanto não foi encaminhada para análise da distribuidora. Se desejar continuar com este pedido deve preencher as informações incompletas selecionando o botão CONTINUAR PEDIDO.

03: Hoje no PP antigo existe em torno de 907 grupos de análise, ficou definido que haverá uma simplificação. Validar documento complementar:

Nº	Documento Complementar
1	Tabela de Estrutura - Caixa de Análise PP.xlsx

	04: Toda análise descrita nesta EF irá passar pelo fluxo de acesso interno. Segue breve detalhamento do Fluxo de Login Interno e Parecer das Análises Necessárias: Listar grupos; pesquisar por atividade e outros filtros; listar projetos de um grupo; puxar projeto para seu inbox pessoal; selecionar grupo de análise; atribuir a atividade; abrir a atividade para análise; analisar anexos; anexar projeto e outros documentos; informar resultado; informar parecer. (Necessário desenvolver EF).

05: Utilizar o calendário do CCS para calcular os dias uteis (prazo das medidas) (já existe uma interface que foi implementada na demanda 1094 no PP antigo que busca essas informações no prazo de viabilidade das atividades 01 e 03).
06: É importante na entrega desta atividade existir pelo menos um relatório genérico que apresente todos os campos preenchidos pelo usuário interno ou externo durante esta atividade, opção de parecer, texto do parecer e informações consultadas do CCS, incluindo os campos da tela de acesso interno. 
	07: Iremos disponibilizar a opção para o usuário interno anexar documentos em todas as etapas de análises do projeto. Nesta funcionalidade, criar uma FLAG (Interno/Externo) para que a área responsável consiga definir a visualização destes arquivos. Os documentos internos não irão aparecer no acesso externo e nem serão enviados por e-mail ao cliente/responsável técnico.

Nº	Opção	Tabela/Coluna no Banco
1	Interno/Externo	

08: Criar a tabela de Validade do Projeto. Esta tabela irá servir para determinar a validade dos projetos que passarem pela Análise de Projeto desta atividade 07 conforme modelo abaixo (incialmente popular só para a classificação 07 e conforme formos detalhando os fluxos, completar esta tabela):

Nº	Classificação da atividade	Prazo de validade	Tabela/Coluna no Banco
1	07	6 Meses 	

09: Melhorar a tela de PESQUISA, para que quando digitado um protocolo, buscar tanto por Número de Atividade quando por Nota de Serviço  . 

10: Necessário que seja criado relatório com atividades canceladas por expiração de prazo da autorização.   Permitido para todos os usuários internos da CPFL (todos do O&M, independente da área (análise projeto ou fiscalização)).

	11: Sempre que o projeto for cancelado, caso tenha sido cadastrado no GISD ou informado pontos para faturamento, deverá ser realizado retirada do cadastro do GISD e a quantidade de pontos do faturamento  .

	12: [A DEFINIR]: É necessário revisar TODAS as análises (medidas, prazos e objetivos) deste documento.


#### DETALHAMENTO
### 1.0 Criação do Projeto  
### 1.1 Login 

	Para esta atividade serão necessários três tipos de logins: Interno - Distribuidora, Responsável Técnico e Cliente (Operadora). Não se aplica o detalhamento neste documento. 
Seguiremos para próxima etapa.
### 1.2 Escolher Serviço

Poderá executar esta etapa: Cliente (Operadora) ou Responsável Técnico.	
Diferente do PP antigo, começaremos pela escolha do serviço/atividade no fluxo desta EF 07 – Compartilhamento de Postes, pois a identificação da empresa será feita automaticamente após fornecimento dos dados do endereço (município). 
Na tela principal, serão exibidos todos os serviços disponíveis. Os serviços serão separados por abas: BAIXA TENSÃO (BT), MÉDIA TENSÃO (MT), ALTA TENSÃO (AT), OUTROS.
Haverá um ícone que representará o serviço em questão: “Compartilhamento de Postes”. Esse serviço será classificado como OUTROS. Ao selecionar o serviço “Compartilhamento de Postes”, será apresentada uma nova tela com a descrição dos serviços disponíveis:
Compartilhamento de Postes: Serviço para atendimento das solicitações de ocupação de postes (compartilhamento) da rede elétrica (aérea de distribuição) para telecomunicações e demais ocupantes. Esse serviço não se aplica à ocupação em postes ornamentais e torres metálicas e estruturas de linhas de transmissão.
Ao final do texto, apresentar um botão “Iniciar”.
### 1.3 Contrato Novo ou Existente?

Haverá um box para que o cliente/responsável técnico preencha com o CNPJ para que seja verificada a existência de contrato ou não. 




**Box Contrato**

Nº	Nome/Descrição do Campo	Tipo de Preenchimento	Obrigatório	Tabela/Coluna no Banco
1	CNPJ	Manual, onde será feita a busca interna pela existência de um projeto ou não. 	SIM	
2	Estado	Combobox apresentando lista de estados a ser selecionado (dentro da concessão das empresas CPFL).	SIM	
3	Município do projeto	Combobox apresentando lista de municípios a ser selecionado (dentro da concessão das empresas CPFL, de acordo com Estado selecionado no item 2).	SIM	

Com os dados do Município, iremos determinar a distribuidora que atenderá este projeto específico. Deve-se validar se o CNPJ tem contrato com a distribuidora [EMPRESA] no SAP CCS   (Validação da existência de contrato de compartilhamento deverá ser a mesma validação feita atualmente entre site PP e o SAP CCS). 
Caso não seja encontrado um contrato cadastrado com o documento informado, mostrar informativo a seguir:
 
Informativo	Opções
Verifique se o CNPJ digitado está correto! Não foi encontrado contrato relacionado a este CNPJ com a distribuidora [EMPRESA]. Deseja realizar um novo contrato com a [EMPRESA]?	Criar Novo Contrato    / Revisar CNPJ
Caso CRIAR NOVO CONTRATO iremos para a etapa 2.0 Criação do Contrato.

Caso tenha sido encontrado um contrato relacionado, será aberto uma lista de serviços:

Serviço	Necessidade de Projeto	Informativo
Apresentação de Projeto Para Ocupação de Poste	SIM	O Ocupante interessado em ocupar ou desocupar ou alterar a rede existente (inclusive a manutenção), em um dos 5 (cinco) pontos de fixação disponíveis na faixa de ocupação do poste, deverá apresentar no projeto conforme normas da Distribuidora e da ABNT.
A Distribuidora tem o prazo de 30 (trinta) dias para informar ao profissional responsável o resultado da análise do projeto após sua apresentação, com eventuais ressalvas e, quando for o caso, os respectivos motivos de reprovação e as providências corretivas necessárias.
Negociação de Contrato  	NÃO	A Ocupante interessada em solicitar a Renovação ou Distrato ou Aditivo contratual de qualquer cláusula do contrato a partir da sua data de emissão.
A Distribuidora tem o prazo de 30 (trinta) dias para informar ao cliente ou representante legal o resultado da análise da solicitação, com eventuais ressalvas e, quando for o caso, os respectivos motivos de reprovação e as providências corretivas necessárias.

Caso seja selecionado o serviço APRESENTAÇÃO DE PROJETO PARA OCUPAÇÃO DE POSTE iremos para a etapa 3.0 Criação do Projeto.

Caso seja selecionado o serviço NEGOCIAÇÃO DE CONTRATO iremos apresentar uma pergunta e uma lista de opções:


Por favor, selecionar o tipo de negociação:	•	Renovação
•	Aditivo
•	Distrato

Caso RENOVAÇÃO ou ADITIVO iremos para a etapa 2.0 Criação do Contrato.

Caso DISTRATO iremos para a etapa 2.3 Criação do Distrato do Contrato.


#### 2.0 Criação do Contrato 

Poderá executar esta etapa: Cliente (Operadora) ou Representante Legal ou Responsável Técnico..
Esta etapa ocorrerá somente caso seja um Novo Contrato ou caso seja um Contrato Existente para Tipo de Negociação igual a Renovação ou Aditivo.
.
Nesta etapa, o Cliente / Representante Legal deverá preencher os campos para dar continuidade ao processo:
	Inicialmente, mostrar ao Cliente / Representante Legal a seguinte questão para definir o tipo do cliente, ser respondida com um radio button.
Nome / Descrição do Campo	Opções	Tabela/Coluna no Banco
Para qual tipo de empresa será realizado o contrato?	( ) Pessoa jurídica detentora da concessão, autorização, licença ou permissão para explorar serviços de telecomunicações (telefonia, comunicação, TV a cabo, transmissão de dados etc.)
(  ) Prefeitura Municipal
(  ) Demais interessados	

	De acordo com a resposta, serão alterados os anexos necessários, apresentados na etapa 2.2 Anexar Arquivos – Contrato. Também deverá ser mostrado ao Cliente / Responsável Legal, a questão abaixo:


Nome / Descrição do Campo	Opções	Tabela/Coluna no Banco
Para qual tipo de empresa será realizado o contrato?	( ) Coletivo
( ) Restrito 	

	Ao passar o mouse em cima da opção, deverá mostrar um pop-up  com o informativo com a definição conforme detalhado a seguir:
Informativo	Coletivo: Ocupação para comercialização de dados de telecomunicação.


Informativo	Restrito: Ocupação para uso próprio.

	Seguir com o preenchimento dos dados para dar continuidade.

	Box Dados do(s) Ocupante(s)

Nº	Nome/Descrição do Campo	Tipo de Preenchimento	Obrigatório	Tabela/Coluna no Banco	Observação
1	Razão Social	Essa informação poderá ser automaticamente preenchida a partir dos dados do CNPJ cadastradas previamente no sistema e não pode ser alterada. 
Em caso de Novo Contrato, permitir preenchimento manual.	SIM		
2	Nome Fantasia	Mesma regra do 1.	SIM		
3	CNPJ do Ocupante	Mesma regra do 1.	SIM		
4	Inscrição Estadual	Mesma regra do 1.	SIM		
5	Inscrição Municipal	Mesma regra do 1.	NÃO		
6	Rua (Razão Social)	Mesma regra do 1.	SIM		
7	Número do Endereço (Razão Social)	Mesma regra do 1.	SIM		
8	Bairro (Razão Social)	Mesma regra do 1.	SIM		
9	CEP (Razão Social)	Mesma regra do 1.	SIM		
10	Cidade (Razão Social)	Mesma regra do 1.	SIM		
11	Estado (Razão Social)	Mesma regra do 1.	SIM		
12	Nome do(s) Solicitante(s)	Mesma regra do 1.	SIM		
13	Telefone/Celular do(s) Solicitante(s)	Mesma regra do 1.	SIM		
14	Número do pertinente ato de outorga (autorização/permissão/concessão/licença) expedido pela Anatel ou ANP.	Mesma regra do 1.	SIM		
15	Data do pertinente ato de outorga (autorização/permissão/concessão/licença) expedido pela Anatel ou ANP.	Mesma regra do 1.	SIM		
16	Quais a(s) cidade(s) que o(a) ocupante vai utilizar a infraestrutura da CPFL/RGE?

O filtro será pelo estado/município.	Combobox apresentando lista de municípios filtrados por estado a ser selecionado (dentro da concessão das empresas CPFL), podendo ser selecionado um ou mais municípios por estado.	SIM		
17	Para Ocupantes Novos – Qual a quantidade de postes que vai utilizar na rede da CPFL? 	Mesma regra do 1.	SIM caso Ocupantes Novos.		(Limite de 300 postes).
18	Para Ocupantes Existentes – Qual a quantidade de postes que utiliza atualmente na rede da CPFL?	Mesma regra do 1.	Sim caso Ocupantes Existentes		(Limite de 300 postes).


**Box Dados do Gestor Técnico**

Nº	Nome/Descrição do Campo	Tipo de Preenchimento	Obrigatório	Tabela/Coluna no Banco	Observação
1	Nome do Gestor Técnico (Gestor Técnico é o responsável pela parte técnica e projetos)	Essa informação poderá ser automaticamente preenchida a partir dos dados do CNPJ cadastradas previamente no sistema e não pode ser alterada. 
Em caso de Novo Contrato, permitir preenchimento manual.	SIM		
2	Cargo (Gestor Técnico)	Mesma regra do 1.	SIM		
3	E-mail (Gestor Técnico)	Mesma regra do 1.	SIM		Importante que seja solicitado confirmação do e-mail quando da abertura do pedido, para garantir que a informação está atualizada.
4	Telefone/Celular (Gestor Técnico)	Mesma regra do 1.	SIM		Importante que seja solicitado confirmação do e-mail quando da abertura do pedido, para garantir que a informação está atualizada.
5	Rua (Gestor Técnico)	Mesma regra do 1.	SIM		
6	Número do Endereço (Gestor Técnico)	Mesma regra do 1.	SIM		
7	Bairro (Gestor Técnico)	Mesma regra do 1.	SIM		
8	CEP (Gestor Técnico)	Mesma regra do 1.	SIM		
9	Cidade (Gestor Técnico)	Mesma regra do 1.	SIM		
10	Estado (Gestor Técnico)	Mesma regra do 1.	SIM		

**Box Dados do Gestor Comercial**
	
Nº	Nome/Descrição do Campo	Tipo de Preenchimento	Obrigatório	Tabela/Coluna no Banco
1	Nome do Gestor Comercial (Gestor Comercial  éComercial é o responsável pelo contrato e pagamento da fatura)	Essa informação poderá ser automaticamente preenchida a partir dos dados do CNPJ cadastradas previamente no sistema e não pode ser alterada. 
Em caso de Novo Contrato, permitir preenchimento manual.	SIM	
2	Cargo (Gestor Comercial)	Mesma regra do 1.	SIM	
3	E-mail (Gestor Comercial)	Mesma regra do 1.	SIM	
4	Telefone/Celular (Gestor Comercial)	Mesma regra do 1.	SIM	
5	Rua (Gestor Comercial)	Mesma regra do 1.	SIM	
6	Número do Endereço (Gestor Comercial)	Mesma regra do 1.	SIM	
7	Bairro (Gestor Comercial)	Mesma regra do 1.	SIM	
8	CEP (Gestor Comercial)	Mesma regra do 1.	SIM	
9	Cidade (Gestor Comercial)	Mesma regra do 1.	SIM	
10	Estado (Gestor Comercial)	Mesma regra do 1.	SIM	

**Box Dados do Representante Legal**

Nº	Nome/Descrição do Campo	Tipo de Preenchimento	Obrigatório	Tabela/Coluna no Banco
1	Nome do Representante Legal	Essa informação poderá ser automaticamente preenchida a partir dos dados do CNPJ cadastradas previamente no sistema e não pode ser alterada. 
Em caso de Novo Contrato, permitir preenchimento manual.	SIM	
2	Cargo (Representante Legal)	Mesma regra do 1.	SIM	
3	E-mail pessoal para ser incluído na assinatura digital (Representante Legal)	Mesma regra do 1.	SIM	
4	CPF (Representante Legal)	Mesma regra do 1.	SIM	
5	RG (Representante Legal)
	Mesma regra do 1.	SIM	


**Box Dados da Testemunha**

Nº	Nome/Descrição do Campo	Tipo de Preenchimento	Obrigatório	Tabela/Coluna no Banco
1	Nome da Testemunha	Essa informação poderá ser automaticamente preenchida a partir dos dados do CNPJ cadastradas previamente no sistema e não pode ser alterada. 
Em caso de Novo Contrato, permitir preenchimento manual.	SIM	
2	E-mail pessoal para ser incluído na assinatura digital (Testemunha)	Mesma regra do 1.	SIM	
3	CPF (Testemunha)	Mesma regra do 1.	SIM	
4	RG (Testemunha)
	Mesma regra do 1.	SIM	

#### 2.1 Confirmar Dados Para Contrato

Poderá executar esta etapa: Cliente (Operadora) ou Representante Legal.
Serão exibidos os dados previamente preenchidos pelo cliente ou representante, para confirmação dos dados. Dados fornecidos serão salvos para confecção do contrato.
Seguiremos para a etapa 2.2 Anexar Arquivos - Contrato.
## 2.2 Anexar Arquivos – Contrato
Documentação Necessária Para Elaboração de Contrato em Caso de:
a) Pessoa jurídica detentora da concessão, autorização, licença ou permissão para explorar serviços de telecomunicações (telefonia, comunicação, TV a cabo, transmissão de dados etc.):
Nº	Documentos Comerciais	Nome / Data / Hora dos Anexos	Situação 
	Parecer (máx. 400 caracteres)
1	Ato/Outorga/Licença expedido pela ANATEL ou dispensa de autorização nos casos em que a Ocupante possuir menos de 5 (cinco) mil acessos em serviço;	Nesta coluna deverá mostrar o Nome / Data / Hora da inserção dos Anexos.  	Aprovado / Reprovado	Campo de texto ao interno.
2	Contrato social e última alteração que se refiram à representação da Ocupante;	Mesma regra do 1. 	Aprovado / Reprovado	Mesma regra do 1. 
3	Cópia do RG e CPF do(s) representante(s) e testemunha que assinarão o contrato;	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 
4	Cartão de CNPJ atualizado;	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 
b) Prefeitura Municipal:
Nº	Documentos Comerciais	Nome / Data / Hora dos Anexos	Situação 
	Parecer (máx. 400 caracteres)
1	Ata de posse do(a) prefeito(a);	Nesta coluna deverá mostrar o Nome / Data / Hora da inserção dos Anexos.  	Aprovado / Reprovado	Campo de texto ao interno.
2	Cópia do RG e CPF  doCPF do(a) prefeito(a) e testemunha que assinarão o contrato;	Mesma regra do 1. 	Aprovado / Reprovado	Mesma regra do 1. 
3	Cartão de CNPJ atualizado	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 
c) Demais Interessados:
Nº	Documentos Comerciais	Nome / Data / Hora dos Anexos	Situação 
	Parecer (máx. 400 caracteres)
1	Contrato social e  últimae última alteração que se refiram à representação da Ocupante;	Nesta coluna deverá mostrar o Nome / Data / Hora da inserção dos Anexos.  	Aprovado / Reprovado	Campo de texto ao interno.
2	Cópia do RG e CPF do(s) representante(s) e testemunha que assinarão o contrato;	Mesma regra do 1. 	Aprovado / Reprovado	Mesma regra do 1. 
3	Cartão de CNPJ atualizado;	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 

Ao anexar os documentos, salvar data/hora de anexo e nome de cada documento e mostrar essa informação visualmente para o responsável técnico que está anexando.
Caso não sejam fornecidos todos os anexos, o contrato ficará com o status "pendente", exceto documentos opcionais item 11. (Contrato incompleto)
Os arquivos não poderão ser deletados, em caso de reprova, irá ser incluso novos anexos quando necessário. 
Após a etapa de anexos ser concluída (criação do contrato completo), enviar e-mail de confirmação para cliente final e/ou representante legal. 
Especificações	Redação do e-mail de confirmação para responsável técnico e cliente final 
Título do E-mail	Atividade [Número da Atividade] | Solicitação para Compartilhamento de Infraestrutura de Rede
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], [TÍTULO] informamos que a atividade se encontra em análise.
A Distribuidora tem o prazo de 30 (trinta) dias para informar ao Ocupante e ao profissional responsável o resultado da análise, com eventuais ressalvas e, quando for o caso, os respectivos motivos de reprovação e as providências corretivas necessárias. 

Permanecemos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].
Fonte	Calibri; 12px; RGB 0-0-0
Também é após os anexos que será obtido o protocolo SAP/ git número de atividade.   
Seguiremos para a etapa 4.0 Análise de Documentos.
2.3 Criação da negociação dedo Distrato do  Contrato

Poderá executar esta etapa: Cliente (Operadora) ou Representante Legal ou Responsável Técnico..
Esta etapa ocorrerá somente caso seja um Contrato Existente (após selecionada a opção NEGOCIAÇÃO DE CONTRATO).

**Box Dados do Cliente**	

Para Tipo de Negociação igual a Renovação ou Aditivo, solicitar o preenchimento dos formulários a seguir:

	Neste momento, o preenchimento dos dados pessoais do cliente deverá buscar automaticamente os dados de Nº1 a Nº3 da tabela abaixo, devendo preencher manualmente a linha de Nº4 e Nº5.

Nº	Nome / Descrição do Campo	Tipo de Preenchimento	Obrigatoriedade	Tabela / Coluna no Banco
1	CNPJ	Preenchido automaticamente.	SIM	
2	Razão Social	Preenchido automaticamente.	SIM	
3	Nome Fantasia	Preenchido automaticamente.	SIM	
4	Plaqueta	Manual *texto livre*	SIM	
5	Grupo Econômico	Manual	NÃO	

OBS: As informações (4 e 5) da tabela serão armazenadas no SAP CCS. As informações de 1 a 3 serão provenientes do SAP CCS.

**Box Dados do Pedido**

Nº	Nome / Descrição do Campo	Observações	Tabela / Coluna no Banco	Observações
1	Detalhar a solicitação:			

Para Tipo de Negociação igual a Renovação ou Aditivo, seguir para etapa 2.4 Confirmar Envio do Dados da Negociação.

Para Tipo de Negociação igual a Distrato, solicitar o preenchimento dos formulários a seguir:

Nº	Nome/Descrição do Campo	Tipo de Preenchimento	Obrigatório	Tabela/Coluna no Banco	Observação
1	Razão Social	Essa informação poderá ser automaticamente preenchida a partir dos dados do CNPJ cadastradas previamente no sistema.	SIM		
2	Nome Fantasia	Mesma regra do 1.	SIM		
3	CNPJ do Ocupante	Mesma regra do 1.	SIM		
4	Inscrição Estadual	Mesma regra do 1.	SIM		
5	Inscrição Municipal	Mesma regra do 1.	NÃO		
6	Rua (Razão Social)	Mesma regra do 1.	SIM		
7	Número do Endereço (Razão Social)	Mesma regra do 1.	SIM		
8	Bairro (Razão Social)	Mesma regra do 1.	SIM		
9	CEP (Razão Social)	Mesma regra do 1.	SIM		
10	Cidade (Razão Social)	Mesma regra do 1.	SIM		
11	Estado (Razão Social)	Mesma regra do 1.	SIM		
12	Nome do(s) Solicitante(s)	Mesma regra do 1.	SIM		
13	Telefone/Celular do(s) Solicitante(s)	Mesma regra do 1.	SIM		
14	Ramo de Atividade do Ocupante	Mesma regra do 1.	SIM		

**Box Dados do Representante Legal**

Nº	Nome/Descrição do Campo	Tipo de Preenchimento	Obrigatório	Tabela/Coluna no Banco
1	Nome do Representante Legal	Essa informação poderá ser automaticamente preenchida a partir dos dados do CNPJ cadastradas previamente no sistema e não pode ser alterada. 	SIM	
2	Cargo (Representante Legal)	Mesma regra do 1.	SIM	
3	E-mail pessoal para ser incluído na assinatura digital (Representante Legal)	Mesma regra do 1.	SIM	
4	CPF (Representante Legal)	Mesma regra do 1.	SIM	
5	RG (Representante Legal)
	Mesma regra do 1.	SIM	


**Box Dados da Testemunha**

Nº	Nome/Descrição do Campo	Tipo de Preenchimento	Obrigatório	Tabela/Coluna no Banco
1	Nome da Testemunha	Essa informação poderá ser automaticamente preenchida a partir dos dados do CNPJ cadastradas previamente no sistema e não pode ser alterada. 
Em caso de Novo Contrato, permitir preenchimento manual.	SIM	
2	E-mail pessoal para ser incluído na assinatura digital (Testemunha)	Mesma regra do 1.	SIM	
3	CPF (Testemunha)	Mesma regra do 1.	SIM	
4	RG (Testemunha)
	Mesma regra do 1.	SIM	

**Box Dados do Pedido**

Nº	Nome / Descrição do Campo	Observações	Tabela / Coluna no Banco	Observações
1	Quantos pontos serão desocupados?			
2	Número da atividade ou nota de serviço da desocupação			

### 2.4 Confirmar Envio do Dados da NegociaçãoDistrato

Poderá executar esta etapa: Cliente (Operadora) ou Representante Legal.
Serão exibidos os dados previamente preenchidos pelo cliente ou representante, para confirmação dos dados. Dados fornecidos serão salvos para analisar a solicitação de negociação.
Seguiremos para a etapa 2.5 Anexar Arquivos - Negociação.
2.5 Anexar Arquivos – NegociaçãoDistrato
Documentação Necessária Para Negociação de Contrato em Caso de:
a) Para Tipo de Negociação igual a Distrato:
Nº	Documentos Comerciais	Nome / Data / Hora dos Anexos	Situação 
	Parecer (máx. 400 caracteres)
1	Contrato social e última alteração que se refiram à representação da Ocupante;	Mesma regra do 1. 	Aprovado / Reprovado	Mesma regra do 1. 
2	Cartão de CNPJ atualizado;	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 
3	Cópia do RG e CPF do(s) representante(s) que assinará o contrato;	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 
4	Cópia do RG e CPF da testemunha que assinará o contrato;	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 
b) Para Tipo de Negociação igual a Renovação ou Aditivo, os documentos serão opcionais:
Nº	Documentos Comerciais	Nome / Data / Hora dos Anexos	Situação 
	Parecer (máx. 400 caracteres)
1	Outros documentos	Nesta coluna deverá mostrar o Nome / Data / Hora da inserção dos Anexos.  	Aprovado / Reprovado	Campo de texto ao interno.
Ao anexar os documentos, salvar data/hora de anexo e nome de cada documento e mostrar essa informação visualmente para o responsável técnico que está anexando.
Caso não sejam fornecidos todos os anexos, o contrato ficará com o status "pendente", exceto documentos opcionais item b)..
Os arquivos não poderão ser deletados, em caso de reprova, irá ser incluso novos anexos quando necessário. 
Após a etapa de anexos ser concluída (criação do contrato completo), enviar e-mail de confirmação para cliente final e/ou representante legal. 
Especificações	Redação do e-mail de confirmação para responsável técnico e cliente final 
Título do E-mail	Atividade [Número da Atividade] | Solicitação para Compartilhamento de Infraestrutura de Rede
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], [TÍTULO] informamos que a atividade se encontra em análise.
A Distribuidora tem o prazo de 30 (trinta) dias para informar ao Ocupante e ao profissional responsável o resultado da análise, com eventuais ressalvas e, quando for o caso, os respectivos motivos de reprovação e as providências corretivas necessárias. 

Permanecemos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].
Fonte	Calibri; 12px; RGB 0-0-0
Também é após os anexos que será obtido o protocolo SAP/ número de atividade.   
Seguiremos para a etapa 4.0 Análise de Documentos.

### 3.0 Criação do Projeto

Poderá executar esta etapa: Responsável Técnico.  
Esta etapa ocorrerá somente caso seja um Contrato Existente (após selecionada a opção Apresentação de Projeto Para Ocupação de Poste) ou após aprovação da análise (2) para um Contrato Novo.

**Box Dados do Cliente**	

	Neste momento, o preenchimento dos dados pessoais do cliente deverá buscar automaticamente os dados de Nº1 a Nº3 da tabela abaixo, devendo preencher manualmente a linha de Nº4 e Nº5.

Nº	Nome / Descrição do Campo	Tipo de Preenchimento	Obrigatoriedade	Tabela / Coluna no Banco
1	CNPJ	Preenchido automaticamente.	SIM	
2	Razão Social	Preenchido automaticamente.	SIM	
3	Nome Fantasia	Preenchido automaticamente.	SIM	
4	Plaqueta	Manual *texto livre*	SIM	
5	Grupo Econômico	Manual	NÃO	

OBS: As informações (4 e 5) da tabela serão armazenadas no SAP CCS. As informações de 1 a 3 serão provenientes do SAP CCS.

**Box Dados do Projeto**

•	O item 2 deve sempre ser maior que zero, caso não seja, mostrar o informativo abaixo: 
Informativo	Necessário informar a Quantidade de Postes relacionadas ao projeto.

•	Um dos itens 3, 4, 5 e 6 devem ser preenchidos, caso não seja, mostrar o informativo abaixo: 
Informativo	Necessário informar quantidade de Pontos do projeto, que serão: novas ocupações e/ou ocupados atualmente e/ou a serem desocupados e/ou a serem regularizados. 

Nº	Nome / Descrição do Campo	Observações	Tabela / Coluna no Banco	Observações
1	Título do Projeto			
2	Total Quantidade de Postes	Limite de 300 postes  		Inserir pop-up de aviso com o limite de 300 postes
"Na apresentação do projeto limitar a quantidade de postes em 300 postes". 
3	Total Quantidade de Pontos   no Projeto	Automático		Automático, através da soma dos itens 4 a 7. 

4	Pontos Novos			
5	Pontos a desocupar			
6	Pontos já ocupados			
7	Pontos a regularizar			
8	Total Quantidade de Pontos Faturados	Automático		(somatório dos itens 4, e 7, menos o item 5)

**Total Quantidade de Pontos = Item4 + Item7 – Item5**

OBS: 
Exemplos Total Quantidade de Pontos:
1 - Quantidade de pontos: Pontos Novos 10, Pontos a Desocupar 1, Pontos Já Ocupados 2, Pontos a Regularizar 3.
Total Quantidade de Pontos no Projeto = 16; 
Total Quantidade de Pontos Faturados = 12 (10-1+0+3=12 pontos projeto enviados para SAP);

2 - Quantidade de pontos: Pontos Novos 0, Pontos a Desocupar 15, Pontos Já Ocupados 4, Pontos a Regularizar 5.
Total Quantidade de Pontos no Projeto = 24; 
Total Quantidade de Pontos Faturados = -10 (0+0-15+5=-10 pontos projeto enviados para SAP);
3 - Quantidade de pontos: Pontos Novos 0, Pontos a Desocupar 0, Pontos Já Ocupados 20, Pontos a Regularizar 0.
Total Quantidade de Pontos no Projeto = 20; 
Total Quantidade de Pontos Faturados = 0 (0 pontos projeto enviados para SAP);

4 - Quantidade de pontos: Pontos Novos 0, Pontos a Desocupar 0, Pontos Já Ocupados 0, Pontos a Regularizar 30.
Total Quantidade de Pontos no Projeto = 30; 
Total Quantidade de Pontos Faturados = 30 (30 pontos projeto enviados para SAP);

5- Quantidade de pontos: Pontos Novos 0, Pontos a Desocupar 0, Pontos Já Ocupados 5, Pontos a Regularizar 28.
Total Quantidade de Pontos no Projeto = 33; 
Total Quantidade de Pontos Faturados = 28 (28 pontos projeto enviados para SAP);

As informações da tabela serão armazenadas no SAP CCS.




**Box Rota do Projeto**

Deverá haver um informativo explicando o preenchimento deste box conforme detalhado abaixo:

Informativo	Informar todas as ruas relacionadas ao projeto de compartilhamento apresentado para avaliação da distribuidora.
Existirá um campo para informar o endereço, se o endereço for escolhido pela interface (web logradouro), os campos de endereço serão automaticamente preenchidos. Caso não tenha encontrado pela interface web logradouro, haverá um informativo para confirmação do endereço procurado. Após confirmação, liberar o preenchimento manual.
Informativo	Verifique se o endereço digitado está correto, pois não foi encontrado em nossa base de endereços. Deseja incluir novo endereço manualmente?	Confirmar / Editar

Nº	Nome / Descrição do Campo	Obrigatório	Tabela / Coluna no Banco
1	Logradouro	SIM	
2	Número Inicial	SIM	
3	Número Final	SIM	
4	Bairro	SIM	
5	Município	SIM	

Abaixo do endereço preenchido nesta etapa, haverá um botão Adicionar Endereço, e abrirá uma nova caixa para adicionar o segundo endereço e assim por diante conforme necessidade do projeto. Os endereços fornecidos serão apresentados conforme sua inserção da rota.
Haverá um botão Cancelar Projeto,   que encerrará toda a etapa de criação do projeto (não afetando seu contrato), e iremos alterar o STATUS conforme detalhado abaixo. (Botão "Cancelar projeto" deverá estar disponível em toda fase de cadastramento do projeto). 


Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Cancelado	Cancelado	Ao ser escolhida a opção Cancelar Projeto na etapa 3.0. 
2	Externo		Cancelado	Cancelado	Ao ser escolhida a opção Cancelar Projeto na etapa 3.0.

### 3.1 Confirmar Envio do Projeto

Poderá executar esta etapa: Cliente (Operadora) ou Responsável Técnico.
Serão exibidos os dados previamente preenchidos pelo projetista para confirmação dos dados. Projeto será salvo como projeto incompleto.   (Salvar o projeto se confirmados os dados. Caso seja necessário revisão dos dados, voltar para edição dos dados fornecidos, loop até aprovar dados e salvará como projeto incompleto).
Seguiremos para próxima etapa.
## 3.2 Anexar Arquivos - Projeto  

Poderá executar esta etapa: Cliente (Operadora) ou Responsável Técnico. 
Neste fluxo, o anexo de documentos deverá ser realizado por tipo de documento (podendo ser anexado mais de um documento por tipo), sendo feitos os anexos separadamente, conforme tabela a seguir. Limitar tamanho dos anexos conforme regras atuais do site PP. Verificar questão de proibir anexar arquivo ZIP (segurança da informação).
[A DEFINIR]: Não existe hoje no PP aprovação ou reprovação de documentos (coluna Situação abaixo). Verificar esta funcionalidade com o David/Thomas.

Nº	Documentos Técnicos	Obrigatoriedade	Nome / Data / Hora dos Anexos	Situação 
	Parecer (máx. 500 caracteres)
1	Memorial Descritivo	SIM	Nesta coluna deverá mostrar o Data / Hora / Nome do arquivo /da inserção dos Anexos, ordenados por data/hora do mais novo para o mais antigo.  	Sem pendência / Com pendência	Campo de texto ao interno.
2	Carta Apresentação	SIM	Mesma regra do 1. 	Sem pendência / Com pendência	Mesma regra do 1. 
3	Cronograma	SIM	Mesma regra do 1.	Sem pendência / Com pendência	Mesma regra do 1. 
4	ART	SIM	Mesma regra do 1.	Sem pendência / Com pendência	Mesma regra do 1. 
5	CREA/CFT	SIM	Mesma regra do 1.	Sem pendência / Com pendência	Mesma regra do 1. 
6	Projeto (dwg, esforço)	SIM	Mesma regra do 1.	Sem pendência / Com pendência	Mesma regra do 1. 
7	Especificação de Equipamentos	SIM	Mesma regra do 1.	Sem pendência / Com pendência	Mesma regra do 1. 
8	Faixa de Domínio 	NÃO	Mesma regra do 1.	Sem pendência / Com pendência	Mesma regra do 1. 
9	Termo Compromisso	SIM	Mesma regra do 1.	Sem pendência / Com pendência	Mesma regra do 1. 
10	Plaqueta	SIM	Mesma regra do 1.	Sem pendência / Com pendência	Mesma regra do 1. 
11	Outros 	NÃO	Mesma regra do 1.	Sem pendência / Com pendência	Mesma regra do 1. 
Adicionar botão abaixo dos anexos, para que a distribuidora marque como “Sem pendência” todos os documentos ao mesmo tempo, desde que nenhum anexo tenha sido marcado com o “Com pendência”.
Ao anexar os documentos, salvar data/hora de anexo e nome de cada documento e mostrar essa informação visualmente para o responsável técnico que está anexando.
Caso não sejam fornecidos todos os anexos, o projeto ficará com o status "Projeto incompleto”, exceto documentos opcionais item 11.
Após a geração do protocolo da atividade para análise do projeto, os arquivos não poderão ser deletados, em caso de reprova, serão inclusos novos anexos quando necessário. 
Após a etapa de anexos ser concluída (criação do projeto completo  ), o sistema deverá:
•	Enviar e-mail de confirmação para responsável técnico e cliente final. Informar: título do projeto, número protocolo/atividade e situação atual do projeto;
•	Exibir informativo na tela ao cliente/responsável técnico para conhecimento.
Especificações	Redação do e-mail de confirmação para responsável técnico e cliente final
Título do E-mail	Atividade [Número da Atividade] | Solicitação para Compartilhamento de Infraestrutura de Rede
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], [TÍTULO] informamos que a atividade se encontra em análise.
Conforme Resolução Conjunta ANEEL/ANATEL 001/1999 a Distribuidora tem o prazo total de até 90 (noventa) dias, contado da data de seu recebimento da solicitação, para informar ao Ocupante e ao profissional responsável o resultado da análise da atividade.

No resultado da análise da solicitação serão apresentadas eventuais ressalvas e, quando for o caso, os respectivos motivos de reprovação e as providências corretivas necessárias.

Permanecemos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].
Fonte	Calibri; 12px; RGB 0-0-0



**Informativo Conforme Resolução Conjunta ANEEL/ANATEL 001/1999 a Distribuidora tem o prazo total de até 90 (noventa) dias, contado da data de seu recebimento da solicitação, para informar ao Ocupante e ao profissional responsável o resultado da análise da atividade.**

No resultado da análise da solicitação serão apresentadas eventuais ressalvas e, quando for o caso, os respectivos motivos de reprovação e as providências corretivas necessárias.
Também é após os anexos que será obtido o protocolo SAP/ número de atividade. 
Seguir para a etapa 6.0.
## 4.0 Análise de Documentos

Poderá executar esta etapa: Interno – Distribuidora.
Ao chegar nesta etapa criaremos a Análise Comercial (1) com loop e iremos alterar o STATUS do projeto conforme detalhado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando Análise Comercial 
	Aguardando 	Junto com a criação da análise (1). 
2	Interno		Em Análise Comercial 
	Em Análise 	Quando a atividade é atribuída ao analista 
3	Externo		Em Análise Comercial 
	Em Análise 	Junto com a criação da análise (1).
4	Interno		Aguardando Revisão de Contrato 	 Aguardando	Caso criarmos esta análise (1) após escolha de Revisar Contrato por parte do cliente na etapa 4.1
5	Interno		Revisão de Contrato em Análise 	Em Análise	Quando a atividade é atribuída ao analista
6	Externo		Revisão de Contrato em Análise	Revisão em Análise	Caso criarmos esta análise (1) após escolha de Revisar Contrato por parte do cliente na etapa 4.1


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
1	Análise Comercial	Nesta análise, abrir e fechar medida X028 com o seu resultado.	[A DEFINIR]:30 dias	Verificar a documentação fornecida pelo Cliente ou Responsável Técnico. 	•	Aprovado
•	Reprovado

Com o resultado da análise (1):

•	Para CONTRATO NOVO, RENOVAÇÃO OU ADITIVO: Caso APROVADO iremos para a etapa 4.1 Assinatura de Contratos e alteraremos o STATUS do projeto conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando Análise e Assinatura de Contrato pelo Cliente
	Aguardando	Ao ser escolhido a opção APROVADO na análise (1) 
2	Externo		Aguardando Análise e Assinatura de Contrato pelo Cliente 
	Aguardando	Ao ser escolhido a opção APROVADO na análise (1)
 




Especificações	Redação do e-mail da análise (1) aprovada
Título do E-mail	Atividade [Número da Atividade] | Celebração do contrato de Compartilhamento de Infraestrutura de Rede
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que a análise comercial foi aprovada, portanto a próxima etapa será a assinatura do contrato de Compartilhamento de Infraestrutura de Rede que será enviado por meio do DocuSign para assinatura digital dos representantes legais e testemunha.. 
(SOMENTE PAR CONTRATO NOVO)O contrato foi emitido e deve ser impresso em três vias de igual teor e assinado por dois responsáveis legais.

Se tratando de contrato novo, 
Oos projetos somente serão apresentados após a assinatura de ambas as partes. contrato assinado deve ser devolvido para dar continuidade ao projeto.
(PARA TODOS OS CASOS)

Colocamo-nos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

•	Para DISTRATO: Caso APROVADO iremos para a etapa 4.1 Assinatura de Contratos e alteraremos o STATUS do projeto conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando Análise e Assinatura do Distrato do Contrato pelo Cliente
	Aguardando	Ao ser escolhido a opção APROVADO na análise (1) 
2	Externo		Aguardando Análise e Assinatura do Distrato do Contrato pelo Cliente 
	Aguardando	Ao ser escolhido a opção APROVADO na análise (1)
 


Especificações	Redação do e-mail da análise (1) aprovada
Título do E-mail	Atividade [Número da Atividade] | Distrato do contrato de Compartilhamento de Infraestrutura de Rede
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que a análise comercial foi aprovada, portanto a próxima etapa será a assinatura do Distrato do Contrato de Compartilhamento de Infraestrutura de Rede que será enviado por meio do DocuSign para assinatura digital dos representantes legais e testemunha.

O processo será concluído após a assinatura de ambas as partes.
. 
O distrato foi emitido e deve ser impresso em três vias de igual teor e assinado por dois responsáveis legais.

O distrato assinado deve ser devolvido para dar continuidade ao processo.

Colocamo-nos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;


•	Caso REPROVADO: iremos para a etapa 4.2 Revisão do Pedido, enviaremos um e-mail e alteraremos o STATUS do projeto conforme detalhado abaixo:


Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando Revisão de Documentos
	Aguardando	Ao ser escolhido a opção REPROVADO na análise (1) 
2	Externo		Aguardando Revisão de Documentos
	Aguardando	Ao ser escolhido a opção REPROVADO na análise (1)

Especificações	Redação do e-mail da análise (1) reprovada
Título do E-mail	Atividade [Número da Atividade] | Análise comercial reprovada 
Corpo do E-mail	
Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que está a análise comercial em nome de [NOME DO CLIENTE] foi reprovada.

Entenda abaixo qual foi o motivo da reprova:
[TEXTO DO PARECER]

Necessário que haja a regularização da(s) pendência(s) apontada(s), a fim de seguirem com uma nova análise.

Permanecemos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].   

Fonte	Calibri; 12px; RGB 0-0-0


### 4.1 Assinatura de Contratos

Poderá executar esta etapa: Cliente – Operadora ou Representante Legal.	
	Nesta etapa o Cliente – Operadora ou Representante Legal deverá assinar o contrato e anexá-lo ao projeto através do botão ANEXAR CONTRATO ASSINADO, ou, pedir a revisão do contrato através do botão REVISAR CONTRATO.
	
De acordo com a escolha do cliente:

•	Caso ANEXAR CONTRATO ASSINADO iremos para a etapa 5.0 Verificação de Contrato e alteraremos o STATUS do projeto conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando a análise do contrato
	Aguardando 	Ao ser escolhido a opção ANEXAR CONTRATO ASSINADO pelo cliente na etapa 4.1 Assinatura de Contratos
2	Interno		Contrato em Análise 
	Em Análise 	Quando a atividade é atribuída ao analista 
3	Externo		Contrato em Análise 
	Em Análise	Ao ser escolhido a opção ANEXAR CONTRATO ASSINADO pelo cliente na etapa 4.1 Assinatura de Contratos


•	Caso REVISAR CONTRATO iremos disponibilizar um campo de texto para preenchimento por parte do Cliente (Operadora) ou Representante Legal e iremos voltar a etapa 4.0 Análise de Documentos, abrindo uma nova Análise Comercial (1) com loop. O texto informado pelo Cliente deverá ser exibido para ambos na análise (1) criada após pedido de revisão: Interno – Distribuidora, e Externo - Cliente (Operadora) ou Representante Legal. 

[A DEFINIR]: Não existe hoje no PP este Login de Cliente, como iremos salvar esses “pareceres”? Ver com Thomas. 

### 4.2 Revisão do Pedido

Poderá executar esta etapa: Cliente (Operadora) ou Representante Legal.
Caso chegue nesta etapa, haverá um botão Revisar Pedido será permitido alterar os dados de formulário(s) previamente preenchido(s) e passar pela etapa 2.2 ou 2.5 Anexar Arquivos novamentenovamente acrescentando novos arquivos sem remover os já existentes. 
Após a conclusão da etapa de Anexos, a revisão estará concluída e voltaremos para a etapa 4.0 Análise de Documentos, abrindo uma nova Análise Comercial (1) com loop.

### 5.0 Verificação de Contrato

Poderá executar esta etapa: Interno – Distribuidora.
Ao chegar nesta etapa criaremos a Análise Comercial (2) com loop. 


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
2	Análise Comercial	Nesta análise, abrir e fechar a medida X028 com o seu resultado.	[A DEFINIR]:15 dias	Verificar a documentação assinada pelo cliente / representante legal. 	•	Aprovado Comercialmente e Liberado Para Apresentação de Projeto (opção disponível para Contrato Novo)
•	Reprovado
•	Concluído (opção disponível para Negociação de Contrato)


Com o resultado da análise (2):

•	Caso Aprovado Comercialmente e Liberado Para Apresentação de Projeto: iremos para a etapa 3.0 Criação do Projeto, enviaremos um e-mail e e alteraremos o STATUS do projeto conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando responsável técnico incluir projeto de ocupação 	Aguardando	Ao ser escolhido a opção Aprovado Comercialmente e Liberado Para Apresentação de Projeto na análise (2) 
2	Externo		Aguardando responsável técnico incluir projeto de ocupação 	Aguardando	Ao ser escolhido a opção Aprovado Comercialmente e Liberado Para Apresentação de Projeto na análise (2)
 
Especificações	Redação do e-mail da análise (2) aprovada
Título do E-mail	Atividade [Número da Atividade] | Contrato de Compartilhamento de Infraestrutura de Rede
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que a etapa de contratação foi concluída, portanto a próxima etapa será a apresentação do projeto de Compartilhamento de Infraestrutura de Rede. 
A Ocupante, através de um responsável técnico legalmente qualificado e habilitado, com registro no competente conselho de classe, deverá encaminhar toda a documentação técnica no site de projetos para seguir com a solicitação.

Colocamo-nos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

•	Caso Reprovado: iremos para a etapa 4.1 Assinatura de Contratos, enviaremos um e-mail e alteraremos o STATUS do projeto conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando análise e assinatura de contrato pelo cliente	Aguardando	Ao ser escolhido a opção Reprovado na análise (2) 
2	Externo		Aguardando análise e assinatura de contrato pelo cliente	Aguardando	Ao ser escolhido a opção Aprovado Comercialmente e Liberado Para Apresentação de Projeto na análise (2)

Especificações	Redação do e-mail da análise (2) reprovada
Título do E-mail	Atividade [Número da Atividade] | Análise comercial reprovada 
Corpo do E-mail	
Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que está a análise comercial em nome de [NOME DO CLIENTE] foi reprovada.

Entenda abaixo qual foi o motivo da reprova:
[TEXTO DO PARECER]

Necessário que haja a regularização da(s) pendência(s) apontada(s), a fim de seguirem com uma nova análise.

Permanecemos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].   

Fonte	Calibri; 12px; RGB 0-0-0

•	Caso Concluído (opção disponível para Negociação de Contrato): enviaremos um e-mail e alteraremos o STATUS do projeto conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Negociação de contrato concluída 	Concluído	Ao ser escolhido a opção Concluído (2) 
2	Externo		Negociação de contrato concluída	Concluído	Ao ser escolhido a opção Concluído (2).
 
Especificações	Redação do e-mail da análise (2) concluída
Título do E-mail	Atividade [Número da Atividade] | Negociação de Contrato de Compartilhamento de Infraestrutura de Rede
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que a solicitação foi concluída.

Colocamo-nos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

### 6.0 Análise Comercial

Poderá executar esta etapa: Interno – Distribuidora.
Nesta etapa, será aberta uma Análise Comercial (3) com loop conforme detalhado abaixo:


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
3	Análise Comercial	Nesta análise, abrir e fechar a medida X028 com o seu resultado.	[A DEFINIR]:3015 dias	Verificar dados fornecidos na criação do projeto.	•	Aprovado Comercialmente e Liberado Para Análise Técnica
•	Reprovado Comercialmente



Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando Análise Comercial 
	Aguardando 	Junto com a criação da análise (3). 
2	Interno		Em Análise Comercial 
	Em Análise 	Quando a atividade é atribuída ao analista 
3	Externo		Em Análise Comercial 
	Em Análise 	Junto com a criação da análise (3).

Com o resultado da análise (3):

•	Caso Aprovado Comercialmente e Liberado Para Análise Técnica: iremos para a etapa 8.0 Análise do Projeto e alteraremos o STATUS do projeto conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando análise técnica	Aguardando	Ao ser escolhido a opção Aprovado Comercialmente e Liberado Para Análise Técnica na análise (3) 
2	Interno		Em análise técnica	Em análise	Quando a atividade é atribuída ao analista
3	Externo		Em análise técnica	Em análise	Ao ser escolhido a opção Aprovado Comercialmente e Liberado Para Análise Técnica na análise (3) 

Campo texto do parecer deverá possuir até mil caracteres.   (Texto da reprova comercial deverá ser exibido para o cliente/responsável técnico ao consultar site PP).
[A DEFINIR]: Verificar com Thomas a possibilidade do requerimento abaixo.
Na tela de gestão de projetos interno, o sistema deve permitir filtrar por CNPJ todos os projetos pendentes APROVAÇÃO COMERCIAL, sendo que a equipe da comercial poderá aprovar todos os projetos pendentes de uma única vez.

•	Caso Reprovado Comercialmente: iremos para a etapa 7.0 Aguardando Negociação Com Cliente  e alteraremos o STATUS do projeto conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Análise comercial reprovada	Reprovado	Ao ser escolhido a opção Reprovado Comercialmente na análise (3) 
2	Externo		Análise comercial reprovada	Reprovado	Ao ser escolhido a opção Reprovado Comercialmente na análise (3) 

Especificações	Redação do e-mail da análise (3) reprovada
Título do E-mail	Atividade [Número da Atividade] | Análise comercial reprovada 
Corpo do E-mail	
Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE] em nome de [NOME DO CLIENTE], informamos que a análise comercial foi REPROVADA.

Entenda abaixo qual foi o motivo da reprova:
[TEXTO DO PARECER]  

Necessário que haja a regularização da(s) pendência(s) apontada(s), a fim de seguirem com uma nova análise.

Permanecemos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].   

Fonte	Calibri; 12px; RGB 0-0-0

Texto da reprova comercial deverá ser exibido para o cliente/responsável técnico ao consultar site PP.
Campo texto do parecer deverá possuir até mil caracteres.   
[A DEFINIR]: Verificar com Thomas a possibilidade do requerimento abaixo.
Na tela de gestão de projetos interno, o sistema deve permitir filtrar por CNPJ todos os projetos pendentes REPROVAÇÃO COMERCIAL, sendo que a equipe da comercial poderá reprovar todos os projetos pendentes de uma única vez.

## 7.0 Aguardando Negociação Com Cliente

Poderá executar esta etapa: Responsável Técnico.
Caso chegue nesta etapa, haverá três botões a serem escolhidos:
Reapresentar Projeto, Cancelar Projeto, Negociar Contrato.
•	Caso Negociar Contrato: iremos para a etapa 2.0 Criação do Contrato para que sejam preenchidos novamente os dados.
•	Caso Reapresentar Projeto: iremos para a etapa 3.0 Criação do Projeto para que os dados sejam editados, e anexos revisados.
•	Caso Cancelar Projeto: encerrará todo o processo realizado na criação do projeto (não incluso o contrato) e alteraremos o STATUS conforme detalhado abaixo.



Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Cancelado	Cancelado	Ao ser escolhida a opção Cancelar Projeto na etapa 7.0. 
2	Externo		Cancelado	Cancelado	Ao ser escolhida a opção Cancelar Projeto na etapa 7.0.
### 8.0 Análise do Projeto

Poderá executar esta etapa: Interno – Distribuidora.
	Nesta etapa, iremos criar uma Técnica O&M – Análise Projetos (4), conforme detalhado abaixo.
Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
4	O&M - Análise  Projeto	Abrir medida X030 com a criação desta análise. Fechar X030 com os resultados: Reprovado; Necessidade de obras na rede; Aprovado sem obras na rede.	30 dias corridos da primeira abertura desta análise. 
Caso vá para Levantamento em Campo, o prazo não será reiniciado, mantendo o prazo original de 30 dias da abertura desta análise.
Caso Reprovado, ao retornar nesta análise, reiniciar contagem do prazo.	Análise e aprovação do projeto.	•	Reprovado
•	Levantamento em campo
•	Necessidade de obras na rede
•	Aprovado sem obras na rede


•	Caso Reprovado: haverá um informativo para que o analista confirme a reprovação, conforme detalhado abaixo.

Informativo	Opções
Deseja reprovar o projeto?	Reprovar Projeto / Revisar Opção
•	Caso escolhida a opção Revisar Opção: será reaberta as opções da Análise (4).
•	Caso escolhida a opção Reprovar Projeto: a atividade irá voltar ao responsável técnico permitindo correção dos formulários e adição de novos anexos na etapa 3.0 Criação do Projeto. O site irá atualizar o STATUS e enviar e-mail ao Responsável Técnico e ao Cliente conforme detalhado abaixo: 
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Projeto reprovado
	Reprovado	Ao ser escolhido a opção Reprovado na análise (4) 
2	Externo		Projeto reprovado
	Reprovado	Ao ser escolhido a opção Reprovado na análise (4)

Especificações	Redação do e-mail da análise (4) Caso Reprovado
Título do E-mail	Atividade [Número da Atividade] | Resultado da análise do projeto 
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que o projeto para compartilhamento de infraestrutura para [NOME DO CLIENTE] foi reprovado conforme resultado da análise e resoluções vigentes.

Entenda abaixo qual foi o motivo da reprova:
[TEXTO DO PARECER]
Necessário entrar em contato com o seu responsável técnico para que haja a regularização da(s) pendência(s) apontada(s), a fim de seguirem com uma nova análise.

Permanecemos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].   

Fonte	Calibri; 12px; RGB 0-0-0
•	Caso Levantamento em Campo: seguiremos para a etapa 9.0 Envio Para Levantamento em Campo e atualizaremos o STATUS conforme detalhado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Enviado para análise em campo
	Em análise	Ao ser escolhido a opção Levantamento em Campo na análise (4) 
2	Externo		Enviado para análise em campo
	Em análise	Ao ser escolhido a opção Levantamento em Campo na análise (4)
Deve ser exibido um campo para que o analista possa detalhar a necessidade de levantamento em campo:
“Detalhe do Levantamento” (campo texto com 400 caracteres).

•	Caso Necessidade de Obras na Rede: seguiremos para a etapa 10.0 Solicitação de Orçamento, atualizaremos o STATUS, e enviaremos um e-mail ao Cliente e Responsável Técnico conforme detalhado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Projeto aguardando solicitação de orçamento de obra 	Aguardando 	Ao ser escolhido a opção Necessidade de Obra na Rede na análise (4) 
2	Externo		Projeto aguardando solicitação de orçamento de obra 	Aguardando 	Ao ser escolhido a opção Necessidade de Obra na Rede na análise (4)

Especificações	Redação do e-mail da análise (4) Caso Necessidade de obras na rede
Título do E-mail	Atividade [Número da Atividade] | Resultado da análise do projeto 
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que está aprovada a análise prévia de projeto compartilhamento de infraestrutura em nome de [NOME DO CLIENTE]. Entretanto é necessário obras na infraestrutura de distribuição.

Para dar continuidade no projeto é necessário entrar em contato com o seu responsável técnico para que seja solicitado o orçamento para adequação da infraestrutura de distribuição.

Permanecemos à disposição para outros esclarecimentos necessários.

Atenciosamente,
[EMPRESA].   

Fonte	Calibri; 12px; RGB 0-0-0
Deve ser exibido um campo para que o analista possa detalhar a necessidade de Obras na Rede, para atendimento da solicitação:
“Detalhe da Obra” (campo texto com 4000 caracteres).

•	Caso Aprovado Sem Obras na Rede, seguiremos para a etapa 11.0 Autorização Para Ocupação e atualizaremos o STATUS conforme detalhado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando Emissão de Autorização	Aguardando Emissão	Ao ser escolhido a opção Aprovado sem obra na Rede na análise (4) 
2	Externo		Aguardando Emissão de Autorização	Aguardando Emissão	Ao ser escolhido a opção Aprovado sem obra na Rede na análise (4)

Deve ser exibido um campo para que o analista possa detalhar o parecer desta análise:
“Parecer” (campo texto com 4000 caracteres).

Deverá ser exibido um formulário ao usuário interno, onde mostrará a quantidade de pontos validados: total postes, novos pontos, pontos desocupação, pontos com ocupação existente, pontos a regularizar.   Deverão ser apresentados os quantitativos cadastrados na criação do projeto. Equipe técnica poderá editar esses quantitativos. Deverá ser apresentado ao cliente valores originais e os alterados. [NECESSITA DEV SAP]: Os valores informados nos campos Quantidade Aprovada No Projeto serão enviados para o SAP para faturamento.
Nº	Nome / Descrição do Campo	Tabela / Coluna no Banco	Quantidade Informada No Projeto	Quantidade Aprovada No Projeto
0	Quantidade de Postes		Sistema deverá trazer as quantidades de postes cadastrados pelo responsável técnico no formulário da criação do projeto.	
1	Total Quantidade de Pontos no Projeto		Mesmo que o 0.	
2	Pontos Novos		Mesmo que o 0.	
3	Pontos a desocupar		Mesmo que o 0.	
4	Pontos já ocupados		Mesmo que o 0.	
5	Pontos a regularizar		Mesmo que o 0.	
6	Total Quantidade de Pontos Faturados		Mesmo que o 0.	

### 9.0 Envio Para Levantamento em Campo

Poderá executar esta etapa: Interno – Distribuidora.
Iremos abrir uma análise Técnica O&M -  Levantamento e Fiscalização sem loop (5) que será preenchida automaticamente através de resultado obtido pelo WebService de Despacho O&M (disparar o WebService junto com a criação da análise). O site irá atualizar o STATUS conforme detalhado abaixo:
Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
5	Técnica O&M -  Levantamento e Fiscalização 	Não há medidas a serem abertas nesta análise.	30 dias contados da análise (4)	Equipe levantamento em campo informa possíveis problemas na rota solicitada pela Ocupante(poste podre, capacidade excedida etc.)	•	Concluído

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Em análise após levantamento em Campo
	Em análise	Após resultado da análise (5) 
2	Externo		Em análise após levantamento em Campo
	Em análise	Após resultado da análise (5)

	Após resultado da Análise (5), voltaremos a etapa 8.0 Análise de Projeto.


### 10.0 Solicitação de Orçamento

Poderá executar esta etapa: Responsável Técnico. 
Caso chegue nesta etapa, o Responsável Técnico poderá selecionar um dos três botões conforme detalhados a seguir:
Cancelar Projeto, Atualizar Documentos do Projeto Para Análise Técnica, Solicitar Orçamento.
•	Caso Cancelar Projeto: encerrará todo o processo do projeto (não incluso o contrato), e iremos alterar o STATUS conforme detalhado abaixo.

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Cancelado	Cancelado	Ao ser escolhida a opção Cancelar Projeto na etapa 10.0. 
2	Externo		Cancelado	Cancelado	Ao ser escolhida a opção Cancelar Projeto na etapa 10.0.
•	Caso Atualizar Documentos do Projeto Para Análise Técnica: o Responsável Técnico deverá realizar a revisão dos dados fornecidos para a criação do projeto, retornando a etapa 3.0 Criação do Projeto. 
•	Caso Solicitar Orçamento: solicitar a pergunta 1. Depois será realizada uma análise Técnica O&M - Análise Projetos (6) conforme detalhado abaixo.
Nº	Nome / Descrição do Campo	Opções
1	Autoriza a distribuidora a entregar junto com o orçamento de conexão, o documento para pagamento dos custos da obra para possibilitar o compartilhamento da infraestrutura?	SIM / NÃO

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
6	Técnica O&M -  Análise Projetos 	Conforme detalhamento abaixo. 	30 dias contados a partir da análise (4)	Analisar parecer técnico sobre a necessidade de obra, e solicitar orçamento a fábrica de projetos. 	•	Sem Obra
•	Obra Responsabilidade Cliente
•	Obra Manutenção
•	Obra Cliente e Manutenção


•	Caso Sem Obra: iremos para a etapa 11.0 Autorização Para Ocupação.
•	Caso Obra Responsabilidade Cliente: seguiremos para a etapa 10.1 Realização do Orçamento, onde será criada uma [NECESSITA DEV SAP]: medida X007 e Nota do tipo Z1. O sistema deverá monitorar a conclusão desta nota, para seguir com a etapa 11.0 Autorização Para Ocupação.
•	Caso Obra Manutenção: [NECESSITA DEV SAP]: uma interface deve criar uma medida [A DEFINIR]: X?? Nota do tipo Z2 para elaborar projeto e orçamento de manutenção na rede. O sistema deverá monitorar a conclusão desta nota, para seguir com a etapa 11.0 Autorização Para Ocupação. 
•	Caso Obra Cliente e Manutenção: seguiremos para a etapa 10.1 Realização do Orçamento, onde será [NECESSITA DEV SAP]: criada uma medida X007 Nota do tipo Z1, e em paralelo, uma medida [A DEFINIR]: X??, interface deve criar uma Nota do tipo Z2 para elaborar projeto e orçamento de manutenção na rede. O sistema deverá monitorar a conclusão de ambas as notas, para seguir com a etapa 11.0 Autorização Para Ocupação. 

### 10.1 Realização do Orçamento
	Iremos criar a Análise Técnica (7) sem loop que será automaticamente encerrada pelo ECC através do fechamento da medida X007.

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
7	Análise Técnica;
	Fechar a X007 com o resultado desta análise.
	25 dias corridos a partir da data inicial de abertura da análise técnica (7), abertura da medida X007; 
	Realizar o orçamento de obras para o compartilhamento	Esta análise será espelho do fechamento da medida X007 no CCS.
 

			
	No ECC durante a realização do orçamento será criada a medida 440 (Gerar ordem de venda) ou 530 (Liberar solicitação sem obra). São essas medidas que fecham a X007.
	Com o retorno do ECC e fechamento da medida X007 na interface XI_RETORNO_R3 iremos realizar o parecer da análise (7) conforme indicado abaixo:

Opções	Texto do Parecer da análise (7)
Com obra	Há necessidade de realização de obras no sistema de distribuição para possibilitar o compartilhamento de infraestrutura.
Sem obra	Não há necessidade de realização de obras no sistema de distribuição para possibilitar o compartilhamento de infraestrutura. 
Pedido Cancelado	Caso no ECC seja cancelado o pedido do cliente, deve migrar o texto do campo “Motivo do Cancelamento”. Necessário abrir novo pedido.

	[NECESSITA DEV SAP]: Hoje no CCS após o fechamento da X007 é automaticamente criada a X070 e X008/X009. Precisamos desvincular esta criação, pois essas medidas serão abertas pelo Site PP na próxima análise (8). Neste momento também devemos desvincular a criação da medida X013 da X011 e a criação da medida X017 da X015. Medidas X013 e X017 serão abertas pelo site. IMPORTANTE: A modernização vai subir aos poucos, a alteração dessa regra não deve impactar o LEGADO. IMPORTANTE: No CCS, Essa alteração deve impactar as notas ZV (site) e não as notas ZE (Atendimento presencial etc.) Fazer com que a interface XI_RETORNO_R3 esteja preparada para receber as medidas X010, X014, X013 e X017.
	
Caso X007 informe que NÃO HÁ NECESSIDADE DE OBRA NA REDE, iremos pular direto para a última etapa do projeto: 11.0 Autorização Para Ocupação

Especificações	Redação do e-mail da análise (7) SEM OBRA na rede
Título do E-mail	Atividade [Número da Atividade] | Emissão do orçamento da obra para compartilhamento de infraestrutura
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que não haverá obra na rede, portanto a próxima etapa será a emissão da autorização para ocupação. 
Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

	Caso X007 informe que HÁ NECESSIDADE DE OBRA NA REDE daremos continuidade a etapa Orçamento: Análise Comercial, entrega de documentos. 

	Transportar e gravar a informação da interface COM OBRA/SEM OBRA para uma TABELA/COLUNA no banco do site e exibir esta informação nos detalhes do projeto. 

Descrição do Campo	Tabela/Coluna no Banco
Com Obra ou Sem Obra	



### 10.2 Orçamento, Aprovação do Orçamento
	
* Caso o projetista responda SIM para a questão: “Autoriza a distribuidora a entregar junto com o orçamento de conexão, o documento para pagamento dos custos da obra para possibilitar o compartilhamento da infraestrutura?” no item 10.0, após com a conclusão do Orçamento de Conexão seguiremos para a próxima etapa 10.3 Orçamento e Emissão de Fatura.
* Caso o projetista responda NÃO para a questão: “Autoriza a distribuidora a entregar junto com o orçamento de conexão, o documento para pagamento dos custos da obra para possibilitar o compartilhamento da infraestrutura ?” no item 10.0, após com a conclusão do Orçamento de Conexão mudaremos o STATUS do site e seguiremos fluxo detalhado abaixo: 
	
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando a Emissão do Orçamento de Conexão 	Aguardando	Regras descritas acima na etapa 10.2. 
2	Interno		Emissão do Orçamento de Conexão 	Em análise	Quando a atividade é atribuída ao analista.
3	Externo		Solicitação de Conexão em Estudos e Elaboração de Orçamento
	Em estudos	Igual ao interno

	Iremos criar a Análise Comercial (9) sem loop para entrega do orçamento de conexão. 
	
Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
9	Análise Comercial	Abrir a X006 com a criação desta análise.
Fechar a X006 com o resultado desta análise.
	5 dias corridos (X006);	Informar o cliente do resultado do orçamento. 	•	Emitir orçamento;

Preencher campo de data informando a validade do orçamento. (Deve ser pré preenchido com 30 dias mas permitir alteração manual)


	Após a aprovação da análise (9) iremos enviar os DOCS anexados no parecer acima ao cliente. Esses DOCS também estarão salvos no projeto. 	
	Neste caso em que a X007 e análise (7) informaram que HÁ NECESSIDADE DE OBRA NA REDE, iremos informar o cliente e o responsável técnico conforme indicado abaixo:
Especificações	Redação do e-mail da análise (9) COM OBRA na rede
Título do E-mail	Atividade [Número da Atividade] | Emissão do orçamento da obra
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que  haverá obra na rede. As condições e o orçamento estão disponíveis no anexo. Necessário entrar em contato com o seu responsável técnico para dar seguimento ao projeto.  

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

	Após emitirmos o Orçamento de Conexão com o fim da análise (9), iremos para a próxima etapa Aprovação Do Orçamento. Mudaremos o STATUS do site conforme indicado abaixo. 
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Orçamento Emitido e Aguardando Aprovação do Cliente  	Concluído	Com a emissão do Orçamento e Documentos no resultado da análise (9).
2	Externo		Orçamento Emitido e Aguardando Aprovação do Cliente  	Concluído	Igual ao interno
	
Também iremos disponibilizar um botão “APROVAR ORÇAMENTO” ou “REPROVAR O ORÇAMENTO”. O projetista também poderá enviar documentos.	Em caso de reprovação do orçamento pelo cliente, o orçamento da obra será cancelado. Nos cenários de cancelamento, o CCS fecharia as medidas, como improcedente, e a nota é finalizada, ZFIM.
Antes de confirmar a reprovação exibir o informativo com as opções CONTINUAR ou CANCELAR a operação de reprovação do orçamento.

Informativo	
A opção pela reprovação do orçamento da obra implica em cancelamento do processo, impossibilitando a continuidade por esse protocolo. Deseja continuar?

Ao confirmar a reprovação, mudaremos o STATUS do site conforme indicado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Orçamento Reprovado pelo solicitante	Cancelado	Ao selecionar REPROVAR O ORÇAMENTO
2	Externo		Orçamento Reprovado pelo solicitante	Cancelado	Igual ao interno

	Iremos informar o cliente e do projeto conforme indicado abaixo:

Especificações	Redação do e-mail Orçamento Reprovado pelo solicitante
Título do E-mail	Atividade [Número da Atividade] | Orçamento da obra reprovado pelo solicitante
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que o orçamento da obra foi reprovado pelo solicitante.
Dessa forma, a solicitação para compartilhamento de infraestrutura foi cancelada, impossibilitando a continuidade por meio dessa atividade.
Para solicitar uma novo de orçamento e dar seguimento ao projeto, necessário entrar em contato com o seu responsável técnico.
Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

Em caso de aprovação do orçamento pelo cliente, mudaremos o STATUS do site conforme indicado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Emissão de Fatura 	Aguardando	Ao selecionar APROVAR O ORÇAMENTO 
2	Interno		Emissão de Fatura 	Em análise	Quando a atividade é atribuída ao analista
2	Externo		Emissão de Fatura 	Em análise	Igual ao interno
	
Seguiremos para próxima etapa com a criação da Análise Comercial (10) sem loop para entrega de documentos como o Termo de Opção, Contrato, Boleto e Outros Documentos por parte da distribuidora. 
	
Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
10	Análise Comercial	[NECESSITA DEV SAP]: Abrir a X00?? com a criação desta análise.
Fechar a X00?? com o resultado desta análise.
	5 dias úteis (X00??);	Entregar a fatura, os documentos necessários para opção de execução do cliente. 	•	Emitir fatura;

	Após a aprovação da análise (10) iremos enviar os DOCS anexados no parecer acima ao cliente. Esses DOCS também estarão salvos no projeto. 	
	Neste caso em que a X007 e análise (7) informaram que HÁ NECESSIDADE DE OBRA NA REDE, iremos informar o cliente e do projeto conforme indicado abaixo:
Especificações	Redação do e-mail da análise (10) COM OBRA na rede
Título do E-mail	Atividade [Número da Atividade] |  Emissão da fatura para a obra de compartilhamento de infraestrutura
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que haverá obra na rede. As condições para execução das obras estão disponíveis no anexo. Necessário entrar em contato com o seu responsável técnico para dar seguimento ao projeto.

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;
	Com a conclusão da análise (10), iremos para a próxima etapa Escolha do cliente, obra pela distribuidora ou por terceiros. Mudaremos o STATUS do site conforme indicado abaixo. Seguiremos para etapa 10.4 Escolha do Cliente, Obra Pela Distribuidora ou Por Terceiros.
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Orçamento Emitido e Aguardando Retorno do Cliente  	Concluído	Com a emissão do Orçamento e Documentos no resultado da análise (10).
2	Externo		Orçamento Emitido e Aguardando Retorno do Cliente  	Concluído	Igual ao interno




### 10.3 Orçamento e Emissão de Fatura

	Após a conclusão do Orçamento ou caso o projetista tenha autorizado a entregar junto com o orçamento da obra e o documento para pagamento dos custos, mudaremos o STATUS do site para: 
	
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Emissão de Fatura 	Aguardando	Quando chegarmos nessa etapa.
2	Interno		Aguardando Emissão de Fatura 	Em análise	Quando a atividade é atribuída ao analista
3	Externo		Solicitação de Orçamento em Análise
	Em análise	Quando chegarmos nessa etapa.

	Iremos criar a Análise Comercial (8) sem loop para entrega de documentos como o Termo de Opção, Boleto e Outros Documentos por parte da distribuidora. 
	Esta Análise Comercial (8) de Emissão de Documentos também pode ser aberta caso medidas X010 ou X014 caiam em nossa interface, indicando necessidade de reorçamento. Iremos detalhar melhor esta funcionalidade ao longo do documento.

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
8	Análise Comercial	Abrir a X006 com a criação desta análise.
Fechar a X006 com o resultado desta análise.
Abrir a medida X070 com o resultado desta análise, inclusive em casos de reorçamento.
CASO haja PFC: Abrir a medida X009 com o resultado desta análise. (Em caso de reorçamento, não precisa, existe medidas próprias) 
CASO não haja PFC: Abrir a medida X008 com o resultado desta análise.  (Em caso de reorçamento, não precisa, existe medidas próprias)
CASO primeiro reorçamento abrimos a X013 com a criação desta análise. O fechamento desta medida é feito pelo CCS.
Caso segundo reorçamento abrimos a X017 com a criação desta análise. O fechamento desta medida é feito pelo CCS.
	5 dias corridos (X006);	Informar o cliente do resultado do orçamento da obra e entregar os documentos necessários para opção de execução do cliente. 	•	Emitir orçamento;

Preencher campo de data informando a validade do orçamento. (Deve ser pré preenchido com 30 dias mas permitir alteração manual)


	Após a aprovação da análise (8) iremos enviar os DOCS anexados no parecer acima ao cliente. Esses DOCS também estarão salvos no projeto. 	
 Caso X007 e análise (7) informe que HÁ NECESSIDADE DE OBRA NA REDE, iremos informar o cliente e do projeto conforme indicado abaixo:
Especificações	Redação do e-mail da análise (8) COM OBRA na rede
Título do E-mail	Atividade [Número da Atividade] | Emissão do orçamento da obra para compartilhamento da infraestrutura
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que  haverá obra na rede. As condições e o orçamento estão disponíveis no anexo. Necessário entrar em contato com o seu responsável técnico para dar seguimento ao projeto.  

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

	Caso X007 e análise (7) informe que NÃO HÁ NECESSIDADE DE OBRA NA REDE, iremos informar o cliente e do projeto conforme indicado abaixo:

Especificações	Redação do e-mail da análise (8) SEM OBRA na rede
Título do E-mail	Atividade [Número da Atividade] | Emissão do orçamento da obra para compartilhamento da infraestrutura
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que não haverá obra na rede, portanto a próxima etapa será a emissão da autorização para ocupação. Necessário entrar em contato com o seu responsável técnico para dar seguimento ao projeto.
Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;
	Após emitirmos o Orçamento com o fim da análise (8), iremos para a próxima etapa 10.4 Escolha do cliente, obra pela distribuidora ou por terceiros. Mudaremos o STATUS do site conforme indicado abaixo. Seguiremos para próxima etapa.
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Orçamento Emitido e Aguardando Retorno do Cliente  	Concluído	Com a emissão do Orçamento e Documentos no resultado da análise (8).
2	Externo		Orçamento Emitido e Aguardando Retorno do Cliente  	Concluído	Igual ao interno

### 10.4 Escolha do Cliente, Obra Pela Distribuidora ou Por Terceiros

	
Em caso de Primeiro Orçamento: 

	Após a emissão do orçamento e entrega dos documentos na análise (8) iremos disponibilizar um botão ENVIAR DOCUMENTOS (botão ficará disponível tanto para o externo quando ao interno, em casos de recebermos por mídia física) para que o projetista possa devolver o Termo de Opção e outros documentos assinados. Após envio dos documentos iremos criar uma Análise Comercial (11) Com Loop conforme abaixo:


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
11	Análise Comercial	Não abrirmos medida na criação desta análise.
	5 dias corridos para analise os documentos.	Verificar se o documento está valido e determinar se a obra será realizada pela distribuidora ou por recursos próprios.  	•	Documentos indeferidos

•	Cliente irá executar a obra 

•	Distribuidora irá executar a obra  

	Também iremos mudar o STATUS do projeto para:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Análise De Documentação 	Aguardando	Após envio dos documentos por parte do cliente e junto a criação da análise (11).
	Interno		Documentos em Análise	Em análise	Quando a atividade é atribuída ao analista
2	Externo		Documentos em Análise	Em análise	Igual ao interno.

	Esta análise (11) é teoricamente criada pelo botão ENVIAR DOCUMENTOS, porém, também poderá ser criada de forma automática pelo sistema conforme a regra descrita abaixo:
	* Caso a medida X009 tenha sido encerrada como procedente no SAP (boleto pago) automaticamente criar a análise (11) e efetuar seu parecer como: Distribuidora irá executar a obra. 
	Caso o resultado da análise (11) seja Documentos Indeferidos, informar cliente e responsável conforme e-mail abaixo:

Especificações	Redação do e-mail da análise (11) Documentos Indeferidos
Título do E-mail	Atividade [Número da Atividade] | Resultado da verificação da opção de execução de obra
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que os documentos foram recebidos e INDEFERIDOS.
Entenda abaixo qual foi o motivo do indeferimento:
[TEXTO DO PARECER]
Necessário entrar em contato com o seu responsável técnico para que haja a regularização da(s) pendência(s) apontada(s), a fim de seguirem com uma nova análise.
Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;
	
Em caso de Reorçamento:
	Como já mencionado acima, iremos preparar a XI_RETORNO_R3 para receber a X010, medida que informa necessidade de reorçamento. Essa medida pode chegar na interface após a emissão do orçamento da análise (8) e anteriormente ao resultado positivo da análise (11), Cliente irá executar a obra ou Distribuidora irá executar a obra. Enquanto estivermos no loop da análise (11), aguardando análise ou Documentos Indeferidos, existe possibilidade de reorçamento. Caso o responsável técnico ENVIE DOCUMENTOS, porém, não haja pagamento da fatura (X009), a análise (11) deverá responder com Documentos Indeferidos. Após resultados positivos da análise (11) iremos desconsiderar medidas de reorçamento. 
	  [NECESSITA DEV SAP]: Caso recebermos a medida X010 iremos habilitar o botão de REORÇAMENTO para o usuário externo. A medida X010 possui prazo de 15 dias, caso este prazo venha a vencer e o reorçamento não seja solicitado o pedido deve ser cancelado, o que fará com que o responsável técnico deva iniciar um novo pedido no site. Mas caso o responsável técnico utilize o botão e solicite o primeiro reorçamento dentro do prazo, iremos fechar a medida X010 como procedente na interface (essa ação faz com que o CCS crie a medida X011) e iremos criar uma análise (8) de Emissão de Orçamento, abrindo a medida X013 na interface. Logo após a emissão do primeiro reorçamento, será criada uma análise (11) de Análise da Escolha do Cliente. A medida X013 possui 35 dias de prazo e iremos aguardar seu fechamento como procedente na interface XI_RETORNO_R3. Ainda assim, após a emissão do primeiro reorçamento, e criação da nova análise (11), estará disponível ao responsável técnico o botão de ENVIO DE DOCUMENTOS, e caso seja utilizado, porém, não haja pagamento da fatura novamente (X013), a análise (11) deverá responder com Documentos indeferidos. Após resultados positivos da análise (11) iremos desconsiderar medidas de segundo reorçamento. 
	Caso o prazo do primeiro reorçamento (X013) venha a vencer (40 dias, tempo extra de garantia por transação bancária), deveremos cancelar o pedido, o que fará com que o responsável técnico deva iniciar um novo pedido no site. 
	Nos cenários de cancelamento, o CCS fecharia as medidas, ex. X017 como improcedente, e a nota é finalizada, ZFIM. 
	Em caso de reorçamento iremos informar o cliente e responsável técnico, e mudar o STATUS do projeto conforme indicado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Solicitação de Reorçamento  	Orçamento Vencido	Caso recebermos a medida X010
2	Interno		Aguardando Reenvio de Documentos	Indeferido	Quando a análise (11) tiver seu resultado como Documentos Indeferidos. 
3	Externo		Orçamento Vencido - Aguardando Solicitação Reorçamento
	Orçamento Vencido	Igual ao interno.
4	Externo		Documentos Indeferidos - Aguardando Reenvio De Orçamento	Indeferido	Igual ao interno.



Especificações	Redação do e-mail da análise (11) Primeiro Reorçamento
Título do E-mail	Atividade [Número da Atividade] | Orçamento vencido
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que o orçamento perdeu a validade. 

Necessário entrar em contato com o seu responsável técnico para solicitar uma atualização do orçamento até [DATA ATUAL + PRAZO DA MEDIDA DE REORÇAMENTO]. Após essa data, a atividade [NÚMERO DA ATIVIDADE] será cancelada.

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;













**Especificações	Redação do e-mail da análise (11) Segundo Reorçamento / Cancelado**
**Título do E-mail	Atividade [Número da Atividade] |  Orçamento vencido**
**Corpo do E-mail	Prezado(a),**

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que o orçamento perdeu a validade e foi cancelado.

Necessário entrar em contato com o seu responsável técnico para solicitar um novo orçamento.

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;
### 10.5 Distribuidora irá executar a obra  

	Com o resultado da análise (11), a Distribuidora irá executar a obra, iremos encerrar a medida X070 como PROCEDENTE e a medida X008 como PROCEDENTE (a medida X009 continuará a ser encerrada pelo CCS). Mudaremos o STATUS do site e iremos informar o cliente e o projetista conforme detalhado abaixo: 

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Execução de Obra Pela Distribuidora  	Em Execução	Quando a análise (11) tiver seu resultado como Distribuidora Irá Executar a Obra.
2	Externo		Documentos Aprovados - Aguardar Execução de Obra	Em Execução	Igual ao interno.

Especificações	Redação do e-mail da análise (11) Distribuidora irá executar a obra
Título do E-mail	Atividade [Número da Atividade] | Resultado da verificação da opção de execução de obra
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que os documentos foram recebidos e VALIDADOS.
Aguardar programação e conclusão da obra. Após a conclusão da obra a próxima etapa será a emissão da autorização para ocupação.
Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

	Seguiremos para próxima etapa. 
### 10.6 Execução de Obra pela Distribuidora

	[NECESSITA DEV SAP]: Fazer a interface XI_RETORNO_R3 estar preparada para receber as medidas X104 ou X105 que indicam paralização de obra. Caso recebermos a abertura de uma dessas medidas (pode ser que aconteça ou não), criaremos uma Análise Iniciado Suspensão De Obra (esse grupo não existe no legado, necessita ser criado) e mudaremos o STATUS do projeto conforme detalhado abaixo:

Parecer automatizado	O prazo de execução de obra a cargo da distribuidora foi suspenso na data [DATA DA ABERTURA DA MEDIDA]. Os motivos de suspensão foram encaminhados por correspondência conforme abaixo: [CAMPO PENDENCIAS PREENCHIDO NO CCS NA ABERTURA DAS MEDIDAS – LINHAS 562 E 563]. [NECESSITA DEV SAP]: Buscar essas informações no CCS.

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
34	Análise Iniciado Suspensão De Obra	Esta análise nasce com o recebimento das medidas X104 ou X105.	Sem prazo.	Informar paralização de obra no projeto. 	Será automático.

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Prazo de Execução de Obra Suspenso	Obra Suspensa	Com a abertura das medidas X104 e X105.
2	Externo		Prazo de Execução de Obra Suspenso	Obra Suspensa	Igual ao interno.

Não permitir prosseguir para a etapa de Autorização Para Ocupação se estivermos nessa etapa de paralização. 
[NECESSITA DEV SAP]: Fazer melhoria no CCS para que não seja possível disparar medidas de finalização de obra enquanto houver medida de paralização aberta.
	**Finalizaremos a análise (34) de forma automática com o fechamento das medidas X104 e X105.**
**Parecer automatizado	Encerrada suspensão de obra na data [DATA DO FECHAMENTO DA MEDIDA]. Daremos continuidade a execução da obra.**

	Após essa etapa aguardaremos a conclusão da obra conforme detalhado abaixo. Voltar ao STATUS Aguardando Execução de Obra Pela Distribuidora.


Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Execução de Obra Pela Distribuidora	Em Execução	Após fechamento das medidas X104 e X105.
2	Externo		Documentos Aprovados - Aguardar Execução de Obra	Em Execução	Igual ao interno.
Aguardaremos retorno do SAP na interface XI_RETORNO_R3 informando que a obra foi concluída (no ECC é a medida 0380, e no CCS é a X096/X097/X098/X099/X100/X101/X102/X103 dependendo do tempo da obra), seguiremos para a etapa 11.0 Autorização Para Ocupação.
### 10.6.1 Execução de Obra de Manutenção pela Distribuidora

Após essa etapa aguardaremos a conclusão da obra conforme detalhado abaixo. Voltar ao STATUS Aguardando Execução de Obra DE Manutenção Pela Distribuidora.

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Execução de Obra de Manutenção Pela Distribuidora	Em Execução	Se na análise (11) for escolhida uma das opções:
•	Obra Manutenção
•	Obra Cliente e Manutenção

2	Externo		Aguardar Execução de Obra de Manutenção	Em Execução	Igual ao interno.
[NECESSITA DEV SAP]: Aguardaremos retorno do SAP na interface XI_RETORNO_R3 informando que a obra foi concluída (no ECC é a medida 0380), seguiremos para a etapa 11.0 Autorização Para Ocupação. 
Pergunta: Haverá medidas no CCS para controlar a nota Z2? 
Resposta: Entendo que sim, quando da necessidade de correção de estrutura de responsabilidade da distribuidora (Exemplo: Poste Podre). Prazo deve estar diretamente atrelado ao prazo da Z1
### 10.7 Cliente irá Executar a Obra 

	Com o resultado da análise (11), Cliente irá executar a obra, iremos encerrar a medida X070 como IMPROCEDENTE, a medida X008 como PROCEDENTE (a medida X009 continuará a ser encerrada pelo CCS) e abrir a medida X072. Mudaremos o STATUS do site conforme detalhado abaixo: 

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Disponibilização do Projeto  	Aguardando	Quando a análise (11) tiver seu resultado como Cliente Irá Executar a Obra.
	Interno		Disponibilização do Projeto	Em análise	Quando a atividade é atribuída ao analista
2	Externo		Aguardando Disponibilização do Projeto 	Em análise	Igual ao interno.
Iremos criar a Análise Técnica (12) para que seja anexado pela distribuidora o Projeto e Outros Documentos.  
Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
12	Análise Técnica
	Abrir a X172 junto com a criação desta análise. 
Fechar a X172 com o resultado desta análise. 	10 dias uteis (X172);	Distribuidora disponibilizará os documentos e informações do projeto no momento do parecer.	•	Disponibilizar os documentos e informações do projeto. 


	Informar cliente e o projetista por e-mail, e alterar o STATUS do projeto conforme indicado abaixo: 
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Projeto disponível - Aguardando os envios de documentos do executor	Projeto disponível	Após disponibilização dos documentos/Projeto na análise (12).
2	Externo		Projeto disponível - Aguardando os envios de documentos do executor	Projeto disponível	Igual ao interno.
 
Especificações	Redação do e-mail da análise (12)
Título do E-mail	Atividade [Número da Atividade] | Disponibilização do(s) projeto(s)
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que o(s) projeto(s) estão disponíveis no anexo. 

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

	[NECESSITA DEV SAP]: Assim como nas Obras Executadas pela Distribuidora há a possibilidade de paralização das obras, neste cenário de Obras Executadas pelo Cliente também poderá ocorrer. Criar as medidas X154 Aguardando Pend. Aut. Terc. – Exec. Obra Cliente e X155 Encerrado Pend. Obra Execução – Exec. Obra Cliente espelhos das medidas X104 e X105.
	Caso recebermos as medidas X154 ou X155 na interface criaremos uma Análise Iniciado Suspensão De Obra (esse grupo não existe no legado, necessita ser criado) e mudaremos o STATUS do projeto conforme detalhado abaixo:

Parecer automatizado	A liberação de início de obra a cargo do cliente foi suspensa na data [DATA DA ABERTURA DA MEDIDA]. Os motivos de suspensão foram encaminhados por correspondência conforme abaixo: [CAMPO PENDENCIAS PREENCHIDO NO CCS NA ABERTURA DAS MEDIDAS – LINHAS 562 E 563]. [NECESSITA DEV SAP]: Buscar essas informações no CCS.



Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
10	Análise Iniciado Suspensão De Obra	Esta análise nasce com o recebimento das medidas X154 ou X155.	Sem prazo.	Informar paralização de obra no projeto. 	Será automático.


Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Prazo de Execução de Obra Suspenso	Obra Suspensa	Com a abertura das medidas X154 e X155.
2	Externo		Prazo de Execução de Obra Suspenso	Obra Suspensa	Igual ao interno.

	[NECESSITA DEV SAP]: No caso de Obras Executadas pela Distribuidora já existe carta estruturada no ECC. Nesse caso Obras Executadas pelo Cliente será preciso estruturar a carta no ECC. Talvez já exista esse requerimento na REN1000.
	Quando for disponibilizado os documentos e informações do projeto na análise (12) automaticamente já será criada a análise (13), neste cenário com a chegada das medidas X154 ou X155 (caso ocorra), devemos desabilitar a opção de aprovar (Liberado execução da obra) da análise (8). 
	Finalizaremos a análise (10) de forma automática com o fechamento das medidas X154 e X155 e voltaremos ao STATUS Aguardando Validação de Empresa Contratada conforme indicado abaixo:

Parecer automatizado	Texto para o cliente:
Prezado, foi encerrado a suspensão de início de execução de obra relacionado ao protocolo [PROTOCOLO]. Necessário entrar em contato com o seu responsável técnico para dar continuidade na atividade para ocorrer a validação da empresa executora e liberação para início de obra.

Texto para o responsável Técnico:

Prezado, foi encerrado a suspensão de início de execução de obra relacionado ao protocolo [PROTOCOLO]. Necessário dar continuidade na atividade solicitando Validação de Empresa Contratada, apresentando documentação pertinente.


Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Validação de Empresa Contratada	Aguardando	Após fechamento das medidas X154 e X155.
2	Externo		Documentos do Executor em Análise	Em análise	Igual ao interno.

### 10.8 Cliente irá Enviar os Documentos da Empresa Contratada  
	
	Esta etapa a partir da 10.8 é o que conhecemos hoje no PP antigo como atividade 47.
	Quando o Responsável Técnico da obra de modificação da rede para atender o compartilhamento solicitar sua entrada nesta atividade, habilitará o botão Enviar Documentos (botão habilitado apenas para o externo) em tela apenas para este projetista em questão. Este botão habilitará uma nova etapa de anexo de documentos, e criará uma Análise Técnica (13) com loop e mudaremos o STATUS do projeto conforme indicado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Validação de Empresa Contratada	Aguardando	Após envio dos documentos por parte do cliente e junto com a criação da análise (13).
	Interno		Documentos do Executor em Análise	Em análise	Quando a atividade é atribuída ao analista
2	Externo		Documentos do Executor em Análise	Em análise	Igual ao interno

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
13	Análise Técnica	Abrir a X073 com a criação desta análise.
Fechar a X073 com o resultado desta análise.
Se houver reprova nesta análise 8, fechamos a medida X073 como improcedente, e abriremos como X074;
	•	30 dias corridos para a primeira análise (X073/X074);
 
•	Caso na primeira análise a distribuidora tenha informado tudo que foi necessário, o prazo a partir da segunda análise continua sendo 30 dias. Porém, se a primeira análise for incompleta por parte da distribuidora, o prazo da segunda análise será de apenas 10 dias uteis. Devemos possuir os dois tipos de resultados no parecer.	Validar e autorizar a empresa legalmente habilitada a executar o serviço na rede.
	•	Liberado execução da obra;
(Não pode habilitar este botão se existir medida X154 aberta)

•	Documentos indeferidos com 10 dias.

•	Documentos indeferidos com 30 dias.

	Com a aprovação desta Análise (13) e medida X073/X074 procedente, o CCS irá criar as medidas X075 - Aguardando Execução da Obra pelo Cliente e X077 - Aguardando Solic.  Inspeção pelo Cliente, e avisar o cliente e projetista por e-mail que está liberado o início das obras.
	De acordo com o resultado, iremos mudar o STATUS do projeto e informar o cliente e o projetista por e-mail da conclusão desta análise conforme indicado abaixo.	
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Liberado Para Execução - Solicitar Análise de Comitê para Desligamento Programado
	Liberado	Com a aprovação da análise (13). Resultado Liberado execução da obra.
2	Interno		Documentos indeferidos - Aguardando Reenvio de Documentos	Indeferido	Com a reprovação da análise (13). Resultado Documentos Indeferidos. 
3	Externo		Liberado Para Execução - Solicitar Análise de Comitê para Desligamento Programado
	Liberado	Igual ao interno.
4	Externo		Documentos Indeferidos - Aguardando Reenvio de Documentos	Indeferido	Igual ao interno.
 
Especificações	Redação do e-mail da análise (13)
Título do E-mail	Atividade [Número da Atividade] | Resultado da validação de documentos da empresa contratada 
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que os documentos foram recebidos e [VALIDADOS/INDEFERIDOS].

(EM CASO DE APROVAÇÃO):

Necessário entrar em contato com a sua empresa contratada para seguir com a execução da obra. 

(EM CASO DE REPROVAÇÃO):

Entenda abaixo qual foi o motivo do indeferimento:
[TEXTO DO PARECER]
Necessário entrar em contato com o seu responsável técnico para que haja a regularização da(s) pendência(s) apontada(s), a fim de seguirem com uma nova análise.

(AMBOS):

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

	Seguiremos para próxima etapa. 

### 10.8.1 Solicitar Dados do Comitê 

	Iremos habilitar o botão Solicitar Análise do Comitê de Obras (informativo: para desligamento programado), que habilitará uma nova etapa de anexo de documentos para que seja informada a necessidade de desligamento de energia e então será criada uma Análise Técnica (14) com loop e mudar O STATUS do projeto conforme indicado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Análise do Comitê
	Aguardando	Junto com a criação da análise (14) logo após o projetista Solicitado Comitê. 
2	Interno		Aguardando Análise do Comitê
	Em análise	Quando a atividade é atribuída ao analista
3	Externo		Aguardando Análise do Comitê
	Em análise	Igual ao interno.
 
Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
14	Análise Técnica
Criar um grupo chamado Análise de Técnica Comitê (acredito que esteja escrito na 60, verificar)	[NECESSITA DEV SAP]: Criar uma medida nova para esta etapa no CCS : X180 - Análise Técnica do Desligamento Programado

	30 dias corridos;
	Disponibilizar dados do comitê.	•	Disponibilizar Dados do Comitê. 
•	Documentos Indeferidos.
          	Na resposta desta Análise (14) será informada a data/horário e link de acesso ao comitê pela equipe técnica.	
	Informar o cliente e o projetista por e-mail e alterar o STATUS do projeto conforme indicado abaixo: 
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Conclusão da Obra e Solicitação de Comissionamento 	Em Execução	Com a aprovação da análise (14). Resultado Disponibilizar Dados do Comitê.
2	Interno		Documentos Indeferidos - Aguardando Reenvio de Documentos
	Indeferido	Com a reprova da análise (14). Resultado Documentos Indeferidos. 
3	Externo		Aguardando Conclusão da Obra e Solicitação de Comissionamento	Em Execução	Igual ao interno
4	Externo		Documentos Indeferidos - Aguardando Reenvio de Documentos
	Indeferido	Igual ao interno



Especificações	Redação do e-mail da análise (14)
Título do E-mail	Atividade [Número da Atividade] | Resultado da análise de desligamento programado
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que os documentos foram recebidos e [VALIDADOS/INDEFERIDOS].

(EM CASO DE APROVAÇÃO):

[TEXTO DO PARECER]
Necessário entrar em contato com a empresa executora para dar seguimento a Programação de Desligamento.

(EM CASO DE REPROVAÇÃO):

Entenda abaixo qual foi o motivo do indeferimento:
[TEXTO DO PARECER]
Necessário entrar em contato com a sua empresa contratada para que haja a regularização da(s) pendência(s) apontada(s), a fim de seguirem com uma nova análise.

(AMBOS):

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].

FONTE	Calibri; 12px; RGB 0-0-0;
Com a aprovação desta Análise (14) será disparado o STATUS “Aguardando Comissionamento” (verificar se existe no PP antigo). Alteramos direto o STATUS pois as etapas necessárias pós comitê descritas nesta etapa do diagrama são realizadas em outras aplicações, ex.: Solicitar desligamento de energia.
Seguiremos para próxima etapa 10.9.
### 10.9 Comissionamento da Obra 

	Habilitar o botão Solicitar Comissionamento (obra finalizada). O botão habilitará uma nova etapa de anexo de documentos para que seja informado os documentos relacionados ao comissionamento, será criada uma Análise de Comissionamento (15) com loop: 

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
15	Análise de Comissionamento 	Abrir X089;
Se houver reprova desta análise 16, fecha a X089 como improcedente, e abriremos como X093 (10 dias);
Se houver reprova desta análise 16, fecha a X089 como improcedente, e abriremos como X094 (30 dias);

	•	30 dias corridos para a primeira análise; 
•	Caso na primeira análise a distribuidora tenha informado tudo que foi necessário, o prazo a partir da segunda análise continua sendo 30 dias. Porém, se a primeira análise for incompleta por parte da distribuidora, o prazo da segunda análise será de apenas 10 dias uteis. Devemos possuir os dois tipos de resultados no parecer.	Realizar a análise dos documentos para o comissionamento da obra. Realizar o comissionamento da obra executada pelo terceiro em campo.	•	Comissionamento aprovado;
•	Comissionamento reprovado com 10 dias;
•	Comissionamento reprovado com 30 dias;


	
Ao criar a análise (15) iremos popular o WebService de Gerenciamento de Obras e Manutenção que está sendo desenvolvido pela ATOS. A análise (15) terá seu parecer automatizado com o resultado vindo do WebService. 
	CASO o WebService devolva com reprovação, habilitará o botão Solicitar Comissionamento, possibilitando reabrir a análise (15). 	
	Com a aprovação da Análise (15) sobre o comissionamento vindo do WebService de Gerenciamento de Obras e Manutenção, fechamos a medida X089/X093/X094 para que seja possível reembolsar o valor da obra que o cliente executou e incorporar o que foi executado no ativo. Mudar o STATUS e informar o cliente e o projetista por e-mail conforme indicado abaixo.

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Comissionamento da obra aprovado 	Aprovado	Com a aprovação da análise (15).
2	Interno		Comissionamento da obra reprovado - Aguardando Solicitar Comissionamento	Reprovado	Com a reprovação da análise (15).
3	Externo		Comissionamento da obra aprovado 	Aprovado	Igual ao interno.
4	Externo		Comissionamento da obra reprovado - Aguardando Solicitar Comissionamento	Reprovado	Igual ao interno.

Especificações	Redação do e-mail da análise (15)
Título do E-mail	Atividade [Número da Atividade] | Resultado do comissionamento das obras 
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que a etapa de comissionamento foi [APROVADA/REPROVADA].

(EM CASO DE APROVAÇÃO):

Portanto as próximas etapas serão: emissão da autorização para ocupação; Incorporação de ativos conforme resolução vigente.

(EM CASO DE REPROVAÇÃO):

Entenda abaixo qual foi o motivo da reprova:
[TEXTO DO PARECER]
Necessário entrar em contato com a sua empresa contratada para que haja a regularização da(s) pendência(s) apontada(s), a fim de seguirem com uma nova análise de Comissionamento.

(AMBOS):

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

	Neste momento deveria ser disparada a medida 0510 no ECC, porém, como não temos comunicação seguirá de forma manual pelo usuário (conforme já ocorre hoje). 
	Seguiremos para a etapa 11.0 Autorização Para Ocupação, em paralelo com a etapa 10.9.1 Incorporação de Ativos. 
### 10.9.1 Incorporação de Ativos e Restituição

	Após a conclusão do Comissionamento da Obra em campo e em paralelo com a Autorização para Ocupação, será criada análise técnica (16). 
Mudaremos o status do site para:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando incorporação de redes 	Aguardando	Após a conclusão do Comissionamento da Obra em campo
2	Interno		Incorporação de redes em análise	Em análise	Quando a atividade for atribuída ao analista
3	Externo		Incorporação de redes em análise	Em análise	Igual ao interno


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
16	Análise Técnica	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	30 dias contados a partir da conclusão da análise (15).	Elaborar o contrato de incorporação de redes e encaminhar para assinatura do cliente

Avaliar a restituição ao cliente	•	Encaminhar para assinatura do cliente
•	Não é necessário incorporação

Caso Não seja necessário incorporação para análise (16), será criada a análise (17) para análise Cadastro GISD.
Caso Encaminhar para assinatura do cliente na análise (16), mudaremos o STATUS do projeto conforme indicado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando assinatura do contrato de incorporação de redes pelo cliente	Aguardando	Com a aprovação da análise (16).
2	Externo		Aguardando assinatura do contrato de incorporação de redes pelo cliente	Aguardando	Igual ao interno


Especificações	Redação do e-mail da análise (16)
Título do E-mail	Atividade [Número da Atividade] | Contrato para incorporação 
Corpo do E-mail	Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que o contrato de incorporação está disponível no anexo para assinatura. 

Após a assinatura do contrato, necessário entrar em contato com o seu responsável técnico para o envio do documento através no site de projetos.

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,

[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

Além disso, deve-se habilitar ao projetista um botão Enviar Contrato. Após anexar o contrato, criará a análise (18) com loop e mudaremos o STATUS do projeto conforme indicado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando Validação do Contrato de Incorporação	Aguardando	Após envio dos documentos por parte do cliente e junto com a criação da análise (18).
2	Interno		Contrato de Incorporação em análise	Em análise	Quando a atividade é atribuída ao analista
3	Externo		Contrato de Incorporação em análise	Em análise	Igual ao interno

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
18	Análise Técnica	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	30 dias contados a partir da conclusão da análise (15).	Validar o contrato de incorporação de redes assinado pelo cliente

Avaliar a restituição ao cliente	Aprovado;
Reprovado;
	
	De acordo com o resultado, iremos mudar o STATUS do projeto e informar o cliente e o projetista por e-mail da conclusão desta análise conforme indicado abaixo.
	
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Contrato de Incorporação aprovado	Aprovado	Com a aprovação da análise (18).
2	Interno		Aguardando revisão do contrato de Incorporação pelo cliente	Em revisão	Com a reprovação da análise (18).
3	Externo		Contrato de Incorporação aprovado	Aprovado	Igual ao interno
4	Externo		Aguardando revisão do contrato de Incorporação pelo cliente	Em revisão	Igual ao interno
 

Especificações	Redação do e-mail da análise (18)
Título do E-mail	Atividade [Número da Atividade] | Resultado da validação do contrato de incorporação
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que os documentos foram recebidos e [VALIDADOS/INDEFERIDOS].

(EM CASO DE REPROVAÇÃO):

Entenda abaixo qual foi o motivo do indeferimento:
[TEXTO DO PARECER]
Necessário entrar em contato com a sua empresa contratada para que haja a regularização da(s) pendência(s) apontada(s), a fim de seguirem com uma nova análise.

(AMBOS):

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].

FONTE	Calibri; 12px; RGB 0-0-0;

	Em caso de reprova (18) deve-se habilitar ao projetista um botão Enviar Contrato. Após anexar o contrato, criará a análise (18) com loop.
	Em caso de aprovação (18), criará a análise (17) com loop e mudaremos o STATUS do projeto conforme indicado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando cadastro de rede no GISD	Aguardando	Com a aprovação da análise (18).
2	Interno		Cadastro de rede no GISD em análise	Em análise	Quando a atividade é atribuída ao analista


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
17	Análise Cadastro GISD	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	30 dias corridos.	Atualizar cadastro de no GISD	Concluído;


### 11.0 Autorização Para Ocupação

Poderá executar esta etapa: Interno – Distribuidora.
A etapa de Autorização Para Ocupação é habilitada nas seguintes condições:
•	Caso Sem Obra, definidas nas análises (7, 11 ou 12).
•	Caso Obra Responsabilidade Cliente, após a conclusão da obra da nota Z1, ou seja, após retorno do SAP na interface XI_RETORNO_R3 informando que a obra foi concluída (no ECC é a medida 0390/0510, e no CCS é a X096/X097/X098/X099/X100/X101/X102/X103.
•	Caso Obra Manutenção, após a conclusão da obra da nota Z2, ou seja, após retorno do SAP na interface XI_RETORNO_R3 informando que a obra foi concluída (no ECC é a medida 0380. [A DEFINIR]: se haverá medidas no CCS.
•	Caso Obra Cliente e Manutenção após a conclusão da obra da nota Z1 e Z2, ou seja, após retorno do SAP na interface XI_RETORNO_R3 informando que as obras foram concluídas (no ECC é a medida 0380 , e no CCS é a X096/X097/X098/X099/X100/X101/X102/X103). 
Ao chegar nesta etapa, será criada uma Análise Técnica (19), onde o interno deverá adicionar em seu resultado/parecer, a data de validade da carta de autorização conforme detalhado abaixo:

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
19	Análise Técnica 	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	[A DEFINIR]: 30 dias contados a partir da abertura da análise (4), com resultado Aprovado sem obras na rede.
	Emitir carta de autorização para ocupação / desocupação	•	Autorizado Ocupação / Desocupação
(Preencher campo de data informando a validade da autorização. (Deve ser pré preenchido com 6 meses, mas permitir alteração manual)).

Flag: Necessário avaliação de engenheiro.

Caso na Análise (19) seja selecionada a opção Necessário avaliação de engenheiro, iremos criar uma Análise de Engenheiro (33) para dar continuidade na Análise (19), ou seja, as medidas que seriam encerradas com o resultado da Análise (19), só serão encerradas com o resultado da Análise (33). Assim como já acontece hoje, de o técnico informar a quantidade de pontos do projeto (novos, excluídos, alterados, já existentes) e a informação vai para o SAP ECC, o Engenheiro deverá fazer o mesmo na Análise (33), porém, sem sobrescrever as informações do Técnico, iremos salvar os dois.
Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
33	Análise de Engenheiro	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida X?? e fechar com a conclusão desta análise	[A DEFINIR]: 30 dias contados a partir da abertura da análise (4), com resultado Aprovado sem obras na rede.
	Emitir carta de autorização para ocupação / desocupação	•	[A DEFINIR]: Autorizado Ocupação / Desocupação
(Preencher campo de data informando a validade da autorização. (Deve ser pré preenchido com 6 meses, mas permitir alteração manual)).

Flag: Necessário avaliação de engenheiro.

Com o resultado da Análise (19), também será alterado o STATUS no site, e enviado um e-mail ao cliente / responsável técnico, conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando vistoria da ocupação / desocupação	Aguardando vistoria	Após resultado da análise (19) 
2	Externo		Aguardando vistoria da ocupação / desocupação	Aguardando vistoria	Após resultado da análise (19)


Especificações	Redação do e-mail da análise (19)
Título do E-mail	Atividade [Número da Atividade] | Resultado do comissionamento das obras 
Corpo do E-mail	Inserir a carta de autorização como anexo 

Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que está aprovada a análise prévia de projeto compartilhamento de infraestrutura em nome de [NOME DO CLIENTE].

Segue anexo documento de AUTORIZAÇAO PARA  COMPARTILHAMENTO DE INFRAESTRUTURA para instalação da rede do projeto em campo.

Alertamos para os seguintes procedimentos:
•	Esta AUTORIZAÇAO PARA COMPARTILHAMENTO DE INFRAESTRUTURA tem prazo de validade até [VALIDADE DA AUTORIZAÇÃO].
•	A AUTORIZAÇÃO PARA COMPARTILHAMENTO DE INFRAESTRUTURA é de porte obrigatório das equipes que estarão executando a obra em campo, bem como o projeto impresso registrado no site e que devem ser apresentados quando qualquer funcionário identificado da Distribuidora solicitar.
•	Após conclusão da rede em campo é necessário que o responsável técnico do projeto solicite que a inspeção da Distribuidora para conclusão do projeto, em até 5 dias úteis após a conclusão das atividades em campo.

•	ATENÇÃO: Após o término do prazo de validade da  acima indicado, a AUTORIZAÇAO PARA COMPARTILHAMENTO DE INFRAESTRUTURA estará automaticamente REVOGADA, devendo a OCUPANTE apresentar novamente o PROJETO TÉCNICO, nos termos do Contrato de Compartilhamento vigente com a CPFL.

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;


	Ainda nesta etapa, em paralelo com a autorização, ocorrerá o faturamento por meio de uma Análise Comercial – Faturamento (20) conforme detalhado abaixo:


Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando análise faturamento	Aguardando	Ao criar a análise (20) 
2	Interno		Faturamento em análise	Em análise	Quando atividade é atribuída ao analista
3	Externo		Faturamento em análise	Em análise	Ao criar a análise (20)


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
20	Análise Comercial - Faturamento	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	[A DEFINIR]:	Emissão do faturamento da carta de autorização	•	Faturamento Concluído

Ao ser concluída a Análise 20, será alterado o STATUS no site:


Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Faturamento Concluído	Concluído	Após resultado da análise (20) 
2	Externo		Faturamento Concluído	Concluído	Após resultado da análise (20)

	Após emitida a autorização, seguir para etapa 12.0 Cadastro Técnico, que seguirá em paralelo com a etapa 13.0 Vistoria.
Caso a autorização esteja próxima a vencer o prazo de validade, deverá ser enviado automaticamente um e-mail ao cliente / responsável técnico conforme detalhado abaixo e seguiremos para a etapa 14.0 Vistoria Autorização Vencida. O prazo de vencimento será salvo no banco do PP Vencimento Autorização Para Ocupação, e inicialmente será de 6 meses.
 
Especificações	Redação do e-mail da análise (20)
Título do E-mail	Atividade [Número da Atividade] | UC [UC] | Resultado do comissionamento das obras 
Corpo do E-mail	Prezado (nome responsável e cliente).

A validade da AUTORIZAÇAO PARA COMPARTILHAMENTO DE INFRAESTRUTURA do projeto (título e número da atividade) está próxima de expirar.

A AUTORIZAÇAO PARA COMPARTILHAMENTO DE INFRAESTRUTURA perderá sua validade daqui a trinta dias corridos, considerando a data de envio desta notificação.

Alertamos para os seguintes procedimentos:
* - AUTORIZAÇÃO PARA COMPARTILHAMENTO DE INFRAESTRUTURA é de porte obrigatório das equipes que estarão executando a obra em campo, bem como o projeto impresso registrado no site e que devem ser apresentados quando qualquer funcionário identificado da Distribuidora solicitar.
* - Após conclusão da rede em campo é necessário que o responsável técnico do projeto solicite que a inspeção da Distribuidora para conclusão do projeto, em até 5 dias úteis após a conclusão das atividades em campo.

ATENÇÃO: Após o término do prazo de validade da  acima indicado, a AUTORIZAÇAO PARA COMPARTILHAMENTO DE INFRAESTRUTURA estará automaticamente REVOGADA, devendo a OCUPANTE apresentar novamente o PROJETO TÉCNICO, nos termos do Contrato de Compartilhamento vigente com a CPFL.

Atenciosamente (Distribuidora do Grupo)
FONTE	Calibri; 12px; RGB 0-0-0;

### 12.0 Cadastro Técnico

Poderá executar esta etapa: Interno – Distribuidora.

	Ao chegar nesta etapa, será aberta automaticamente uma Análise Técnica O&M - Análise Projetos (21) conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando cadastro da ocupação no GISD	Aguardando	Com a criação da análise (21).
2	Interno		Cadastro da ocupação no GISD em análise	Em análise	Quando a atividade é atribuída ao analista


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
21	Técnica O&M - Análise Projetos	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	[A DEFINIR]:	Realizar  cadastro / retirar cadastro no GISD	•	Concluído 

Ao ser concluída a Análise 21, será alterado o STATUS no site:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Cadastro da ocupação no GISD concluído	Concluído	Após resultado da análise (21) 

### 13.0 Vistoria da Ocupação

Poderá executar esta etapa: Responsável Técnico. 
	Nesta etapa, o cliente/responsável técnico deverá preencher os dados, e anexar arquivos conforme indicados nas tabelas abaixo:
Nº	Nome/Descrição do Campo	Tipo de Preenchimento	Tabela/Coluna no Banco
1	Nome Executor	Manual (campo texto)	
2	E-mail Executor	Manual (campo texto)	
3	Telefone/Celular Executor	Manual (campo numérico)	

Nº	Documentos Técnicos	Nome / Data / Hora dos Anexos	Situação 
	Parecer (máx. 400 caracteres)
1	ART de execução	Nesta coluna deverá mostrar o Nome / Data / Hora da inserção dos Anexos.  	Aprovado / Reprovado	Campo de texto ao interno.
2	CREA/CONFEA/CFT	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 
3	Projeto executado em campo (dwg, esforço)	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 
4	Foto plaqueta identificação instalada em campo no projeto	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 
5	Outros (opcional)	Mesma regra do 1.	Aprovado / Reprovado	Mesma regra do 1. 
Todos os anexos deverão ser obrigatórios, exceto o anexo "Outros". Documentos que foram apresentados anteriormente deverão ser mantidos. Os novos documentos deverão ter nova versão no nome (Ex.: v2, v3).
	Após preenchimento de dados e anexos, apresentar um botão Solicitar Vistoria. Após solicitada a vistoria, iremos abrir uma análise Interface OFS O&M (22) com loop que será preenchida automaticamente através de resultado obtido pelo WebService de Despacho O&M (disparar o WebService junto com a criação da análise). O site irá atualizar o STATUS conforme detalhado abaixo:

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
22	Técnica O&M -  Levantamento e Fiscalização 
(Interface OFS O&M )	Abrir medida X024 com a criação desta análise. Fechar medida com o resultado.	[A DEFINIR]:	Realizar a vistoria da ocupação / desocupação	•	Vistoria Aprovada
•	Vistoria Reprovada


Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Vistoria da ocupação em análise	Em análise	Junto com a criação da análise (22) 
2	Externo		Vistoria da ocupação em análise	Em análise	Junto com a criação da análise (22)

•	Caso Vistoria Aprovada, enviaremos um e-mail ao cliente/responsável técnico, e encerraremos o projeto no site. 

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Projeto concluído	Encerrado	Caso Vistoria Aprovada
2	Externo		Projeto concluído	Encerrado	Caso Vistoria Aprovada

•	Caso Vistoria Reprovada, enviaremos um e-mail ao cliente/responsável técnico, e iremos disponibilizar ao Responsável Técnico um botão Solicitar Nova Vistoria, fazendo com que retorne ao início desta etapa 13.0 Vistoria da Ocupação.

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Vistoria Reprovada – Aguardando solicitação de nova vistoria	Reprovado	Caso Vistoria Reprovada
2	Externo		Vistoria Reprovada – Aguardando solicitação de nova vistoria	Reprovado	Caso Vistoria Reprovada


**Após a segunda reprova, devemos realizar uma análise comercial, seguindo para a etapa 15.0 Ação Administrativa.**

Especificações	Redação do e-mail da análise (22)
Título do E-mail	Atividade [Número da Atividade] | Resultado da Vistoria do Projeto de Compartilhamento de Infraestrutura 
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que a etapa de vistoria foi [APROVADA/REPROVADA].

(EM CASO DE APROVAÇÃO):

Portanto, a partir deste momento informamos que o projeto está concluído. 

(EM CASO DE REPROVAÇÃO):

Entenda abaixo qual foi o motivo da reprova:
[TEXTO DO PARECER]
Necessário entrar em contato com a sua empresa contratada para que haja a regularização da(s) pendência(s) apontada(s), a fim de seguirem com uma nova análise de Vistoria.

(AMBOS):

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   



### 14.0 Vistoria Autorização Vencida

Poderá executar esta etapa: Interno – Distribuidora.

	Ao chegar nesta etapa, iremos abrir automaticamente uma Análise Técnica O&M – Levantamento e Fiscalização (23)  com loop que será preenchida automaticamente através de resultado obtido pelo WebService de Despacho O&M (disparar o WebService junto com a criação da análise), conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Vistoria da ocupação em análise	Em análise	Junto com a criação da análise (23) 
2	Externo		Vistoria da ocupação em análise	Em análise	Junto com a criação da análise (23) 



Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
23	Técnica O&M - Levantamento e Fiscalização	Abrir medida X024 com a criação desta análise. Fechar medida com o resultado.	[A DEFINIR]:	Realizar a vistoria da ocupação / desocupação	•	Projeto Vencido SEM Ocupação
•	Projeto Vencido COM Ocupação 

•	Caso Projeto Vencido SEM Ocupação, seguiremos para a etapa 15.0 Cancelar Autorização e em paralelo, a etapa 12.0 Cadastro Técnico, para realizar a retirada do cadastro no GISD.
•	Caso Projeto Vencido COM Ocupação, seguiremos para a etapa 16.0 Ação Administrativa.

### 15.0 Cancelar Autorização

Poderá executar esta etapa: Interno – Distribuidora.
Caso chegue nesta etapa, será criada uma Análise Técnica (24), onde será feito o cancelamento do projeto conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando cancelamento da autorização	Aguardando	Com a criação da análise (24).
2	Interno		Cancelamento da autorização em análise	Em análise	Quando a atividade é atribuída ao analista
3	Externo		Cancelamento da autorização em análise	Em análise	Com a criação da análise (24).


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
24	Análise Técnica 	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	[A DEFINIR]:	Cancelar autorização para ocupação / desocupação	•	Concluído

Ainda nesta etapa, em paralelo com a autorização, ocorrerá o faturamento por meio de uma Análise Comercial – Faturamento (25) conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regras
1	Interno		Aguardando cancelamento do faturamento	Aguardando	Com a criação da análise (25).
2	Interno		Cancelamento do faturamento em análise	Em análise	Quando a atividade é atribuída ao analista


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
25	Análise Comercial - Faturamento	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	[A DEFINIR]:	Retirada automática dos pontos do projeto do faturamento [NECESSITA DEV SAP]: (interface com SAP)	•	Concluído

Com o resultado das Análises (24) e (25), também será alterado o STATUS no site e enviado um e-mail ao cliente / responsável técnico, conforme detalhado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Projeto Cancelado	Cancelado	Após resultado das análises (24) e (25)
2	Externo		Projeto Cancelado	Cancelado	Após resultado das análises (24) e (25)


Especificações	Redação do e-mail das análises (24) e (25)
Título do E-mail	Atividade [Número da Atividade] | Autorização vencida 
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que a AUTORIZAÇAO PARA COMPARTILHAMENTO DE INFRAESTRUTURA foi REVOGADA, devendo a OCUPANTE apresentar novamente o PROJETO TÉCNICO, nos termos do Contrato de Compartilhamento vigente com a CPFL.

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

	Neste momento, encerramos o projeto no site.


### 16.0 Ação Administrativa

Poderá executar esta etapa: Interno – Distribuidora.
Ao chegar nesta etapa, será aberta uma Análise Comercial (26) conforme detalhado abaixo:

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
26	Análise Comercial	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	[A DEFINIR]:	Realizar  ação administrativa	•	Efetuar Corte
•	Solicitar Vistoria
•	Multas e Penalidades 


•	Caso Efetuar Corte, seguiremos para a etapa 17.0 Gerar Nota de Corte e alteraremos o STATUS no site conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando corte e cancelamento da autorização para ocupação	Aguardando 	Ao ser escolhida a opção Efetuar Corte na análise (26) 
2	Interno		Corte e cancelamento da autorização para ocupação em análise	Aguardando 	Quando a atividade for atribuída ao analista
2	Externo		Corte e cancelamento da autorização para ocupação em análise	Em análise	Ao ser escolhida a opção Efetuar Corte na análise (26)

•	Caso Solicitar Vistoria, seguiremos para a etapa 13.0 Vistoria da Ocupação, para que o Representante Técnico realize o pedido de Vistoria. Alteraremos o STATUS no site e enviaremos um e-mail ao cliente / responsável técnico, conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando vistoria da ocupação	Aguardando Vistoria	Ao ser escolhida a opção Solicitar Vistoria na análise (26) 
	Interno		Vistoria da ocupação em análise	Em análise	Quando a atividade for atribuída ao analista
2	Externo		Vistoria da ocupação em análise	Em análise	Ao ser escolhida a opção Solicitar Vistoria na análise (26) 

Especificações	Redação do e-mail da análise (26) 
Título do E-mail	Atividade [Número da Atividade] |  Autorização Vencida – Solicitar Vistoria 
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que a AUTORIZAÇAO PARA COMPARTILHAMENTO DE INFRAESTRUTURA está VENCIDA, devendo a OCUPANTE solicitar a VISTORIA em até 5 dias corridos após o recebimento desse comunicado.
Esta solicitação deve ser realizada no site de Projetos para que a Distribuidora vá a campo comprovar que a rede da OCUPANTE foi instalada de acordo com o PROJETO TÉCNICO e que não há irregularidade(s) na(s) ocupação(ões).

Colocamo-nos à disposição para outros esclarecimentos necessários.

Atenciosamente,

[EMPRESA].
FONTE	Calibri; 12px; RGB 0-0-0;

•	Caso Multas e Penalidades, deveremos habilitar ao usuário interno um campo de preenchimento obrigatório DATA DA NOTIFICAÇÃO e encerraremos o projeto no site, e iremos alterar o STATUS, e enviaremos um e-mail ao cliente / responsável técnico, conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Concluído	Concluído	Ao ser escolhida a opção Multas e Penalidades na análise (26) 
2	Externo		Concluído	Concluído	Ao ser escolhida a opção Multas e Penalidades na análise (26) 

Especificações	Redação do e-mail das análises (26)
Título do E-mail	Atividade [Número da Atividade] | [A DEFINIR]: Aplicação de Penalidades Contratuais 
Corpo do E-mail	Prezado(a),
Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], constatamos que os ATIVOS da OCUPANTE estão em desacordo com o PROJETO TÉCNICO aprovado pela DISTRIBUIDORA, conforme comunicado em notificação enviada no dia [DATA DA NOTIFICAÇÃO]. 
Assim, diante da ocorrência de fato gerador elencado no CONTRATO DE COMPARTILHAMENTO DE INFRAESTRUTURA DE REDE, fica-lhe aplicada multa conforme previsão contratual. 
Ressalvamos que em nenhuma hipótese a aplicação da multa e/ou penalidade pela DISTRIBUIDORA eximirá à OCUPANTE da regularização necessária. 
Com os protestos de elevada consideração, colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].
FONTE	Calibri; 12px; RGB 0-0-0;

### 17.0 Gerar Nota de Corte

Nesta etapa, será criada uma Análise Técnica O&M - Análise Projetos (27) detalhada abaixo:

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
27	Técnica O&M - Análise Projetos	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	[A DEFINIR]:	Analisar Nota de Corte	•	Gerar Solicitação da Autorização do Corte
•	Cancelar Projeto 

•	Caso Gerar Solicitação da Autorização do Corte, seguiremos para a etapa 17.1 Gerar Pedido Autorização de Corte (será obrigatório inserção de anexo antes de prosseguir para 17.1), e iremos alterar o STATUS no site, conforme detalhado abaixo:
•	Observação: Sistema deve permitir configurar e-mail através de variável para envio de alerta de inclusão de análise para a área responsável pela tratativa da “Autorização do corte (17.1)”.
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando autorização para corte	Aguardando 	Ao ser escolhida a opção Gerar Solicitação da Autorização do Corte na análise (27) 
2	Interno		Autorização para corte em análise	Em análise	Quando a atividade for atribuída ao analista
3	Externo		Autorização para corte em análise	Em análise	Ao ser escolhida a opção Gerar Solicitação da Autorização do Corte na análise (27) 

•	Caso Cancelar Projeto, encerraremos o projeto no site, e iremos alterar o STATUS, conforme detalhado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Projeto Cancelado	Cancelado	Ao ser escolhida a opção Cancelar Projeto na análise (27) 
2	Externo		Projeto Cancelado	Cancelado	Ao ser escolhida a opção Cancelar Projeto na análise (27) 
### 17.1 Gerar Pedido Autorização de Corte


	Ao chegarmos nesta etapa, será aberta uma Pedido Autorização Para Corte (28) conforme detalhado abaixo:

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
28	Pedido Autorização Para Corte	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	[A DEFINIR]:	Gerar pedido autorização de Corte	•	Não autorizado corte pela Comissão Conflitos 
•	Autorizado corte pela Comissão Conflitos

•	Caso Não autorizado corte pela Comissão Conflitos, seguiremos para a etapa 16.0 Ação Administrativa, para que sejam aplicadas Multas e Penalidades, e em seguida, encerramos o projeto no site. Iremos alterar o STATUS no site, conforme detalhado abaixo:
Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Autorização para corte reprovado	Reprovado	Ao ser escolhida a opção Não autorizado corte pela Comissão Conflitos na análise (28) 
2	Externo		Autorização para corte reprovado	Reprovado	Ao ser escolhida a opção Não autorizado corte pela Comissão Conflitos na análise (28)

•	Caso Autorizado corte pela Comissão Conflitos, será criada uma Análise Técnica O&M - Análise Projetos (29), e alteraremos o STATUS no site, conforme detalhado abaixo:


Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Autorização para corte aprovada	Aprovado	Ao ser escolhida a opção Autorizado corte pela Comissão Conflitos na análise (28) 
2	Externo		Autorização para corte aprovada	Aprovado	Ao ser escolhida a opção Autorizado corte pela Comissão Conflitos na análise (28) 

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando nota de corte	Aguardando	Ao criar a análise (29) 
2	Interno		Nota de corte em análise	Em análise	Quando a atividade for atribuída ao analista
3	Externo		Nota de corte em análise	Em análise	Ao criar a análise (29) 



Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
29	Técnica O&M - Análise Projetos	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	[A DEFINIR]:	Gerar Nota de Corte	•	Gerar Nota Corte
•	Cancelar geração da Nota Corte  

•	Caso Cancelar Geração da Nota de Corte, O&M realizará atualização do cadastro no GISD na etapa 12.0 Cadastro Técnico.
•	Caso Gerar Nota Corte, iremos alterar o STATUS no site e seguiremos para a etapa 17.2 Realizar Corte. 
[NECESSITA DEV SAP]: Geração da Nota de Corte no SAP CCS, deverá ser criada uma medida de pendência que será encerrada após

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Corte em execução	Em execução	Com o resultado da análise (29) 
2	Externo		Corte em execução	Em execução	Com o resultado da análise (29) 


### 17.2 Realizar Corte

	Ao chegarmos nesta etapa, será aberta uma Análise Operação Campo (30) conforme detalhado abaixo:

Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
30	Análise Operação Campo  	Seguir Detalhes Técnicos, conforme descrito abaixo.	[A DEFINIR]:	Realizar Corte	•	Corte Realizado em Campo
•	Rede Não Localizada em Campo

Detalhes Técnicos: 

	Na etapa iremos disparar na interface XI_ALTERA_NS as medidas para efetuar o corte: 

Nº	Medida	Abertura/Fechamento
1	[A DEFINIR]:	Fechamento
2	[A DEFINIR]:	Abertura
3	[A DEFINIR]:	Abertura

	[A DEFINIR]: A medida X0?? irá carregar na coluna CCSP_OBS_NOTA as informações Nome do Projetista e Telefone do Projetista concatenadas por ponto e vírgula (;). 
	O site ficará aguardando o SAP devolver o resultado da Nota de Corte.
	Iremos criar uma análise (30).
	Esta análise é invisível ao usuário interno (não é possível mover para o meu inbox, porém, fica visível para consulta), servindo apenas de controle interno das análises/parecer (o resultado obtido pela interface é publicado no site como um parecer/resultado).
	O resultado do encerramento da nota de corte será o retorno da medida X0??. Essa devolução é feita através de um UPDATE na interface XI_ALTERA_NS nas colunas: 

Nº	Nome da coluna	Alteração do UPDATE
1	PPART_TP_PROCESSO	Alterado de abertura para fechamento. 
2	CCSP_CD_STATUS_MEDIDA	Preenchido se o corte foi realizado em campo ou a rede não foi localizada em campo.
3	CCSP_NS_EXT	Preenchido o número da nota de corte. 
4	CCSP_MOTIVO_REJEICAO	Preenchido o motivo de rejeição em caso de rede não localizada em campo. 
5	CCSP_DT_ENC_AVARIA	Preenchido com a data do corte. 
			

•	Caso Corte Realizado em Campo, seguiremos em paralelo para as etapas 15.0 Cancelar Autorização e 12.0 Cadastro Técnico para a retirada do cadastro no GISD. Ainda nesta opção, criaremos uma Análise Técnica O&M - Análise Projetos (31) conforme detalhado abaixo:


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
31	Técnica O&M - Análise Projetos	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida  X?? e fechar com a conclusão desta análise	[A DEFINIR]:	Emitir Notificação de retirada de materiais	•	Notificação emitida e enviada a Ocupante

	Juntamente desta análise, será aberto ao usuário interno, um formulário, que servirá de guia para o envio dos dados por e-mail.
Nº	Nome/Descrição do Campo	
1	Cidade	
2	Estado	
3	Rua	
4	Bairro	
5	Número	
6	CEP	
7	Prazo para retirada do material cortado	

	Após preenchimento, será enviado um e-mail ao Cliente (Operadora) e Responsável Técnico, conforme detalhado a seguir: [A DEFINIR]: Verificar e-mail.
Especificações	Redação do e-mail da análise (31)
Título do E-mail	Atividade [Número da Atividade] | Corte de rede com pendências técnicas 
Corpo do E-mail	Prezado(a),

Em atenção à solicitação registrada em nosso sistema por meio da ATIVIDADE número [NÚMERO DA ATIVIDADE], informamos que em cumprimento a legislação e normas técnicas vigentes e aplicáveis ao compartilhamento de infraestrutura de rede, bem como objetivando minimizar os riscos de acidentes a [EMPRESA]: (i) retirou todos os cabos e/ou equipamentos instalados à revelia pela OCUPANTE, uma vez que se trata de objetos instalados na rede de distribuição, considerados na condição de “abandonados” em virtude da falta de aprovação e liberação prévia do Projeto Técnico por esta Distribuidora, portanto em desconformidade com a legislação aplicável, colocando em risco a segurança da rede da [EMPRESA] e de terceiros; (ii) cobrará o reembolso das despesas havidas com a remoção e as penalidades, conforme previsão contratual; e (iii) tomará todas as demais medidas que entender cabíveis. 
Endereço para retirada dos cabos retirados da infraestrutura da [EMPRESA]:
[ENDEREÇO]

A OCUPANTE tem até o dia [DATA] para retirar os cabos. Após essa data a [EMPRESA] dará a destinação que melhor lhe aprouver, sem direito que assista a OCUPANTE direito a qualquer ressarcimento.

Colocamo-nos à disposição para outros esclarecimentos necessários.
Atenciosamente,
[EMPRESA].   

FONTE	Calibri; 12px; RGB 0-0-0;

•	Caso Rede Não Localizada em Campo, criaremos uma Análise Técnica O&M - Análise Projetos (32), e alteraremos o status conforme detalhado abaixo:

Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Aguardando Revisão da Nota de Corte	Aguardando	Ao criar a análise (32) 
2	Interno		Revisão da Nota de Corte em análise	Em análise	Quando a atividade for atribuída ao analista
3	Externo		Corte em execução	Em execução	Ao criar a análise (32)


Nº	Tipo de Análise	Medida(s)	Prazo	Objetivo	Opções de resultado
32	Técnica O&M - Análise Projetos	[NECESSITA DEV SAP]: [A DEFINIR]: Abrir medida X?? e fechar com a conclusão desta análise	[A DEFINIR]:	Revisar Nota de Corte	•	Revisar Nota de Corte


Nº	Interno/Externo	Id do Status	Descrição do Status	TAG	Regra
1	Interno		Corte em execução	Em execução	Com o resultado da análise (32) 
2	Externo		Corte em execução	Em execução	Com o resultado da análise (32) 

	 Ao ser concluída esta análise, retornar ao início desta etapa 17.2 Realizar Corte, para que seja realizado o Corte em Campo. [A DEFINIR]: [NECESSITA DEV SAP]: Gerar nova nota de corte?















**WEBSERVICE DESPACHO O&M**


E-mails do dia 26/05/2022. 

Segue abaixo os detalhes da interface de Criação de nota de Inspeção/Vistoria.

Descrição	Tipo	Label API	Observação
Data da solicitação da Vistoria	CHAR (10)	dataSolicitacao	dd/mm/aaaa
Hora da solicitação da Vistoria	CHAR (04)	horaSolicitacão	hh:mm
Código da empresa	CHAR (04)	codEmpresa	Obrigatório
Código do serviço	CHAR (02)	codServico	Obrigatório
Número da atividade	CHAR (10)	numAtividade	Obrigatório
Primeira inspeção	CHAR (01)
"S" – Sim
"N" – Não 	primeiraInspecao	Obrigatório
Anexos	Array	 	Obrigatório
Nome do arquivo	String 
“Doc de análise comercial_Vist_PP_ddmmaaaa_hhmm.zip”
Onde “Doc de análise comercial” é o label dos inbox do site de projetos particulares	nomeArquivo	Obrigatório 
Exemplos de label das inbox:
“Doc de análise comercial”
“Doc de análise técnica”
Conteúdo do arquivo  	Base 64	conteudoArquivo	Obrigatório
Todos os arquivos de cada inbox compactados em formato zip e convertido em Base64

Responsável pelo end-point: SAP ECC (Atos)
Formato da request: json
Autenticação do end-point: Oauth2 (pre-req da CPFL)

Endpoint:
https://l150198-iflmap.hcisbp.us2.hana.ondemand.com/http/PLM/CriarNotaVistoria
  
Exemplo do formato json esperado:
{ 
   "codEmpresa": "123",
   "codServico": "33",
   "numAtividade": "A",
   "primeiraInspecao": "444",  
   "Anexos": [
      {
         "nomeArquivo": "arquivo1.zip",
         "conteudoArquivo": "xpto"
      },
      {
         "nomeArquivo": " arquivo2.zip",
         "conteudoArquivo": "abc"
      },
      {
         "nomeArquivo": " arquivo3.zip",
         "conteudoArquivo": "xxx"
      }
   ]
}
 
Autenticação Oauth2:
•	Token URL: https://oauthasservices-d151ec12d.us2.hana.ondemand.com/oauth2/api/v1/token
•	User: ApiAtosConnection1

Segue abaixo os detalhes da interface de Retorno da criação de nota de Inspeção/Vistoria.

Descrição	Tipo	Label API	Nome SAP
Número da atividade	CHAR (10)	numAtividade	numAtividade
Código do serviço	CHAR  (02)	codServico	codServico
Criação da nota
"0"  (ok)
"1" (erro)	CHAR (01)	retornoErro	retornoErro
Mensagem	CHAR (50)	retornoMsg	retornoMsg

Mensagem: 
Se primeira inspeção = “S”
- Se retornoErro = "0" - Nota de Vistoria criada com sucesso
 - Se retornoErro = “1” – Problema na criação da Nota de Vistoria

Se primeira Inspeção = “N” (Vistoria reprovada)
- Se retornoErro = "0" - Nota de Vistoria atualizada com sucesso 
- Se retornoErro = “1” – Problema na atualização da Nota de Vistoria
  
Obs:   Na atualização da nota, será verificada a viabilidade de execução da mesma interface da criação da nota para a atualização dela.

Responsável pelo end-point: Site PP (NTTData)
Formato da request: json
Autenticação do end-point: Oauth2 (pre-req da CPFL)




Segue abaixo os detalhes da interface de Retorno da Vistoria para o Site de Projetos Particulares.

Nome do campo	Tipo	LabelAPI
Número da nota	CHAR (12)	numNota
Código da medida	NUMC (04)	codMedida
Resultado da inspeção	"A" - Aprovado
"R" - Reprovado	resultadoInspecao
Código do colaborador (executante)	CHAR (12)	codColaborador
Nome do colaborador (executante)	CHAR (30)	nomeColaborador
Parecer técnico (Texto livre da equipe)	STRING	parecerTecnico
Nome do arquivo ZIP com as fotos (até 10 fotos) no padrão: NumNota_VIS_PP_ddmmaaaa_hhmmss.zip	STRING	nomeArquivo
Conteúdo do arquivo ZIP com as fotos em formato Base64	Base64	conteudoArquivo

Responsável pelo end-point: Site Projetos Particulares
Formato da request: json
Autenticação do end-point: Oauth2 (pre-req da CPFL)


	Sobre as interfaces acima, perguntamos:

	Pergunta 1: Ficamos com dúvida referente ao validador (tabela) mencionado na última reunião. Entendemos que vamos disparar essa chamada para todas as vistorias, porém, nem todas serão atendidas por não serem de responsabilidade do O&M. Quando a solicitação bater na tabela validadora e não for responsabilidade do O&M, como iremos obter essa informação? Será um novo end-point ou por um dos já previstos? 

	Resposta 1: Sem resposta até o momento. 

	Pergunta 2: Porque na interface de criação da nota de vistoria e na interface de retorno da criação da nota trabalhamos com número da atividade (numAtividade) e na interface de resultado da vistoria recebemos o número da nota de serviço (numNota)?

	Resposta 2: Do OFS recebemos o retorno da execução da vistoria a nível de número de nota/medida, podemos converter em número de atividade para enviar ao SITE. Enviaremos na sequência uma atualização da lista de campos para facilitar o entendimento.



	Pergunta 3: Acreditamos que será necessário acrescentar três novos campos na interface de resultado da vistoria:
	Data da vistoria;
	Hora da vistoria;
	Motivos de rejeição (Ex.: R00REJEI0001, R00REJEI0002, R01CAIXA0103);
	
	Resposta 3: ATOS: Em relação aos campos de data e hora da vistoria já estão contemplados no SAP ECC e enviaremos ao SITE, quanto ao motivo de rejeição não recebemos do OFS e precisamos alinhar com eles como retornaria esse dado. @Daniel De Osti Grecco, alguma sugestão sobre esse campo de motivo de rejeição?
	Resposta 3: CPFL: A rejeição/recusa de uma determinada atividade é tratada somente no OFS (mobilidade), não retornando para o Site. Abaixo os detalhes presentes na EF da Infinity (OFS): [CONTINUA]




