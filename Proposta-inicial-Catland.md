<!-- Copy and paste the converted output. -->

<!-----
NEW: Check the "Suppress top comment" option to remove this info from the output.

Conversion time: 1.625 seconds.


Using this Markdown file:

1. Paste this output into your source file.
2. See the notes and action items below regarding this conversion run.
3. Check the rendered output (headings, lists, code blocks, tables) for proper
   formatting and use a linkchecker before you publish this page.

Conversion notes:

* Docs to Markdown version 1.0β29
* Sun Jul 12 2020 13:35:50 GMT-0700 (PDT)
* Source doc: MIAU - Análise de Requisitos para plataforma Web App / Painel  
----->


**Análise de Requisitos para plataforma Web App / Painel<span style="text-decoration:underline;">  </span>**



1. ** OBJETIVO **

Desenvolver **Web app** (aplicativo para Android e iOS),  painel do cliente e painel administrativo para solução na gestão de voluntários em ONGs. 



1. **CONTEÚDO, FUNCIONALIDADES E ESCOPO**

A análise preliminar da descrição dos requisitos determinou as seguintes funcionalidades para que a solução fique complta :

**Funcionalidades do Web App (app):**

Este será o webApp para ser acessado via smartphone nas versões Android ou iOS. O escopo de usuário deste webApp está a nível de voluntário da ONG.



1. **Cadastro **
    1. Acesso com e-mail:
        1. Dados pré cadastrados pela ONG: nome, sobrenome, e-mail, área de atuação, função, escala;
    2. Dados complementares pedidos:
        2. Data de nascimento;
        3. CPF;
        4. RG;
        5. Endereço (rua, nº, cidade, estado);
        6. Telefone;
        7. Disponibilidade (dias e horários);
        8. Profissão;
        9. Formação;
        10. Senha;
        11. ( ) termos de aceite de uso dos meus dados (detalhar para que será usado) (dados seguros) / nova regulamentação.
2. **Acesso seguro:**
    3. Acesso com e-mail e senha (após finalizar o cadastro no app);
    4. **Receber e-mail** para validar **primeiro acesso**;
    5. Funcionalidade **Redefinir Senha**:
        12. Campo: e-mail;
    6. Social Login**
3. **Menu lateral**: 
    7. Funcionalidade **Editar Foto**: acionar câmera;
    8. Menu para tela **Meu Perfil;**
    9. Menu para Funcionalidade **Disponibilidade/escala;**
    10. Menu para Funcionalidade **Agenda; **
    11. Menu para Funcionalidade **Checkin/checkout;**
    12. Menu para tela **Notificações;**
    13. Funcionalidade **Sair;**

**		**



4. Tela **Meu Perfil**:
    14. Exibir dados cadastrados com a opção de editar;
    15. **Meu Pet **(cadastro opcional):
        13. Campos: Tipo do animal (lista), Nome, Idade, Raça; 
    16. Configurações de preferências de notificações**:
        14. configurar se que receber notificação ou não
        15. configurar o tempo de antecedência para uma notificação e evento
5. Funcionalidade **Disponibilidade/escala**:
    17. Calendário para navegar/selecionar uma data;
        16. Preferências cadastradas para aquela data;
        17. Opção para marcar determinada data como indisponível;
    18. Cadastro de **Preferência de Disponibilidade**:
        18. Área;
        19. Data e Horário inicial;
        20. Turnos;
            1. Manhã: 08 às 12
            2. Tarde: 13 às 18
            3. Flag Dia todo;
        21. Opção de repetição:
            4. Opção todo dia;
            5. Opção selecionar dias da semana;
            6. Opção selecionar intervalo quinzenal;
6. Tela Funcionalidade **Agenda**:
    19. Calendário com navegação semanal e seleção de data;
        22. Exibir compromissos agendados pela ONG no painel (agenda): 
    20. **Filtro**: 
        23. Mês;
        24. Período;
        25. Área de atuação;
    21. **Resultado:**
        26. Lista de compromissos (Agenda do dia);
        27. Opção do usuário aceitar ou recusar a atividade e a ONG receber a informação.
7. Tela **Checkin/checkout**:
    22. **Filtro**:
        28. Evento;
    23. **Resultados**:
        29. Selecionar local de lista pré estabelecida (pegar dados do dia e hora atual)
        30. Descrição;
8. Tela **Notificações** (receber PUSH):
    24. Lista de notificações recebidas;
    25. Funcionalidade receber notificação:
        31. **Opção 1 (PUSH informativo)**Alerta de escala: PUSH informativo de cancelamento de evento (título, texto e endereço);
        32. **Opção 2 (PUSH de decisão - título, texto e endereço):**
            7. Convite para Evento (quando aberta a notificação, usuário é redirecionado para agenda, onde ele pode confirmar ou cancelar o evento);
            8. Vaga disponível (quando aberta a notificação, usuário é redirecionado para agenda, onde ele pode confirmar ou cancelar a vaga);

**Funcionalidades Web (painel que será utilizado pelo cliente): \
**Este será o painel para ser acessado via navegador web. O escopo de usuário deste painel está a nível de coordenador/gestor da ONG.



1. **Acesso seguro** com e-mail e senha; \

2. **Home **com **Dashboard: **
    1. Métricas da ONG para o mês corrente:
        1. Quantidade de Voluntários cadastrados x com eventos x disponíveis;
        2. Quantidade de Eventos agendados
        3. Quantidade de Locais atuantes;
        4. Total de horas de voluntariado do mês \

3. **Menu lateral**: 
    2. Menu para Funcionalidade Cadastro **Voluntários**
    3. Menu para Funcionalidade **Agenda; **
    4. Menu para Funcionalidade Cadastro **Usuarios Painel;**
    5. Menu para tela **Notificações;**
    6. Menu** Configurações**
        5. Cadastro de **Locais Atuantes**
4. Funcionalidade **Cadastro** **Voluntário **(pré-cadastro, edição e suspensão de usuários aplicativo):
    7. **Novo **voluntário:
        6. Campos: Nome; Sobrenome, E-mail, Área de atuação , Função (lista);
        7. Dispara email automático para confirmação do cadastro;
    8. Busca de **usuários do aplicativo - voluntários**: 
        8. Filtro por nome ou email;
        9. Resultado:
            1. Listagem dos dados;
            2. Funcionalidade **Agenda**;
            3. Funcionalidade **Suspender acesso**;
            4. Notificação recebida/notificação lida;
    9. Exportação da lista de usuários do aplicativo para excel;  \

5. Funcionalidade **Agenda** geral da ONG:(de acordo com sua Role)
    10. Calendário para navegação, com destaque para agenda do dia e semanal: visualização de dias (coluna) versus voluntários (linha);
        10. os eventos agendados aparecem nas células. Clicando na célula aparece um popup com os detalhes do evento x voluntário;
        11. possibilidade de mudar visualização do calendário para nível mensal;
        12. Filtro por evento;
    11. Função de incluir e excluir atividades/eventos da sua área específica (**segundo a permissão do usuário**);
6. Cadastro** de Eventos** (inserção, edição e exclusão):
    12. **Novo Evento**: 
        13. Campos: Nome do evento, Data e horário, Area (lista) (de acordo com sua Role), Local Atuante(lista), descrição;
        14. Selecionar Evento recorrente:
            5. Escala do evento;
            6. Turnos;
                1. Manhã: 08 às 12
                2. Tarde: 13 às 18
                3. Flag Dia todo;
            7. Opção de repetição:
                4. Opção todo dia;
                5. Opção selecionar dias da semana;
                6. Opção selecionar intervalo quinzenal;
    13. Funcionalidade **Vincular escala** do Evento a Voluntário:
        15. Seleciona o voluntário (autocomplete nome);(de acordo com sua Role)
        16. Status do aceite ou não da escala;
    14. **Busca** por eventos:
        17. Filtro: local atuante, período e área;
        18. Resultado: lista de eventos;
7. Funcionalidade** Cadastro** de **Usuários Painel**;
    15. **Novo usuário:**
        19. Vincula aos dados de voluntário já cadastrado:
            8. **Filtro: **Nome cadastrado no aplicativo;
            9. **Resultados **(exibição dos dados cadastrados pelo app, adicionando as seguintes as informações)**:**
                7. Role de acesso: Administrador (todas permissões) / Coordenador (permissão somente sobre suas áreas de atuação)
    16. **Busca** (edição/exclusão) de **usuários** **do sistema** (Role Administrador);
        20. **Filtro:** nome ou e-mail;
        21. Funcionalidade **Redefinição de Senha:**
            10. E-mail de redefinição de senha; \

8. **Relatório **de checks do voluntário:
    17. Filtro por área exibindo todos os voluntários;
    18. Filtro por período;
    19. Listagem dos checks realizados no período filtrado: 
        22. Nome do Voluntário;
        23. Nome do evento;
        24. Área;(de acordo com sua Role)
        25. Data;
        26. Horário inicial e final;
        27. Observação;
    20. Funcionalidade Exportação do relatório da lista de checks para excel; \

9. Cadastro de **Locais Atuantes** (Role Administrador);
    21. Campos: Nome, Endereço, Áreas de atuação; \

10. Tela Funcionalidade de enviar **PUSH** para todos os usuários 
    22. Lista de notificações enviadas;
    23. Funcionalidade enviar notificação:
        28. **Opção 1 (PUSH informativo) com visualização do usuário:**
            11. PUSH informativo com texto (título, texto); 
            12. Alerta de escala: PUSH informativo de cancelamento de evento (título, texto e endereço);
            13. Escolher um ou mais voluntários para enviar evento/área; \

        29. **Opção 2 (PUSH de decisão - título, texto e endereço) com visualização do usuário:**
            14. Evento (quando aberta a notificação, usuário é redirecionado para agenda, onde ele pode confirmar ou cancelar o evento);
            15. Vaga disponível (quando aberta a notificação, usuário é redirecionado para agenda, onde ele pode confirmar ou cancelar a vaga);
    24. Para as duas opções de PUSH:
        30. Filtro: 
            16. Todos usuários;(Role Administrador)
            17. Usuário específico (e-mail);
            18. Por evento;
            19. Por área (de acordo com sua Role)
11. Área de NEWS para comunicação interna

    11.1. lista de news enviadas nos últimos 30 dias;


    11.2. Funcionalidade enviar notificação: (**PUSH informativo) com visualização do usuário: **alerta de comunicado enviado;


    11.3. Escolha do admin de quais áreas devem receber/visualizar o comunicado;


    11.4. conteúdo de texto na tela da news com opção de hiperlink no caso de direcionar para uma landing page;


    11.5. opção de conteúdo embebed imagem ou vídeo.


 \
	

**Funcionalidades Web (painel para Administração geral da Plataforma):**



1. **Acesso seguro** com e-mail e senha de **Administrador**; \

2. **Cadastro** de **usuários administrativos** do sistema; 
    1. Nome;
    2. E-mail;
    3. Telefone;
    4. Senha; \

3. Busca (edição/exclusão) de **usuários administrativos** do sistema;
    5. Filtro por nome ou e-mail;
    6. Listagem dos dados;
    7. Funcionalidade **Redefinição de Senha:**
        1. E-mail de redefinição de senha; \

4. **Cadastro** de clientes (ONGs) do painel:
    8. Razão Social;
    9. CNPJ;
    10. Endereço;
    11. Responsável;
    12. Telefone do responsável;
    13. E-mail do responsável;
    14. Área de atuação;
    15. Quantidade de voluntários;
    16. Escolha de Plano Mensal; \

5. Busca (edição/exclusão) de **clientes do painel **:
    17. Filtro por razão social ou CNPJ;
    18. Listagem dos dados; \


Níveis de hierarquia dentro da ONG. \
 \
1. Administração (tem acesso a tudo) \
2. Coordenação (acesso a coordenar os voluntários e o que tiver relacionado) \
3. Voluntário (só acessa próprio cadastro, aceita ou nega agenda)
