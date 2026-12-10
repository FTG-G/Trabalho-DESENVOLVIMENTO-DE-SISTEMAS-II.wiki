Welcome to the Trabalho-DESENVOLVIMENTO-DE-SISTEMAS-II wiki!
# TG1 – Cenário de Negócio, Concepção e Modelo de Casos de Uso

**Projeto:** BiGo – Aplicativo de aluguel de bicicletas compartilhadas

---

## 1. Cenário de Negócio

### Problema

Em grandes cidades, o deslocamento de curtas e médias distâncias é lento, caro e poluente. Muitas pessoas gostariam de usar bicicleta, mas enfrentam obstáculos: não possuem uma, temem furtos ou só precisam dela em trechos específicos do trajeto.

Os serviços de bicicleta compartilhada existentes costumam apresentar problemas recorrentes: dificuldade de saber onde há bicicletas disponíveis, bicicletas com defeito que continuam listadas, processos de desbloqueio e pagamento confusos e pouca transparência nas tarifas. Isso representa uma **oportunidade** de oferecer um serviço mais confiável, simples e integrado à rotina urbana.

### Razão

- **Mobilidade:** reduz o tempo e o custo em trajetos curtos e complementa o transporte público ("última milha").
- **Sustentabilidade:** substitui viagens de carro e moto, reduzindo emissões e congestionamento.
- **Saúde:** incentiva a atividade física no dia a dia.
- **Negócio:** modelo de receita recorrente (planos e tarifas por uso), com possibilidade de parcerias com prefeituras, empresas e universidades.
- **Tecnologia:** a popularização de smartphones, GPS, QR Code e pagamentos digitais viabiliza um serviço totalmente autoatendido, sem necessidade de atendentes nas estações.

### Descrição

O **BiGo** é um sistema composto por um aplicativo móvel para os ciclistas e um painel web administrativo para a operadora do serviço. Pelo aplicativo, o usuário localiza bicicletas próximas, reserva, desbloqueia via QR Code, pedala e devolve em qualquer estação, com cobrança automática pelo tempo de uso. Pelo painel web, a operadora gerencia estações, frota, tarifas e manutenção, e acompanha indicadores de uso.

**Principais funcionalidades:** cadastro e login; mapa de estações com disponibilidade em tempo real; reserva; desbloqueio por QR Code; cronômetro e cobrança do aluguel; devolução; histórico; reporte de defeitos; gestão de frota e manutenção; relatórios.

### Clientes, usuários e demais envolvidos

| Papel | Quem são | Interesse / Impacto |
|---|---|---|
| **Cliente** | Empresa operadora do serviço | Redução de custos operacionais |
| **Usuário primário** | Ciclistas | Alugar bicicletas de forma rápida e segura |
| **Usuário administrativo** | Operadores/gestores do serviço | Gerir estações, frota, tarifas e relatórios |
| **Usuário de suporte** | Equipe de manutenção | Receber chamados, consertar e liberar bicicletas |
| **Sistemas externos** | Gateway de pagamento, serviço de mapas/GPS, serviço de notificações | Integrações necessárias ao funcionamento |


### Principais critérios de qualidade


| Critério | Justificativa no contexto do BiGo |
|---|---|
| **Usabilidade** | O usuário precisa alugar uma bicicleta em poucos toques, na rua, muitas vezes com pressa e sob sol ou chuva. |
| **Confiabilidade / Disponibilidade** | O sistema deve estar no ar quando o usuário estiver na estação; falhas impedem o uso e geram prejuízo. |
| **Desempenho** | Mapa e desbloqueio devem responder em poucos segundos; a disponibilidade das bicicletas deve ser atualizada em quase tempo real. |
| **Segurança** | Proteção de dados pessoais e de pagamento (LGPD, tokenização de cartão), autenticação segura e prevenção de fraudes e furtos. |
| **Precisão** | Cálculo correto do tempo de uso e do valor cobrado; localização confiável das bicicletas. |
| **Portabilidade / Compatibilidade** | O aplicativo deve funcionar em Android e iOS e em diferentes tamanhos de tela. |
| **Manutenibilidade** | Facilitar a inclusão de novas estações, planos de preço e integrações. |
| **Escalabilidade** | Suportar picos de uso (horários de rush, fins de semana) e crescimento da frota. |

---

## 2 Modelo de Casos de Uso

### Atores

| Ator | Tipo | Descrição |
|---|---|---|
| **Ciclista** | Primário | Pessoa cadastrada que aluga e utiliza as bicicletas. |
| **Operador** | Primário | Funcionário da operadora que administra o serviço pelo painel web. |
| **Gateway de Pagamento** | Secundário (sistema externo) | Processa cobranças e estornos. |

### Casos de uso por ator

**Ciclista**

| Caso de uso |
|---|
|Cadastrar-se e autenticar-se |
|Localizar estações e bicicletas disponíveis |
|Reservar bicicleta |
|Iniciar aluguel (desbloquear bicicleta) |
|Devolver bicicleta e encerrar aluguel |
|Gerenciar formas de pagamento |
|Consultar histórico e recibos |
|Reportar problema na bicicleta |

**Operador**

|Caso de uso |
|---|
|Gerenciar estações e bicicletas |
|Definir planos e tarifas |
|Gerar relatórios |
|Atender solicitações e bloquear usuários |


### Descrição resumida dos casos de uso

|Caso de uso | Descrição resumida |
|---|---|
|Cadastrar-se e autenticar-se | O ciclista cria uma conta com dados pessoais e documento, confirma e-mail/telefone e acessa o app com login e senha. |
|Localizar estações e bicicletas | O ciclista visualiza no mapa as estações próximas, a quantidade de bicicletas e de vagas livres em tempo real. |
|Reservar bicicleta | O ciclista reserva uma bicicleta por tempo limitado para garantir a retirada. |
|Iniciar aluguel | O ciclista escaneia o QR Code da bicicleta; o sistema valida a conta e o pagamento, destranca a bicicleta e inicia a contagem do tempo. |
|Devolver bicicleta | O ciclista trava a bicicleta em uma vaga livre; o sistema confirma a devolução, encerra o aluguel e calcula o valor. |
|Gerenciar formas de pagamento | O ciclista cadastra, edita e remove cartões ou outros meios de pagamento. |
|Consultar histórico e recibos | O ciclista vê aluguéis anteriores, trajetos, tempo, valores e baixa recibos. |
|Reportar problema | O ciclista informa defeito (pneu, freio, trava etc.) ou roubo; a bicicleta é marcada como indisponível e um chamado é aberto. |
|Gerenciar estações e bicicletas | O operador cadastra, edita, ativa e desativa estações e bicicletas. |
|Definir planos e tarifas | O operador cria planos (avulso, diário, mensal) e regras de cobrança, incluindo multas. |
|Acompanhar frota e relatórios | O operador visualiza a localização e o status da frota e emite relatórios de uso e receita. |
|Atender solicitações e bloquear usuários | O operador trata reclamações, estornos e bloqueia contas em caso de fraude ou uso indevido. |
|Consultar chamados de manutenção | O técnico vê a fila de bicicletas com problemas, priorizadas por gravidade e localização. |
|Registrar manutenção e liberar bicicleta | O técnico registra o serviço realizado e devolve a bicicleta ao status "disponível". |

### Caso de uso crítico – Iniciar aluguel

| Campo | Descrição |
|---|---|
| **Nome** | Iniciar aluguel (desbloquear bicicleta) |
| **Ator principal** | Ciclista |
| **Atores secundários** | Gateway de Pagamento |
| **Meta do usuário** | Retirar uma bicicleta e começar a pedalar o mais rápido possível. |
| **Prioridade** | Alta (crítico) |
| **Pré-condições** | 1. O ciclista está autenticado no aplicativo. <br> 2. O ciclista possui forma de pagamento válida cadastrada. <br> 3. O ciclista não possui aluguel em andamento nem pendência financeira. <br> 4. O aplicativo tem acesso à internet e à localização do aparelho. |
| **Gatilho** | O ciclista seleciona "Alugar" e escaneia o QR Code de uma bicicleta (ou usa a reserva feita no UC03). |
| **Pós-condições (sucesso)** | 1. A bicicleta está destravada e vinculada ao ciclista. <br> 2. O aluguel foi registrado com data, hora e estação de origem. <br> 3. A bicicleta consta como "em uso" e a vaga é liberada. <br> 4. A contagem de tempo e o valor parcial estão visíveis no app. |
| **Pós-condições (falha)** | A bicicleta permanece travada e disponível; nenhum aluguel é criado; nenhuma cobrança é efetuada. |

**Fluxo principal**

1. O ciclista abre o aplicativo e seleciona a opção "Alugar".
2. O ciclista escaneia o QR Code da bicicleta.
4. O sistema identifica a bicicleta e verifica que ela está disponível (ou reservada para este ciclista).
5. O sistema verifica a conta do ciclista (sem aluguel em andamento, sem bloqueio ou pendência).
6. O sistema verifica com o Gateway de Pagamento se a forma de pagamento é válida e faz uma **pré-autorização** do valor mínimo.
7. O Gateway de Pagamento confirma a pré-autorização.
8. O sistema envia o comando de destravar à bicicleta.
9. A bicicleta confirma o destravamento.
10. O sistema cria o registro do aluguel (ciclista, bicicleta, estação de origem, data e hora de início) e altera o status da bicicleta para "em uso".
11. O sistema exibe a tela de aluguel em andamento com cronômetro, valor parcial e botão "Reportar problema".
12. O caso de uso termina.

**Fluxos alternativos**

- QR Code ilegível: o ciclista informa manualmente o código numérico impresso na bicicleta e o fluxo retorna ao passo 4.
- Lanterna/câmera indisponível: o sistema oferece a digitação do código (como em A2).

**Regras de negócio relacionadas**

- Cada ciclista só pode ter um aluguel ativo por vez.
- A pré-autorização de pagamento é liberada ao final do aluguel, quando é feita a cobrança do valor real.
- A reserva expira em 10 minutos; após isso, a bicicleta volta a ficar disponível.

**Requisitos não funcionais**

- O desbloqueio (do escaneamento à confirmação) deve ocorrer em **até 5 segundos** em condições normais de rede.
- Dados de cartão não são armazenados pelo sistema; apenas tokens fornecidos pelo gateway.
- A comunicação entre aplicativo, servidor e bicicleta deve ser criptografada.

### Diagrama de casos de uso:


```mermaid
flowchart LR
    C(["👤 Ciclista"])
    O(["👤 Operador"])
    G(["⚙️ Gateway de Pagamento"])

    subgraph BiGo["Sistema BiGo"]
        UC01(["Cadastrar-se e autenticar-se"])
        UC02(["Localizar estações e bicicletas"])
        UC03(["Reservar bicicleta"])
        UC04(["Iniciar aluguel"])
        UC05(["Devolver bicicleta"])
        UC06(["Gerenciar formas de pagamento"])
        UC07(["Consultar histórico e recibos"])
        UC08(["Reportar problema"])
        UC09(["Gerenciar estações e bicicletas"])
        UC10(["Definir planos e tarifas"])
        UC11(["Acompanhar frota e relatórios"])
        UC12(["Atender solicitações e bloquear usuários"])
        VP(["Validar pagamento"])
    end

    C --- UC01 & UC02 & UC03 & UC04 & UC05 & UC06 & UC07 & UC08
    O --- UC09 & UC10 & UC11 & UC12

    UC04 -. "«include»" .-> UC01
    UC05 -. "«include»" .-> VP
    UC03 -. "«include»" .-> UC02
    UC03 -. "«extend»" .-> UC04
    VP --- G
```

# Trabalho-DESENVOLVIMENTO-DE-SISTEMAS-II
Projeto de DESENVOLVIMENTO DE SISTEMAS II
# TG2 – Modelagem de Negócio e Prototipação

---

## 1. Modelo de Domínio

### Diagrama de classes conceitual

```mermaid
classDiagram
    direction LR

    class Usuario {
        <<abstract>>
        nome
        email
        telefone
        senha
        status
    }
    class Ciclista {
        cpf
        dataCadastro
        situacao
    }
    class Operador
    class Tecnico {
        matricula
    }

    class Estacao {
        nome
        endereco
        latitude
        longitude
        capacidade
        situacao
    }
    class Vaga {
        numero
        ocupada
    }
    class ModeloBicicleta {
        nome
        fabricante
        tipo
    }
    class Bicicleta {
        codigoQR
        situacao
    }
    class Reserva {
        dataHoraInicio
        dataHoraExpiracao
        situacao
    }
    class Aluguel {
        dataHoraInicio
        dataHoraFim
        distanciaKm
        valorTotal
        situacao
    }
    class Pagamento {
        valor
        dataHora
        situacao
        tokenTransacao
    }
    class FormaPagamento {
        bandeira
        finalCartao
        tokenGateway
        principal
    }
    class Plano {
        nome
        tipo
        valorBase
    }
    class Tarifa {
        valorDesbloqueio
        valorPorMinuto
        vigenciaInicio
        vigenciaFim
    }
    class Assinatura {
        dataInicio
        dataFim
        situacao
    }
    class ProblemaReportado {
        tipo
        descricao
        dataHora
        foto
    }
    class ChamadoManutencao {
        prioridade
        dataAbertura
        situacao
    }
    class RegistroManutencao {
        servicoRealizado
        dataConclusao
    }
    class Multa {
        motivo
        valor
    }

    Usuario <|-- Ciclista
    Usuario <|-- Operador
    Usuario <|-- Tecnico

    Estacao "1" *-- "1..*" Vaga : possui
    Vaga "0..1" --> "0..1" Bicicleta : abriga
    Bicicleta "*" --> "1" ModeloBicicleta : é do modelo
    Bicicleta "*" --> "0..1" Estacao : está em

    Ciclista "1" --> "*" Reserva : faz
    Reserva "*" --> "1" Bicicleta : reserva
    Ciclista "1" --> "*" Aluguel : realiza
    Aluguel "*" --> "1" Bicicleta : usa
    Aluguel "*" --> "1" Estacao : retirada em
    Aluguel "*" --> "0..1" Estacao : devolução em
    Aluguel "0..1" --> "0..1" Reserva : originado de

    Aluguel "1" --> "*" Pagamento : gera
    Ciclista "1" --> "*" FormaPagamento : cadastra
    Pagamento "*" --> "1" FormaPagamento : usa
    Aluguel "*" --> "0..*" Multa : pode gerar

    Ciclista "1" --> "*" Assinatura : contrata
    Assinatura "*" --> "1" Plano : de
    Plano "1" --> "1..*" Tarifa : define
    Aluguel "*" --> "1" Tarifa : cobrado conforme

    Operador "1" --> "*" Plano : administra
    Ciclista "1" --> "*" ProblemaReportado : reporta
    ProblemaReportado "*" --> "1" Bicicleta : sobre
    ProblemaReportado "1" --> "0..1" ChamadoManutencao : origina
    ChamadoManutencao "*" --> "1" Bicicleta : refere-se a
    Tecnico "1" --> "*" ChamadoManutencao : atende
    ChamadoManutencao "1" --> "0..1" RegistroManutencao : encerrado por
```

### Como a modelagem foi realizada


**1. A partir dos casos de uso (TG1).** Partimos dos 14 casos de uso e analisamos os substantivos presentes nas descrições. Daí surgiram os conceitos, atributos e associações:

| Caso de uso | Conceitos que originou |
|---|---|
| Cadastrar-se | Ciclista, Usuario |
| Localizar estações | Estacao, Vaga, Bicicleta |
| Reservar bicicleta | Reserva |
| Iniciar aluguel | Aluguel, Pagamento, FormaPagamento |
| Devolver bicicleta | Aluguel (estação de devolução), Multa |
| Gerenciar formas de pagamento | FormaPagamento |
| Reportar problema | ProblemaReportado, ChamadoManutencao |
| Estações, planos e tarifas | Estacao, Plano, Tarifa |
| Manutenção | Tecnico, RegistroManutencao |


---

### 2. Navegabilidade

```mermaid
flowchart TD
    A[01 Login] -->|Criar conta| B[02 Cadastro]
    B -->|Cadastrar| C
    A -->|Entrar| C[03 Mapa de estações]

    C -->|Selecionar estação| D[04 Detalhe da estação]
    C -->|Escanear QR e alugar| E[05 Escanear QR]
    D -->|Reservar / Alugar agora| E
    E -->|QR lido| F[06 Confirmar aluguel]
    F -->|Destravar bicicleta| G[07 Aluguel em andamento]
    G -->|Reportar problema| J[10 Reportar problema]
    G -->|Devolver bicicleta| H[08 Devolução concluída]
    J --> G
    H -->|Concluir| C

    C -->|Aba Histórico| I[09 Histórico]
    C -->|Aba Perfil| K[11 Formas de pagamento]
    F -->|Trocar pagamento| K
    I -->|Voltar| C
    K -->|Voltar| C
```

# Trabalho-DESENVOLVIMENTO-DE-SISTEMAS-II
Projeto de DESENVOLVIMENTO DE SISTEMAS II
# TG3 – Levantamento e Especificação de Requisitos (Especificação Suplementar)



## Levantamento de Requisitos

O levantamento foi organizado em duas etapas, conforme a orientação de coleta colaborativa:

- **Análise dos artefatos:** leitura do cenário de negócio, critérios de qualidade, dos casos de uso, do modelo de domínio e dos protótipos de tela.
- **Reunião de consolidação:** o grupo reúne as listas, elimina duplicidades, discute divergências e define prioridade e redação final de cada requisito.

### Requisitos derivados dos artefatos

| **Aartefato**            | **Observação**                                                                          |
|----------------------------------|---------------------------------------------------------------------------------------------------------------|
| TG1 – Problema                   | Dificuldade de saber onde há bicicletas disponíveis                                                           |
| TG1 – Problema                   | Bicicletas com defeito continuam listadas                                                                     |
| TG1 – Problema                   | Desbloqueio e pagamento confusos; tarifas pouco transparentes                                                 |
| TG1 – Stakeholders               | Operadora, ciclistas, técnicos, gateway de pagamento, mapas e notificações                                    |
| TG1 – Critérios de qualidade     | Usabilidade, confiabilidade, desempenho, segurança, precisão, portabilidade, manutenibilidade, escalabilidade | 
| TG1 – Casos de uso (UC01 a UC14) | Metas dos atores e fluxos alternativos e de exceção (especialmente UC04)                                      | 
| TG1 – UC04                       | Regras RN01 a RN04 e requisitos não funcionais associados (5 s, tokens, criptografia)                         | 
| TG2 – Modelo de domínio          | Multiplicidades, estados e vigência de tarifas                                                                | 
| TG2 – Protótipos                 | Telas e elementos de interface (QR Code, cronômetro, avaliação, recibo)                                       | 
| TG1 – Qualidade (LGPD)           | Proteção de dados pessoais e de pagamento                                                                     |


## Funcional

### Casos de uso resumidos

| **Caso de uso**                          | **Descrição resumida**                                                                                   | **Ator**                       |
|------------------------------------------|----------------------------------------------------------------------------------------------------------|--------------------------------|
| Cadastrar-se e autenticar-se             | Cria a conta com dados pessoais, confirma e-mail ou telefone e acessa o app.                             | Ciclista                       |
| Localizar estações e bicicletas          | Mostra no mapa as estações próximas e a disponibilidade de bicicletas e vagas em tempo real.             | Ciclista                       |
| Reservar bicicleta                       | Garante uma bicicleta por tempo limitado (10 min).                                                       | Ciclista                       |
| Iniciar aluguel (desbloquear)            | Lê o QR Code, valida conta e pagamento, destrava a bicicleta e inicia a contagem do tempo. Caso crítico. | Ciclista; Gateway de Pagamento |
| Devolver bicicleta                       | Trava a bicicleta em vaga livre, encerra o aluguel e calcula o valor.                                    | Ciclista; Gateway de Pagamento |
| Gerenciar formas de pagamento            | Cadastra, edita e remove cartões.                                                                        | Ciclista; Gateway de Pagamento |
| Consultar histórico e recibos            | Lista aluguéis anteriores e permite baixar recibos.                                                      | Ciclista                       |
| Reportar problema                        | Registra defeito, roubo ou perda; marca a bicicleta como indisponível e abre chamado.                    | Ciclista                       |
| Gerenciar estações e bicicletas          | Cadastra, edita, ativa e desativa estações, vagas e bicicletas.                                          | Operador                       |
| Definir planos e tarifas                 | Cria planos e regras de cobrança, incluindo multas.                                                      | Operador                       |
| Acompanhar frota e relatórios            | Mostra localização e status da frota e emite relatórios de uso e receita.                                | Operador                       |
| Atender solicitações e bloquear usuários | Trata reclamações e estornos; bloqueia contas em caso de fraude ou uso indevido.                         | Operador                       |
| Consultar chamados de manutenção         | Exibe a fila de chamados priorizada por gravidade e localização.                                         | Técnico                        |
| Registrar manutenção e liberar bicicleta | Registra o serviço realizado e devolve a bicicleta ao status disponível.                                 | Técnico                        |

### Requisitos funcionais

|**Requisito**                                                                                                                                                            | **Prioridade** |
|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------|----------------|
| O sistema deve permitir o cadastro de ciclistas com nome, CPF, telefone, e-mail e senha, exigindo aceite dos Termos de Uso e da política de privacidade.                 |Essencial      |
| O sistema deve confirmar o e-mail ou telefone do ciclista por código de verificação antes de liberar o aluguel.                                                          |Essencial      |
| O sistema deve autenticar usuários por e-mail e senha e oferecer recuperação de senha.                                                                                   | Essencial      |
| O sistema deve exibir em mapa as estações próximas, com a quantidade de bicicletas disponíveis e de vagas livres, atualizada em tempo real.                              | Essencial      |
| O sistema deve permitir buscar estações por endereço ou nome e consultar os detalhes de uma estação, incluindo a lista de bicicletas disponíveis.                        | Importante     |
| O sistema deve permitir reservar uma bicicleta por 10 minutos, cancelar a reserva e expirá-la automaticamente ao fim do prazo.                                           | Importante     |
| O sistema deve permitir iniciar o aluguel pela leitura do QR Code da bicicleta, com opção de digitar o código manualmente ou usar uma reserva ativa.                     | Essencial      |
| Antes de destravar, o sistema deve validar a disponibilidade da bicicleta, a inexistência de aluguel ativo, de pendência financeira ou de bloqueio na conta do ciclista. | Essencial      |
| O sistema deve solicitar ao gateway uma pré-autorização do valor mínimo antes de destravar a bicicleta e exibir o resumo de tarifa e pagamento para confirmação.         | Essencial      |
| Durante o aluguel, o sistema deve exibir cronômetro, valor parcial e distância percorrida.                                                                               | Importante     |
| O sistema deve permitir a devolução em vaga livre de uma estação, confirmar o travamento e encerrar o aluguel.                                                           | Essencial      |
| Ao encerrar o aluguel, o sistema deve calcular o valor, efetuar a cobrança, liberar a pré-autorização e gerar o recibo.                                                  | Essencial      |
| O sistema deve permitir que o ciclista avalie a experiência após a devolução.                                                                                            | Desejável      |
| O sistema deve permitir cadastrar, definir como principal, editar e remover formas de pagamento, armazenando apenas tokens do gateway.                                   | Essencial      |
| O sistema deve permitir consultar o histórico de aluguéis, filtrar por período e baixar recibos.                                                                         | Importante     |
|  sistema deve permitir reportar problema (tipo, descrição e foto), marcar a bicicleta como indisponível e abrir chamado de manutenção automaticamente.                  | Essencial      |
| O sistema deve permitir ao operador cadastrar, editar, ativar e desativar estações, vagas e bicicletas.                                                                  | Essencial      |
| O sistema deve permitir ao operador criar planos e tarifas com período de vigência e definir multas.                                                                     | Essencial      |
| O sistema deve exibir ao operador o status e a localização da frota e emitir relatórios de uso e receita por período.                                                    | Importante     |
| O sistema deve permitir ao operador bloquear e desbloquear contas e registrar estornos com motivo.                                                                       | Importante     |
| O sistema deve exibir ao técnico a fila de chamados de manutenção, ordenada por prioridade e localização.                                                                | Importante     |
| O sistema deve permitir ao técnico registrar o serviço realizado e liberar a bicicleta para uso.                                                                         | Essencial      |
| O sistema deve enviar notificações ao ciclista sobre reserva prestes a expirar, aluguel encerrado, cobrança e pendências.                                                | Desejável      |

## Segurança

- Toda utilização do aplicativo e do painel administrativo requer autenticação do usuário.
- Os usuários Operador e Técnico devem alterar a senha de acesso ao sistema a cada 90 dias. Para o Ciclista, a troca não é obrigatória, mas deve ser incentivada. (Proposta)
- O acesso deve ser controlado por perfil: o ciclista acessa apenas os próprios dados; o operador e o técnico acessam apenas as funções do seu perfil.
- O tratamento de dados pessoais deve seguir a LGPD: consentimento explícito, finalidade declarada, possibilidade de consultar, exportar e excluir os dados, e coleta da localização somente com permissão do usuário.
- Ações administrativas (alteração de tarifas, bloqueios, estornos, alteração de frota) devem gerar registro de auditoria com usuário, data e hora.
- O sistema deve ter mecanismos de prevenção a fraudes, como limitar a um aluguel ativo por ciclista e alertar o operador sobre aluguéis com duração anormal.

## Usabilidade

### Fatores Humanos

O ciclista usa o aplicativo na rua, em pé ao lado da bicicleta, sob sol forte ou chuva, muitas vezes com pressa e com uma das mãos ocupada. Dessa forma:

Velocidade, facilidade e processamento isento de erros são de importância primordial no desbloqueio e na devolução, pois o ciclista quer começar e terminar o trajeto rapidamente, senão perceberá de forma negativa a experiência com o serviço.


### Acessibilidade e Documentação

- O aplicativo deve seguir incluindo compatibilidade com leitores de tela e respeito ao tamanho de fonte definido no aparelho.
- O aplicativo e o painel devem estar em português do Brasil.
- Um operador novo deve conseguir executar as tarefas básicas do painel.

## Confiabilidade

### Disponibilidade

- O sistema deve ter disponibilidade mínima ao mês, com atenção especial aos horários de pico (6h às 10h e 17h às 21h). 
- Os dados devem ter backup diário, com perda máxima aceitável de 1 hora e tempo máximo de recuperação de 4 horas .


## Desempenho

Conforme mencionado em fatores humanos, os ciclistas querem começar a pedalar muito rapidamente. Um gargalo em potencial é a pré-autorização externa de pagamento. As metas iniciais, a serem validadas com o cliente, são:

- O mapa deve carregar em até 3 segundos, e mudanças de disponibilidade de bicicletas devem aparecer para o usuário em até 10 segundos.
- O sistema deve suportar 2.000 ciclistas conectados simultaneamente e 100 desbloqueios por minuto no pico, com possibilidade de crescimento.
- Os relatórios do painel devem ser gerados em até 10 segundos para um período de 30 dias.


## Restrições e Interfaces

- Os pagamentos devem ser processados por gateway certificado PCI DSS, de forma que o sistema não trate dados completos de cartão.
- Interfaces externas: gateway de pagamento, serviço de mapas e geolocalização, serviço de notificações e-mail/SMS, e dispositivo de trava das bicicletas (protocolo de comunicação a definir).
- O aplicativo deve atender às políticas de publicação das lojas Google Play e Apple App Store.

## Regras de Negócio

|**Regra de negócio**                                                                                                                                                                                              |
|-------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| Cada ciclista só pode ter um aluguel ativo por vez.                                                                                                                                                               |
| A pré-autorização é liberada ao final do aluguel, quando é feita a cobrança do valor real.                                                                                                                        |
| A reserva expira em 10 minutos; após isso, a bicicleta volta a ficar disponível.                                                                                                                                  |
| Bicicletas com situação “em manutenção” ou “bloqueada” não podem ser reservadas nem destravadas.                                                                                                                  |
| O aluguel é cobrado pela tarifa vigente no momento do início.                                                                                                                                                     |
| O valor do aluguel é a soma do valor de desbloqueio com o valor por minuto multiplicado pelos minutos de uso, com a fração de minuto arredondada para cima. Exemplo do protótipo: R$ 3,00 + R$ 0,20 por minuto. |
| A devolução só é válida em vaga livre de estação ativa. Devolução fora de estação gera multa, conforme regra definida pelo operador.                                                                             |
| Ciclista com pendência financeira ou conta bloqueada não pode iniciar aluguel.                                                                                                                                    |
| O relato de defeito marca a bicicleta como indisponível e abre chamado de manutenção; o relato de roubo ou perda bloqueia a bicicleta e notifica o operador.                                                      |
| Uma bicicleta em manutenção só volta a ficar disponível após o registro do serviço pelo técnico.                                                                                                                  |
| Alterações de tarifa não afetam aluguéis em andamento nem já concluídos.                                                                                                                                          |
| O cadastro exige CPF válido e único e e-mail único. A idade mínima para cadastro é de 18 anos.                                                                                                                    |
| Dados de cartão são mantidos somente como token do gateway.                                                                                                                                                       |
| Estornos só podem ser feitos por operador, com registro do motivo.                                                                                                                                                |
| Cada ciclista pode ter no máximo uma reserva ativa por vez.                                                                                                                                                       |
| Aluguel ativo por mais de 24 horas gera alerta ao operador e pode ser tratado como possível perda ou roubo da bicicleta.                                                                                          |

# Trabalho-DESENVOLVIMENTO-DE-SISTEMAS-II
Projeto de DESENVOLVIMENTO DE SISTEMAS II
# TG4 – Diagrama de Sequência de Projeto e Padrões GRASP


## 1. Escopo

O caso de uso escolhido é o Iniciar aluguel (desbloquear bicicleta), definido no TG1 como o caso de uso crítico do sistema. O diagrama de sequência de projeto detalha a operação de sistema iniciarAluguel, ciclistaId, codigoQR, que o aplicativo dispara depois que o ciclista escaneia o QR Code.

|Situação |
|---|
| Bicicleta indisponível |
| Pendência, bloqueio ou aluguel já em andamento |
| Pagamento recusado ou falha no gateway |
| Falha no destravamento |

Os nomes das classes de domínio (`Ciclista`, `Bicicleta`, `Aluguel`, `Tarifa`, `FormaPagamento`) vêm do modelo de domínio do TG2. As demais classes (controlador, repositórios e serviços de integração) são classes de projeto, criadas para aplicar os padrões GRASP.

---

## 2. Diagrama de sequência de projeto

```mermaid
classDiagram
    direction LR

    class IniciarAluguelController {
        +iniciarAluguel(ciclistaId, codigoQR) DadosAluguel
    }

    class Ciclista {
        -situacao
        -formasPagamento
        -alugueis
        +verificarPodeAlugar()
        +obterFormaPagamentoPrincipal() FormaPagamento
        +iniciarAluguel(bicicleta, tarifa, autorizacao) Aluguel
    }
    class Bicicleta {
        -codigoQR
        -situacao
        +verificarDisponibilidadePara(ciclista)
        +retirar()
        +marcarSuspeitaDefeito()
    }
    class Aluguel {
        -dataHoraInicio
        -autorizacao
        -situacao
        +Aluguel(ciclista, bicicleta, tarifa, autorizacao)
    }
    class Tarifa {
        -valorDesbloqueio
        -valorPorMinuto
        +valorPreAutorizacao() Dinheiro
    }
    class FormaPagamento {
        -token
        -principal
    }

    class GatewayPagamento {
        <<interface>>
        +preAutorizar(forma, valor) Autorizacao
        +cancelarPreAutorizacao(autorizacao)
    }
    class GatewayPagamentoAdapter
    class ServicoTrava {
        <<interface>>
        +destravar(bicicleta) Confirmacao
    }
    class ServicoTravaAdapter

    class RepositorioCiclista {
        <<interface>>
        +buscarPorId(id) Ciclista
    }
    class RepositorioBicicleta {
        <<interface>>
        +buscarPorCodigoQR(codigo) Bicicleta
        +salvar(bicicleta)
    }
    class RepositorioTarifa {
        <<interface>>
        +obterVigente(dataHora) Tarifa
    }
    class RepositorioAluguel {
        <<interface>>
        +salvar(aluguel)
    }

    IniciarAluguelController ..> RepositorioCiclista
    IniciarAluguelController ..> RepositorioBicicleta
    IniciarAluguelController ..> RepositorioTarifa
    IniciarAluguelController ..> RepositorioAluguel
    IniciarAluguelController ..> GatewayPagamento
    IniciarAluguelController ..> ServicoTrava
    IniciarAluguelController ..> Ciclista
    IniciarAluguelController ..> Bicicleta

    Ciclista "1" o-- "*" Aluguel
    Ciclista "1" o-- "*" FormaPagamento
    Aluguel "*" --> "1" Bicicleta
    Aluguel "*" --> "1" Tarifa
    GatewayPagamento <|.. GatewayPagamentoAdapter
    ServicoTrava <|.. ServicoTravaAdapter
```
---

## 4. Aplicação dos padrões GRASP


| Padrão GRASP | Onde foi aplicado | Responsável |
|---|---|---|
| **Controller** | Coordenação da operação `iniciarAluguel` | `IniciarAluguelController` |
| **Information Expert** | Validar se o ciclista pode alugar; validar disponibilidade; fornecer forma de pagamento; calcular valor de pré-autorização | `Ciclista`, `Bicicleta`, `Tarifa` |
| **Creator** | Criação do `Aluguel` | `Ciclista` |
| **Low Coupling** | Aplicativo e controlador dependem de interfaces, e o domínio não conhece infraestrutura | Controlador, repositórios, interfaces |
| **High Cohesion** | Cada classe com responsabilidades de um só assunto | Todas as classes |
| **Polymorphism** | Variações de gateway de pagamento e de comunicação com a trava | `GatewayPagamento`, `ServicoTrava` |
| **Pure Fabrication** | Repositórios e adaptadores, que não existem no domínio | `Repositorio*`, `*Adapter` |
| **Indirection** | Intermediários entre o sistema e o gateway, a trava e o banco de dados | Interfaces e adaptadores |
| **Protected Variations** | Proteção contra mudança de fornecedor de pagamento, protocolo da trava e regras de tarifa | Interfaces estáveis |


#### Controller

- **Como foi aplicado:** o `IniciarAluguelController` recebe a operação de sistema `iniciarAluguel` vinda do aplicativo e coordena o fluxo: busca os objetos, chama as validações, aciona o pagamento e a trava e persiste o resultado. É um **controlador de caso de uso**, ou seja, trata todos os eventos de sistema de um mesmo caso de uso (UC04).

#### Especialista na Informação

- **Como foi aplicado:**
  - `Ciclista` conhece suas pendências, seu bloqueio, seus aluguéis e suas formas de pagamento. Por isso é ele quem responde `verificarPodeAlugar()` (regras RN01 e RN08) e `obterFormaPagamentoPrincipal()`.
  - `Bicicleta` conhece sua situação e sua reserva. Por isso responde `verificarDisponibilidadePara(ciclista)` (regra RN04) e executa `retirar()`, que muda o próprio estado para "em uso".
  - `Tarifa` conhece os valores. Por isso calcula `valorPreAutorizacao()`, em vez de o controlador buscar valores soltos e fazer contas.


#### Creator

- **Como foi aplicado:** o `Aluguel` é criado pelo `Ciclista` (`iniciarAluguel`), conforme a mensagem `new Aluguel(...)` do diagrama.


#### Baixo Acoplamento

- **Como foi aplicado:**
  - O controlador depende de **interfaces** (`GatewayPagamento`, `ServicoTrava`, repositórios), não de classes concretas.
  - As classes de domínio (`Ciclista`, `Bicicleta`, `Aluguel`, `Tarifa`) não conhecem banco de dados, HTTP, nem o protocolo da trava.
  - `Ciclista` conversa com `Aluguel` e `Bicicleta`, que já são seus colaboradores no modelo de domínio, sem criar novas dependências.


#### Alta Coesão

- **Como foi aplicado:** cada classe tem responsabilidades de um só assunto:
  - `IniciarAluguelController`: coordenar o caso de uso.
  - `Ciclista`: regras sobre o ciclista e seus aluguéis.
  - `Bicicleta`: situação e disponibilidade da bicicleta.
  - `GatewayPagamento`: somente pagamento.

#### Polimorfismo

- **Como foi aplicado:** `GatewayPagamento` e `ServicoTrava` são interfaces com implementações intercambiáveis (por exemplo, `GatewayPagamentoAdapter` para o fornecedor real e uma versão simulada para testes; `ServicoTravaAdapter` para o protocolo escolhido).
- **Por quê:** o comportamento muda conforme o fornecedor ou o ambiente, e o polimorfismo permite que o controlador chame `preAutorizar(...)` ou `destravar(...)` da mesma forma, sem `if` ou `switch` para cada alternativa. Trocar de fornecedor passa a ser criar uma nova implementação, e não modificar o controlador.

#### Fabricação Pura

- **Como foi aplicado:** `IniciarAluguelController`, os repositórios (`RepositorioCiclista`, `RepositorioBicicleta`, `RepositorioTarifa`, `RepositorioAluguel`) e os adaptadores (`GatewayPagamentoAdapter`, `ServicoTravaAdapter`) **não existem no domínio do negócio**; foram inventados para o projeto.


#### Indireção

- **Como foi aplicado:** os repositórios fazem a mediação entre o domínio e o banco de dados, o `GatewayPagamentoAdapter` entre o sistema e o serviço de pagamento e o `ServicoTravaAdapter` entre o sistema e o dispositivo físico da bicicleta.

#### Variações Protegidas

- **Como foi aplicado:** os pontos de instabilidade identificados foram protegidos por interfaces estáveis:

| Ponto de variação | Proteção |
|---|---|
| Fornecedor do gateway de pagamento | Interface `GatewayPagamento` |
| Protocolo de comunicação com a trava (ainda indefinido, ver TG3) | Interface `ServicoTrava` |
| Forma de persistência | Interfaces `Repositorio*` |
| Valores e vigência de tarifas | Objeto `Tarifa` obtido por `RepositorioTarifa.obterVigente` (RN05, RN11) |

# TG6 - Descrição da arquitetura do sistema

## 1. Objetivo e arquitetura escolhida

Esta TG descreve a arquitetura lógica do BiGo por meio de um diagrama de pacotes. A proposta adota a **Arquitetura Limpa (Clean Architecture)**, organizada em camadas com dependências apontando para as regras centrais do negócio.

O sistema é tratado como um **monólito modular**: os módulos de aplicação têm responsabilidades bem delimitadas, mas não são considerados serviços independentes nem exigem implantação distribuída. As TG1–TG5 identificam um único sistema BiGo e suas integrações externas, sem requisitos que determinem a divisão em microsserviços.

Essa escolha mantém simples a implantação e a consistência das operações críticas (como pré-autorizar o pagamento, destravar a bicicleta e registrar o aluguel), enquanto portas e adaptadores isolam fornecedores externos e tecnologias de persistência.

## 2. Diagrama de pacotes

O diagrama apresenta as dependências estruturais entre pacotes. As setas indicam para onde o código depende; o fluxo de execução em tempo de operação pode atravessar as portas no sentido inverso.

```mermaid
flowchart LR
    subgraph Apresentacao["«package» Apresentação"]
        App["Aplicativo do ciclista"]
        Painel["Painel web da operadora"]
        API["API e adaptadores de entrada"]
        App -->|"solicita operações"| API
        Painel -->|"solicita operações"| API
    end

    subgraph Aplicacao["«package» Aplicação"]
        CasosUso["Casos de uso e controladores<br/>Aluguel, reserva, frota, tarifas,<br/>manutenção e relatórios"]
        Portas["Portas de saída<br/>Repositórios, pagamento,<br/>travas, notificações e geolocalização"]
    end

    subgraph Dominio["«package» Domínio"]
        Entidades["Entidades<br/>Ciclista, Bicicleta, Estação,<br/>Reserva, Aluguel, Tarifa"]
        Regras["Regras de negócio<br/>Disponibilidade, cobrança,<br/>elegibilidade e manutenção"]
        Entidades --> Regras
    end

    subgraph Infraestrutura["«package» Infraestrutura"]
        Persistencia["Adaptadores de persistência"]
        Pagamento["Adaptador do gateway de pagamento"]
        Trava["Adaptador das travas"]
        Comunicacao["Adaptadores de notificações e geolocalização"]
    end

    subgraph Externos["«package» Sistemas externos"]
        BD[("Banco de dados")]
        Gateway["Gateway de pagamento"]
        Travas["Travas eletrônicas"]
        Mensageria["Serviço de e-mail / SMS"]
        Mapas["Serviço de mapas / geolocalização"]
    end

    API -->|"invoca casos de uso"| CasosUso
    CasosUso -->|"aplica regras e modelos"| Regras
    CasosUso -->|"depende dos contratos"| Portas

    Persistencia -->|"implementa repositórios"| Portas
    Pagamento -->|"implementa porta de pagamento"| Portas
    Trava -->|"implementa porta de travas"| Portas
    Comunicacao -->|"implementa portas de comunicação"| Portas
    Persistencia -->|"mapeia entidades"| Entidades

    Persistencia --> BD
    Pagamento --> Gateway
    Trava --> Travas
    Comunicacao --> Mensageria
    Comunicacao --> Mapas
```

## 3. Responsabilidade das camadas

| Pacote/camada | Responsabilidade | Exemplos do BiGo |
|---|---|---|
| **Apresentação** | Receber ações de ciclistas e da equipe da operadora e apresentar resultados. Os adaptadores de entrada convertem as solicitações para as operações da aplicação. | Aplicativo, painel web e API/adaptadores de entrada. |
| **Aplicação** | Coordenar os casos de uso e declarar os contratos necessários para persistência e integrações. Não contém detalhes de fornecedores ou protocolos. | Iniciar e encerrar aluguel, reservar bicicleta, gerir frota e tarifas, registrar manutenção e gerar relatórios; portas de repositórios, pagamento e trava. |
| **Domínio** | Conter conceitos e regras de negócio que devem permanecer independentes de interface, banco de dados e fornecedores. | Ciclista, Bicicleta, Estação, Reserva, Aluguel, Tarifa e regras de elegibilidade, disponibilidade e cobrança. |
| **Infraestrutura** | Implementar os contratos definidos para fora do núcleo e traduzir chamadas para tecnologias ou serviços externos. | Repositórios concretos, adaptador do gateway, comunicação com travas, serviço de notificações e integração geográfica. |
| **Sistemas externos** | Oferecer recursos que o BiGo consome, sem pertencer ao domínio do sistema. | Banco de dados, gateway de pagamento, travas, e-mail/SMS e serviço de mapas/geolocalização. |

## 4. Motivo das dependências

| Dependência | Motivo |
|---|---|
| Aplicativo e painel → API/adaptadores de entrada | Os dois canais precisam enviar ações ao BiGo e receber resultados por uma fronteira controlada, sem acessar diretamente o domínio ou o banco de dados. |
| API/adaptadores de entrada → casos de uso | A camada de apresentação delega as operações aos fluxos da aplicação, como iniciar aluguel, administrar estações e consultar relatórios. |
| Casos de uso → domínio | Os casos de uso aplicam as regras e manipulam os conceitos do negócio, por exemplo validar disponibilidade e calcular a cobrança conforme a tarifa vigente. |
| Casos de uso → portas de saída | Os fluxos precisam persistir dados e solicitar pagamentos, destravamentos e notificações, mas dependem de contratos estáveis, não de fornecedores concretos. |
| Adaptadores de infraestrutura → portas de saída | Cada adaptador implementa o contrato requerido pela aplicação. Assim, a integração ou tecnologia pode ser trocada sem introduzir dependência do núcleo para a infraestrutura. |
| Adaptadores de persistência → domínio | A persistência precisa converter e armazenar os conceitos do negócio, sem fazer as entidades conhecerem banco de dados ou detalhes de armazenamento. |
| Adaptadores de persistência → banco de dados | O banco armazena contas, frota, reservas, aluguéis, tarifas e demais dados necessários entre operações. |
| Adaptador de pagamento → gateway | A pré-autorização e a cobrança são processadas pelo gateway; os detalhes do fornecedor ficam isolados no adaptador e o BiGo conserva somente os tokens previstos nos requisitos. |
| Adaptador das travas → travas eletrônicas | Os comandos de destravamento e travamento precisam ser convertidos para o protocolo do dispositivo, que ainda será definido. |
| Adaptador de comunicação → e-mail/SMS | Os avisos de reserva, encerramento, cobrança e pendência dependem de um serviço externo, que pode variar conforme a operadora. |
| Adaptador de comunicação → mapas/geolocalização | A localização e a consulta de serviços geográficos podem ser fornecidas por terceiros; essa dependência fica fora das regras de aluguel e frota. |

## 5. Direção das dependências e limites

- A apresentação depende da aplicação; a aplicação depende do domínio e de contratos próprios.
- O domínio não depende de interface, banco de dados, gateway, dispositivo ou serviço de mapas.
- A infraestrutura conhece os contratos internos para implementá-los; os casos de uso não conhecem as classes concretas dos adaptadores.
- Os componentes internos permanecem módulos do BiGo, não serviços implantáveis separadamente. Uma futura migração para microsserviços exigiria avaliar consistência, disponibilidade, comunicação e autonomia de dados.
- A geolocalização do dispositivo pode ser obtida pelo aplicativo; o pacote de comunicação geográfica representa serviços externos de mapas/geolocalização. O fornecedor e a divisão exata dessas responsabilidades permanecem em aberto.

## 6. Relação com as TG anteriores

- **TG1 e TG3:** canais, atores, requisitos e integrações externas determinam as responsabilidades da apresentação e da infraestrutura.
- **TG2:** entidades e associações do modelo de domínio fundamentam o pacote Domínio.
- **TG4:** o controlador de iniciar aluguel, os repositórios e as interfaces de pagamento e trava exemplificam casos de uso e portas/adaptadores.
- **TG5:** os módulos de aluguéis, frota, tarifas, pagamento, notificações e relatórios são organizados nas camadas desta arquitetur