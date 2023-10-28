 + # Casos de Uso Resumidos 
   * ## CDU001 - Planejamento de Rotas
        Este caso de uso descreve como um controlador de tráfego aéreo utiliza o sistema de gerenciamento aéreo para planejar rotas de voo para aeronaves, garantindo a segurança e eficiência do tráfego aéreo.

   * ## CDU002 - Cadastrar novos comissários de bordo no sistema
        O departamento de Recursos Humanos coleta e organiza os dados dos novos funcionários e envia as informações para o sistema através de um formulário de cadastro. O sistema valida os dados enviados (como o CPF, por exemplo) e retorna uma mensagem confirmando o cadastro. O novo funcionário recebe o status "aprovado" no banco de dados. Caso algum dado inválido tenha sido enviado, o sistema emite uma mensagem informando o erro e solicitando o reenvio correto.

   * ## CDU003 - Agendar manutenção de aeronave
        A gerência de operações de voos acessa a seção de manutenção do sistema de gerenciamento de aeroporto e insere os dados da manutenção em um formulário. São inseridos dados como tipo de manutenção, data e hora, local da manutenção e equipe responsável. O botão Agendar é acionado e o sistema grava todas as informações do novo agendamento, que passa a ser exibido na lista de manutenções agendadas. Caso haja uma tentativa de agendar uma manutenção para uma aeronave que já está agendada para manutenção, o aplicativo exibirá uma mensagem de erro.

   * ## CDU004 - Gerenciar o controle de qualidade de aeronaves
        O gerente de voos abre a seção de "Inspecionar aeronave" do sistema de gerenciamento do aeroporto. Após inspeção da aeronave pelos engenheiros e técnicos aéreos, ele insere o número de identificação da aeronave e os resultados da operação e clica no botão "Enviar". O aplicativo gera um relatório de controle de qualidade para a aeronave inspecionada. Esse relatório é enviado por e-mail para o departamento de manutenção.


 + # Casos de Uso Informais
   * ## CDU005 - Agendamento de Voos 

      + O Gerente de Operações faz login no sistema.
      + 2. O sistema exibe uma visão geral dos voos programados e as aeronaves disponíveis.
      + O Gerente de Operações analisa as rotas e horários disponíveis.
      + Ele verifica a demanda por destino e horário e avalia a disponibilidade de aeronaves e tripulação.
      + Com base nas análises, o Gerente de Operações agenda novos voos ou faz alterações nos voos existentes.
      + Para cada voo, ele especifica a rota, horário de partida e chegada, aeronave designada e tripulação.
      + O sistema verifica a disponibilidade de recursos e confirma o agendamento.
      + O Gerente de Operações recebe uma confirmação do sistema e comunica as informações relevantes às equipes de tripulação e manutenção.

   * ## CDU006 - Adicionar Aeronaves

      + O Gerente de Manutenção faz login no sistema de gerenciamento de empresas aéreas.
      + O sistema exibe uma lista de aeronaves existentes na frota da companhia aérea.
      + O Gerente de Manutenção verifica a necessidade de adicionar novas aeronaves e suas especificações, como modelo, capacidade, e data de entrega prevista.
      + Ele fornece os detalhes da nova aeronave, incluindo número de série, modelo e capacidade.
      + O sistema verifica a disponibilidade de recursos, como espaço de estacionamento e equipe de manutenção, para a nova aeronave.
      + O Gerente de Manutenção confirma a adição da nova aeronave.
      + O sistema atualiza a frota de aeronaves e notifica as equipes de manutenção e operações sobre a nova adição.

   * ## CDU007 - Alocação de Aeronaves para Voos

      + O Gerente de Operações de Voo acessa o sistema de alocação de aeronaves.
      + O sistema exibe uma lista de voos agendados e aeronaves disponíveis.
      + O Gerente de Operações de Voo seleciona um voo da lista.
      + O sistema lista as aeronaves disponíveis que atendem aos critérios do voo, como capacidade, autonomia, manutenção, etc.
      + O Gerente de Operações de Voo escolhe uma aeronave da lista.
      + O sistema registra a alocação da aeronave para o voo selecionado.
      + O sistema atualiza automaticamente a programação de manutenção da aeronave, se necessário.

   * ## CDU008 - Manuseio de Bagagem Extraviada

      + O Agente de Atendimento do aeroporto inicia o processo de manuseio de bagagem extraviada.
      + O Agente de Atendimento registra os detalhes da bagagem, como número de identificação da bagagem, data e horário do voo, descrição da bagagem e informações do passageiro.
      + O sistema de rastreamento de bagagem é consultado para verificar a última localização conhecida da bagagem.
      + Se a bagagem for encontrada em outro local, o agente inicia o processo de redirecionamento para o destino correto.
      + O Agente de Atendimento inicia o processo de busca da bagagem extraviada, que pode incluir contato com outros aeroportos ou companhias aéreas.
      + O Agente de Atendimento do aeroporto atualiza o registro da bagagem extraviada com as informações mais recentes sobre seu status e localização.
      + Quando a bagagem é encontrada, o sistema notifica o Agente de Atendimento e fornece informações sobre a entrega ou retirada pelo passageiro.



 + # Casos de Uso Completos 

   + ### CDU009 - Emissão de Cartões de Embarque
        + **Ator Principal:** Agente de Atendimento
        + **Interessados e Interesses:**
          + Agente de Atendimento: deseja emitir cartões de embarque para passageiros.
          + Passageiro: deseja receber um cartão de embarque para seu voo.
        + **Pré-Condições:** O passageiro está registrado em um voo e estar presente no aeroporto.
        + **Garantia de Sucesso:** O passageiro recebe um cartão de embarque válido.
        + **Cenário de Sucesso Principal:**
           + O agente de atendimento inicia o processo de emissão do cartão de embarque.
           + O agente solicita ao passageiro as informações necessárias, como número de reserva ou bilhete de embarque.
           + O sistema verifica a reserva e o status do passageiro.
           + O agente emite o cartão de embarque com detalhes do voo, horário de partida, porta de embarque e assento.
           + O agente entrega o cartão de embarque ao passageiro.
           + O passageiro procede para o controle de segurança e o portão de embarque.
        + **Fluxos Alternativos:**
          +  Se o passageiro não estiver registrado no voo ou houver problemas com a reserva, o sistema notifica o agente, que auxilia o passageiro a resolver o problema.


   + ### CDU010 - Rastrear Bagagem
     + **Ator Principal:** Agente de Atendimento
     + **Interessados e Interesses:**
       + Agente de Atendimento: deseja rastrear a bagagem de um passageiro em nome do mesmo.
       + Companhia Aérea: deseja fornecer um serviço de rastreamento de bagagem eficiente.       
     + **Pré-Condições:** O passageiro forneceu as informações necessárias para rastreamento.
     + **Garantia de Sucesso:** O agente de atendimento obtém informações atualizadas sobre o status e a localização da bagagem do passageiro.
     + **Cenário de Sucesso Principal:**
       + O agente de atendimento inicia o processo de rastreamento de bagagem.
       + O sistema solicita as informações necessárias para rastreamento, como o número do bilhete de embarque ou número de registro da bagagem.
       + O agente fornece as informações do passageiro.
       + O sistema verifica as informações fornecidas e o status da bagagem.
       + O sistema exibe informações atualizadas sobre o status e a localização da bagagem do passageiro.
       + O agente de atendimento comunica as informações ao passageiro.
     + **Fluxos Alternativos:**
        +  Se as informações fornecidas forem inválidas ou a bagagem não estiver registrada no sistema, o sistema notifica o agente, que auxilia o passageiro a resolver o problema.


    + ### CDU011 - Escala de Trabalho da Tripulação
      + **Ator Principal:** Gerente de Operações
      + **Interessados e Interesses:**
        + Gerente de Operações: deseja criar e gerenciar escalas de trabalho eficientes para a tripulação, de forma segura e garantindo que as tripulações tenham os devidos descansos e revezamentos.
        + Tripulação (Pilotos, Comissários e Técnicos): deseja receber escalas de trabalho claras e cumprir seus deveres de acordo com os regulamentos.
      + **Pré-condições:**
        + O Gerente de Operações está autenticado no sistema.
      + **Garantia de Sucesso:** A tripulação é escalada corretamente para determinado voo.
      + **Cenário de Sucesso Principal:**
        + O Gerente de Operações acessa o sistema de gerenciamento da empresa aérea.
        + O sistema exibe a lista de tripulações disponíveis, permitindo ao Gerente de Operações selecionar uma tripulação específica para criar ou modificar sua escala de trabalho.
        + O Gerente de Operações seleciona a tripulação desejada.
        + O sistema exibe a escala de trabalho atual da tripulação, se houver.
        + O Gerente de Operações tem a opção de:
            1. Criar uma nova escala de trabalho, definindo datas, horários de início e término, locais de trabalho, descanso programado e turnos de trabalho.
            2.  Modificar a escala de trabalho existente, ajustando datas, horários, locais de trabalho, descanso e turnos, se necessário.
        + O Gerente de Operações confirma as alterações e o sistema valida as informações e atualiza a escala de trabalho da tripulação.
        + O sistema exibe uma confirmação de que a escala de trabalho foi criada ou modificada com sucesso.
      + **Fluxos Alternativos:**
        +  Se a tripulação não estiver disponível devido a limites de horas de serviço ou regulamentações de descanso, o sistema notifica o Gerente de Operações, que deve fazer ajustes na programação.

    + ### CDU012 - Check-in de Passageiros

      + **Ator Principal:** Atendente da Companhia Aérea
      + **Interessados e Interesses:**
        + Atendentes da Companhia Aérea: deseja realizar o check-in de passageiros de forma eficiente
        + Passageiros: desejam obter seus cartões de embarque e despachar bagagens com rapidez.
        + Companhias Aéreas: deseja agilizar o processo de check-in, minimizar filas e garantir que os passageiros tenham uma experiência positiva no aeroporto.
        

      + **Pré-condições:**
        + O passageiro possui uma reserva confirmada.
        + O passageiro possui um bilhete eletrônico ou impresso.
      + **Garantia de Sucesso:** O passageiro confirmar a passagem e estar apto a embarcar.
      + **Cenário de Sucesso Principal:**
        + O Atendente de Aeroporto faz login no sistema de gerenciamento de empresas aéreas.
        + O passageiro chega ao aeroporto no horário especificado para o voo e se dirige ao balcão de check-in.
        + O a tendente seleciona o passageiro para realizar o check-in.
        + O sistema verifica os detalhes da reserva do passageiro.
        + O Atendente de Aeroporto confirma as informações com o passageiro e, se necessário, faz alterações.
        + O sistema gera o cartão de embarque e fornece ao Atendente de Aeroporto a documentação necessária para o passageiro.
        + O Atendente de Aeroporto entrega o cartão de embarque ao passageiro.
      + **Fluxos Alternativos:**
        + Se houver problemas com a reserva, como assento duplicado, o Atendente de Aeroporto resolve a situação com a ajuda do sistema e do passageiro.



