 + # Casos de Uso Completos 

   + ### Emissão de Cartões de Embarque
        + **Ator Principal:** Agente de Atendimento
        + **Interessados e Interesses:**
          + Agente de Atendimento: deseja emitir cartões de embarque para passageiros.
          + Passageiro: deseja receber um cartão de embarque para seu voo.
          + Pré-Condições: O passageiro está registrado em um voo e estar presente no aeroporto.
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


   + ### Rastrear Bagagem
     + **Ator Principal:** Agente de Atendimento
     + **Interessados e Interesses:**
       + Agente de Atendimento: deseja rastrear a bagagem de um passageiro em nome do mesmo.
       + Companhia Aérea: deseja fornecer um serviço de rastreamento de bagagem eficiente.       + 
       + Pré-Condições: O passageiro forneceu as informações necessárias para rastreamento.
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


    + ### Escala de Trabalho da Tripulação
      + **Ator Principal:** Gerente de Operações
      + **Interessados e Interesses:**
        + Gerente de Operações: criar e gerenciar escalas de trabalho eficientes para a tripulação, de forma segura e garantindo que as tripulações tenham os devidos descansos e revezamentos.
        + Tripulação (Pilotos e Comissários): A tripulação está interessada em ter escalas de trabalho equilibradas, que seus horários estejam em conformidade com as regulamentações trabalhistas e de segurança e desejam ter acesso às suas escalas de trabalho com antecedência.
      + **Pré-condições:**
        + O sistema de gerenciamento da empresa aérea está ativo.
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
        + Cancelar a criação ou modificação da escala de trabalho:

    + ### Check-in de Passageiros
      + **Ator Principal:** Passageiro
      + **Interessados e Interesses:**
        + Passageiros: Buscam uma experiência rápida e tranquila. Desejam garantir que estejam corretamente documentados e que sua bagagem seja despachada adequadamente.
        + Companhias Aéreas: São responsáveis por garantir que o processo de check-in seja eficiente e seguro. Também têm interesse em oferecer serviços de valor agregado, como seleção de assentos e informações sobre upgrades.
        + Atendentes da Companhia Aérea: São responsáveis por ajudar os passageiros no processo de check-in, garantindo que todos os documentos estejam corretos e que os procedimentos de segurança sejam seguidos.

      + **Pré-condições:**
        + O passageiro possui uma reserva confirmada.
        + O passageiro possui um bilhete eletrônico ou impresso.
      + **Garantia de Sucesso:** O passageiro confirmar a passagem e estar apto a embarcar.
      + **Cenário de Sucesso Principal:**
        + O passageiro chega ao aeroporto no horário especificado para o voo e se dirige ao balcão de check-in ou local de autoatendimento.
        + O sistema de reservas verifica a reserva do passageiro e solicita as informações necessárias, como o nome, número do bilhete e informações do passaporte.
        + O passageiro fornece as informações solicitadas, que podem incluir a seleção de assento, informações sobre bagagem despachada e informações de contato.
        + O sistema de reservas verifica a elegibilidade do passageiro para o check-in online e emite os cartões de embarque.
        + O passageiro recebe os cartões de embarque e, se aplicável, os tíquetes de bagagem.
        + O passageiro segue para a segurança e, em seguida, para a área de embarque.
      + **Fluxos Alternativos:**
        +Se o passageiro não conseguir concluir o check-in no balcão ou local de autoatendimento, o atendente da companhia aérea poderá ajudar a resolver qualquer problema, como problemas de documentação ou reservas.
















 + # Casos de Uso Resumidos 
   * ## Caso de Uso: Planejamento de Rotas

     * ### Ator Principal: Controlador de Tráfego Aéreo

     * Resumo: Este caso de uso descreve como um controlador de tráfego aéreo utiliza o sistema de gerenciamento aéreo para planejar rotas de voo para aeronaves, garantindo a segurança e eficiência do tráfego aéreo.



   * ## Caso de Uso: Cadastrar novos comissários de bordo no sistema

     * ### Ator principal: Gerente de Recursos Humanos

     * Resumo: O departamento de Recursos Humanos coleta e organiza os dados dos novos funcionários e envia as informações para o sistema através de um formulário de cadastro. O sistema valida os dados enviados (como o CPF, por exemplo) e retorna uma mensagem confirmando o cadastro. O novo funcionário recebe o status "aprovado" no banco de dados. Caso algum dado inválido tenha sido enviado, o sistema emite uma mensagem informando o erro e solicitando o reenvio correto.


   * ## Caso de Uso: Agendar manutenção de aeronave

       * ### Ator principal: Gerente de operações de voo

       * Resumo: A gerência de operações de voos acessa a seção de manutenção do sistema de gerenciamento de aeroporto e insere os dados da manutenção em um formulário. São inseridos dados como tipo de manutenção, data e hora, local da manutenção e equipe responsável. O botão Agendar é acionado e o sistema grava todas as informações do novo agendamento, que passa a ser exibido na lista de manutenções agendadas. Caso haja uma tentativa de agendar uma manutenção para uma aeronave que já está agendada para manutenção, o aplicativo exibirá uma mensagem de erro.




   * ## Gerenciar o controle de qualidade de aeronaves

       * ### Ator principal: Gerente de voos

       * Resumo: O gerente de voos abre a seção de "Inspecionar aeronave" do sistema de gerenciamento do aeroporto. Após inspeção da aeronave pelos engenheiros e técnicos aéreos, ele insere o número de identificação da aeronave e os resultados da operação e clica no botão "Enviar". O aplicativo gera um relatório de controle de qualidade para a aeronave inspecionada. Esse relatório é enviado por e-mail para o departamento de manutenção.




# Casos de Uso Informais
* ## Caso de Uso: Agendamento de Voos (Informal)

* ### Ator Principal: Agente de Reservas

     * Resumo: Este caso de uso descreve como um agente de reservas pode agendar voos para passageiros em um sistema de gerenciamento aéreo. Ele permite que o agente de reservas verifique a disponibilidade de voos, escolha as opções apropriadas e finalize a reserva para um passageiro.

* ### Fluxo Básico:

* 1. O agente de reservas inicia o sistema de gerenciamento aéreo e faz login na sua conta.
* 2. O sistema exibe um painel de controle com opções, incluindo "Agendar Voo".
* 3. O agente de reservas seleciona a opção "Agendar Voo".
* 4. O sistema exibe um formulário de pesquisa de voos que inclui campos como origem, destino, data de partida, data de retorno e número de passageiros.
* 5. O agente de reservas preenche os campos do formulário de pesquisa com as informações relevantes.
* 6. O sistema realiza uma pesquisa e apresenta uma lista de voos disponíveis com detalhes, como horário de partida, horário de chegada, companhia aérea, preço e disponibilidade de assentos.
* 7. O agente de reservas revisa as opções de voo e seleciona o voo desejado.
* 8. O sistema solicita informações do passageiro, incluindo nome, número de passaporte, informações de contato e preferências de assento.
* 9. O agente de reservas insere as informações do passageiro.
* 10. O sistema calcula o preço total com base nas seleções do agente de reservas e exibe um resumo da reserva.
* 11. O agente de reservas confirma a reserva e fornece informações de pagamento.
* 12. O sistema verifica a disponibilidade de assentos, reserva os assentos selecionados e processa o pagamento usando os detalhes fornecidos.
* 13. O sistema emite um bilhete eletrônico e envia a confirmação da reserva e os detalhes da viagem para o agente de reservas e o passageiro.
* 14. O caso de uso é concluído.
* ### Fluxo Alternativo:

* No passo 6, se não houver voos disponíveis para as opções de pesquisa do agente de reservas, o sistema exibe uma mensagem informando a falta de disponibilidade e permite ao agente refinar a pesquisa.
* Este caso de uso resumido descreve o processo de agendamento de voos no sistema de gerenciamento aéreo, permitindo que o agente de reservas pesquise, selecione e finalize as reservas de voos para os passageiros.


## Caso de Uso: Gerenciar Aeronaves

**Ator Principal:** Operador da companhia aérea

**Objetivo:** Permitir que o operador da companhia aérea gerencie eficazmente a frota de aeronaves.

**Fluxo Básico:**
1. O operador da companhia aérea acessa o sistema de gestão de aeronaves.
2. O sistema exibe uma lista das aeronaves disponíveis na frota da companhia.
3. O operador pode selecionar uma aeronave na lista.
4. O sistema exibe informações detalhadas sobre a aeronave selecionada, incluindo número de série, modelo, capacidade, manutenção recente e histórico de voos.
5. O operador pode realizar as seguintes ações:
   a. Adicionar uma nova aeronave à frota, fornecendo os detalhes necessários.
   b. Atualizar informações de uma aeronave existente, como manutenção ou capacidade.
   c. Programar manutenções preventivas ou reparos para uma aeronave.
   d. Agendar voos específicos para uma aeronave.
   e. Remover aeronaves da frota da companhia, se necessário.
6. O sistema registra todas as ações realizadas.

**Fluxos Alternativos:**
- Se o operador da companhia aérea tentar agendar um voo em uma aeronave que já está programada para manutenção, o sistema deve exibir uma mensagem de erro e impedir a programação do voo até que a manutenção seja concluída.
- Se o operador tentar remover uma aeronave que já possui voos programados, o sistema deve exibir uma mensagem de aviso e permitir que o operador reagende os voos em outra aeronave antes de remover a aeronave da frota.

## Caso de Uso: Alocação de Aeronaves para Voos

 **Ator Principal:** Gerente de Operações de Voo

   **Resumo** 

 Este caso de uso descreve o processo de alocação de aeronaves para voos em uma companhia aérea. O sistema é utilizado pelo Gerente de Operações de Voo 
 para atribuir aeronaves a voos com base na disponibilidade, capacidade e outros critérios operacionais.

**Fluxo Básico**
1. O Gerente de Operações de Voo acessa o sistema de alocação de aeronaves.
2. O sistema exibe uma lista de voos agendados e aeronaves disponíveis.
3. O Gerente de Operações de Voo seleciona um voo da lista.
4. O sistema lista as aeronaves disponíveis que atendem aos critérios do voo, como capacidade, autonomia, manutenção, etc.
5. O Gerente de Operações de Voo escolhe uma aeronave da lista.
6. O sistema registra a alocação da aeronave para o voo selecionado.
7. O sistema atualiza automaticamente a programação de manutenção da aeronave, se necessário.
8. O Gerente de Operações de Voo repete o processo para os outros voos programados, se houver.

 **Fluxos Alternativos**
- No passo 5, se nenhuma aeronave disponível atender aos critérios do voo, o sistema notifica o Gerente de Operações de Voo.
- O Gerente de Operações de Voo pode cancelar a alocação de uma aeronave a qualquer momento, e o sistema reverte a alocação.

## Caso de Uso: Manuseio de Bagagem Extraviada

 **Ator Principal**
Funcionário do Aeroporto

 **Objetivo**
Registrar e acompanhar o processo de bagagem extraviada para garantir sua localização e devolução ao passageiro.

 **Fluxo Principal**

1. O funcionário do aeroporto inicia o processo de manuseio de bagagem extraviada.

2. O funcionário registra os detalhes da bagagem, como número de identificação da bagagem, data e horário do voo, descrição da bagagem e informações do passageiro.

3. O sistema de rastreamento de bagagem é consultado para verificar a última localização conhecida da bagagem.

4. O funcionário do aeroporto verifica o registro da bagagem para determinar se ela foi encaminhada incorretamente para outro destino.

5. Se a bagagem for encontrada em outro local, o funcionário inicia o processo de redirecionamento para o destino correto.

6. Caso a bagagem não seja encontrada, o funcionário inicia o processo de busca e localização, que pode incluir a revisão de registros de voos, câmeras de segurança e entrevistas com funcionários da companhia aérea.

7. O funcionário do aeroporto atualiza o registro da bagagem extraviada com as informações mais recentes sobre seu status e localização.

8. Quando a bagagem é localizada, o funcionário organiza sua devolução ao passageiro. Isso pode envolver a entrega no endereço do passageiro, se aplicável.

 **Fluxo Alternativo**

- Se a bagagem não for localizada após uma busca exaustiva, o caso de uso pode ser encerrado, e o passageiro é informado sobre as medidas a serem tomadas para reivindicação de bagagem perdida, como iniciar um processo de reclamação e indenização.