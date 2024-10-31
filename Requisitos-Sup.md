# Problema
O monitoramento diário da apresentação e postura individual dos colaboradores que interagem diretamente com o público ganha importância crescente. Empresas que prestam serviços de atendimento presencial buscam garantir que seus colaboradores estejam preparados e bem apresentados para atender a diversos clientes.

# Motivação para a Venda
No contexto atual, onde a imagem corporativa é fundamental, o acompanhamento diário dos profissionais que se preparam para o atendimento ao público torna-se um diferencial competitivo. Esse monitoramento mostra que a empresa possui processos e ferramentas que asseguram a qualidade do atendimento, além de permitir a geração de indicadores de desempenho. Disciplina e pontualidade demonstram comprometimento e preparação dos colaboradores para receber o público-alvo com excelência.

# Colaborador

## Requisitos Funcionais
- Registrar início da jornada de trabalho.
- Registrar fim da jornada de trabalho.
- Visualizar horário de entrada e saída.
- Consultar o registro de expediente (data e horário do registro, ex.: "12:00").
- Visualizar informações de cadastro.

# Supervisor

## Requisitos Funcionais
- Definir a localização de trabalho do colaborador.
- Manter dados do colaborador.
- Cadastrar a senha de acesso do colaborador.
- Acompanhar os registros e jornada:
  - Solicitar o acompanhamento do registro de expediente.
  - Visualizar uma lista de colaboradores com histórico de registros, ordenado por datas recentes e nome do colaborador, com opção para destacar algum fato observado.
  - Selecionar observações específicas na lista e registrar como "Fato Observado (FO)".
  - Avaliar Aparência Pessoal e Uniforme: excelente, ótimo, bom, normal ou ruim.
  - Avaliar Disciplina e Conduta: excelente, ótimo, bom, normal ou ruim.

# Regras de Negócio
- O registro de início e fim da jornada de trabalho só poderá ser feito se o colaborador estiver no local previamente definido pelo supervisor.

# Requisitos Não Funcionais
- Captura de coordenadas GPS para registro no banco de dados quando necessário.

# Requisitos Gerais
- Autenticação e autorização de usuários.

# Requisitos de Sistema
- Desenvolvimento em arquitetura de microserviços para atender aos módulos da plataforma dos colaboradores e supervisores.

# Tecnologias
- Java (Spring Boot)
- Typescript (Angular e Ionic)

# Protótipo
## Plataforma Móvel
[Link para Protótipo Móvel](https://app.quant-ux.com/#/test.html?h=a2aa10at2FJGngZd918Dzn5ozmy4uSkvQ826tUrSoxtemcydtADszzkvyrZm&ln=en)

## Dashboard
[Link para Dashboard](https://app.quant-ux.com/#/test.html?h=a2aa10aaWvyL2UATj4UJcvRtKoLjORp5xiHWGlMhZT3KKjOx5VBsTQpdgDEm&ln=en)
