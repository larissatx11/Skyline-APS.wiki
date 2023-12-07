#  **Modelo de Domínio**

### **Lista de Categorias**

| Categorias | Exemplos |
|----------|----------|
| Voo   | Voo ABC-7371, Voo CR7-G047, Voo SPD-8594   |
| Funcionário   | Piloto, Comissário de Bordo, Atendente, Copiloto |
| Bagagem   | Mala, Mochila, Bolsa   |
|Transações de negócio   |Check-in      |
|Transações de linhas de item    | DetalhesDoPassageiro    |
|Produtos ou serviços relacionados com transação ou com linha de item de transação   | Voo, Assento, Refeição   |
|Onde a transação é registrada   | Aeroporto   |
|Papéis de pessoas ou organizações relacionadas à transação; atores no caso de uso   |Atendente, Gerente   |
|Local da transação; local do serviço   | PortãoDeEmbarque, BalcãoDeAtendimento   |
|Eventos notáveis, cuja hora e local geralmente precisam ser lembrados   | EmbarqueDeVoo, DespachoDeBagagem   |
|Objetos físicos   |Aeronave, Bagagem, CartãodDeEmbarque   |
|Catálogos   |CatálogoDeVoo   |
|Contêiner de coisas (físico ou informacional)   | Aeroporto, Avião   |
|Coisas em um contêiner   | Bagagem, Passageiros, Assentos   |
|Outros sistemas colaboradores   | ControleDeTráfego   |
|Registros de finanças, trabalho, contrato, assuntos legais   | RegistroDeManutenção, CartaoDeEmbarque   |
|Instrumentos financeiros   |LinhaDeCrédito   |
|Horários, manuais, documentos de guia de realização do trabalho   | HorárioDeVoos   |





###  **Modelo de Domínio**

![image](https://github.com/larissatx11/Skyline-APS/assets/114710587/d82a8c0d-0b4b-497b-aae9-ed0c7eae0937)


# Diagramas de Sequência

### Emitir cartões de embarque
![Diagrama de sequência - Emitir Cartões de Embarque](https://github.com/larissatx11/Skyline-APS/assets/121315384/63794295-3a34-4bb9-91f2-c32693aa0466)

### Rastrear bagagem
![Diagrama de Sequência - Rastrear bagagem](https://github.com/larissatx11/Skyline-APS/assets/121315384/5af9c472-3d88-496e-8aef-9e3c9c5da954)

### Adicionar aeronave
![Diagrama de Sequência - Adicionar Aeronaves](https://github.com/larissatx11/Skyline-APS/assets/121315384/e13acf35-3a43-4121-93c2-da144863705f)

### Agendar manutenção de aeronave
![Diagrama de Sequência - Agendar manutenção de aeronave](https://github.com/larissatx11/Skyline-APS/assets/121315384/f1bd9115-76ef-4c3b-bb99-846a6c3592c5)

# Diagramas de Comunicação

### Solicitação de Cartão de embarque 
![AdicionarAeronaveConfirmadaPrint](https://github.com/larissatx11/Skyline-APS/assets/143460203/e79a2c3d-f860-431a-b2c8-df515c9721a4)

### Problema em Emitir o cartão de embarque
![AdicionarAeronaveConfirmadaPrint](https://github.com/larissatx11/Skyline-APS/assets/143460203/e79a2c3d-f860-431a-b2c8-df515c9721a4)

### Localizar bagagem
![AdicionarAeronaveConfirmadaPrint](https://github.com/larissatx11/Skyline-APS/assets/143460203/e79a2c3d-f860-431a-b2c8-df515c9721a4)

### bagagem não localizada
![AdicionarAeronaveConfirmadaPrint](https://github.com/larissatx11/Skyline-APS/assets/143460203/e79a2c3d-f860-431a-b2c8-df515c9721a4)

### Adicionar aeronave (se houver espaço e equipe)
![AdicionarAeronaveConfirmadaPrint](https://github.com/larissatx11/Skyline-APS/assets/143460203/e79a2c3d-f860-431a-b2c8-df515c9721a4)

### Adicionar Aeronave (se não houver disponibilidade)
![AdicionarAeronaveIndisponívePrint](https://github.com/larissatx11/Skyline-APS/assets/143460203/eb778efd-7223-47ee-97dc-5a173d8d2ac8)

### Agendar manutenção de aeronave (se não tem agendamento cadastrado)
![AgendarManutençãoDeAeronaveConfirmadaPrint](https://github.com/larissatx11/Skyline-APS/assets/143460203/92e40a8f-7c54-412e-9d04-b7db5f900175)

### Agendar manutenção de aeronave (se já tem agendamento existente)
![AgendarManutençãoDeAeronaveExistentePrint](https://github.com/larissatx11/Skyline-APS/assets/143460203/cc262407-5ae8-4671-a54d-ba60a4d1d775)


