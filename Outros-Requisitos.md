# Especificação Suplementar
| Item                       | Observação                                                      |
|----------------------------|-----------------------------------------------------------------|
| Histórico de Revisões      | Versão: 1.0, data: 29/10/2023, descrição: Sujeito a mudanças, autor: Ana Larissa. |
| Funcionalidade             | Agendar voos, alocar aeronaves para voos, realizar o check-in de passageiros. |
| Usabilidade                | Permite pesquisa de voos  |
| Confiabilidade             | O sistema monitora em tempo real o status de voos e aeronaves |
| Manutenabilidade           | Registra detalhes de manutenção de aeronaves, rastreia bagagens extraviadas |
| Restrições de Implementação | Utiliza Java como tecnologia específica |
| Componentes comprados      | Solução OCR para documentos, para os reconhecer automaticamente. |
| Componentes Livres         |  Integrar um banco de dados de código aberto com o MySQL.  |
| Regras de Negócio          | Regra de Horários de Trabalho da Tripulação. |

# Visão
| Item                   | Observação                                                                  |
|------------------------|-----------------------------------------------------------------------------|
| Histórico de Revisões  | Versão: 1.0, data: 29/10/2023, descrição: Sujeito a mudanças, autor: Ana Larissa.  |
| Introdução             | Sistema desenvolvido para atender às necessidades de gerenciamento de companhias aéreas.  |
| Oportunidade de Negócio | Necessidade de um sistema abrangente e integrado para otimizar o gerenciamento de voos, aeronaves, passageiros, funcionários e bagagens. |
| Definição do Problema  | Falta de um sistema eficiente que integre todas as operações de uma companhia aérea, resultando em processos manuais demorados e riscos de erros. |
| Posição do Produto    | Oferecer uma proposta diferencial baseada na integração completa, automação de processos e monitoramento em tempo real. |
| Interessados          | Companhias aéreas, operadores de aeroportos e funcionários de companhias aéreas |
| Objetivos-Chave de Alto Nível | Eficiência operacional e satisfação do cliente |
| Objetivos do Usuário      | Cliente: Realizar check-in, adicionar voos e aeronaves, rastrear bagagem. |
| Visão Geral do Produto     | O sistema permite que usuários efetuem check-in, rastreiem bagagens, agendem voos, aloquem aeronaves e realizem manutenção eficaz. |
| Resumo das Características | Administração de clientes e funcionários, Rastreamento, Comunicação |

# Glossário
| Histórico de Revisões | Termo              | Descrição                                       | Formato              | Relacionamento com Outros Termos | Valores Válidos | Regra de Validação |
|------------------------|--------------------|-------------------------------------------------|----------------------|----------------------------------|-----------------|--------------------|
| 1.0, 2023-10-25       | Tipo de Aeronave   | Um código alfanumérico que identifica o modelo específico de uma aeronave. | Texto (A-Z, a-z, 0-9) | Relacionado a "Aeronave"       | A320, B737, B787, A350, ... | Deve ser um código alfanumérico exclusivo. |
| 1.1, 2023-10-27       | Número de Voo      | Um identificador alfanumérico único atribuído a um voo específico. | Texto (A-Z, a-z, 0-9) | -                                | AA123, DL456, UA789, ... | Deve ser único para cada voo. |

# Regras de Domínio
| Item                       | Histórico de Revisões  |  ID        | Regra                                                  | Mutabilidade              | Fonte
|----------------------------|------------------------|------------|--------------------------------------------|-----------------------------------|-----------------------------------|
| Lista de Regras            |1.1, 29/10/2023 |  R001 | O número do voo deve ser único para cada voo em uma companhia aérea. | Imutável | Regra geral do setor de companhias aéreas para evitar a duplicação de números de voos. |
| Lista de Regras            |1.1, 29/10/2023 |  R002 | A manutenção de aeronaves deve ser realizada conforme as diretrizes e os cronogramas definidos pelo fabricante da aeronave e pelas autoridades reguladoras da aviação. | Variável (para se adaptar a mudanças regulatórias).| Normas e regulamentos da indústria de aviação.