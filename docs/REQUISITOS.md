# MyTempo - Documento de Requisitos

## 1. Introdução:

 1.1 Objetivo do documento: Este documento tem como objetivo especificar os requisitos funcionais, não funcionais e as regras de negócio do MyTempo, servindo como referência durante as etapas de planejamento, desenvolvimento, testes e manuntenção do sistema.

 1.2 Escopo do sistema: O MyTempo é um aplicativo mobile desenvolvido para auxiliar os usuários na organização de suas rotinas com base no tempo disponível.
 
 A primeira versão do sistema (MVP) permitirá cadastrar atividades, configurar períodos de disponibilidade, gerar sugestões de organização da rotina, acompanhar o andamento das atividades e consultar o histórico de atividades concluídas.

 O sistema também contará com autenticação de usuários, garantindo que cada pessoa tenha acesso individual aos seus próprios dados.

 1.3 Público-alvo: O aplicativo é destinado a pessoas que possuem dificuldades em organizar suas atividade diárias e desejam aproveitar o melhor tempo disponível, conciliando compromissos, estudos, trabalho e lazer.

## 2. Requisitos Funcionais:

2.1 Gerenciamento de atividades:

RF01: O sistema deve permitir cadastrar atividades, informando nome, categoria, duração estimada e prioridade.

RF02: O sistema deve permitir consultar as atividades cadastradas.

RF03: O sistema deve permitir editar as informações das atividades cadastradas.

RF04: O sistema deve pertmitir excluir atividades cadastradas, utilizando exclusão lógica(Soft Delete).

2.2 Disponibilidade de horários:

RF05: O sistema deve permitir cadastrar períodos de disponibilidade para cada dia da semana.

RF06: O sistema deve permitir cadastrar múltiplos períodos de disponibilidade no mesmo dia.

RF07: O sistema deve permitir editar os períodos de disponibilidade cadastrados.

RF08: O sistema deve permitir excluir períodos de disponibilidade.

RF09: O sistema deve permitir consultar os períodos de disponibilidade cadastrados.

2.3 Organização inteligente:

RF10: O sistema deve gerar sugestões de organização de rotina considerando os períodos de disponibilidade cadastrados pelo usuário.

RF11: O sistema deve considerar a prioridade das atividades durante a organização da rotina.

RF12: O sistema deve indentificar as atividades que não puderam ser encaixadas nos períodos disponíveis.

RF13: O sistema deve preservar as atividades que não foram incluídas na sugestão de rotina, mantendo-as disponíveis para futuras organizações.

RF14: O sistema deve permitir a inclusão de intervalos de descanso na rotina sugerida.

RF15: O sistema deve permitir dividir atividades em períodos menores quando essa opção estiver habilitada pelo usuário.

RF16: O sistema deve controlar o tempo restante das atividades que forem divididas.

RF17: O sistema deve permitir configurar se uma atividade pode ser dividida e definir a duração mínima de seus blocos.

2.4 Acompanhamento da rotina:

RF18: O sistema deve permitir alterar o estado das atividades entre pendente, em andamento e concluída.

RF19: O sistema deve permitir visualizar a rotina organizada por dia e horário.

RF20:O sistema deve permitir reorganizar a rotina quando houver alterações na disponibilidade ou nas necessidades do usuário.

RF21: O sistema deve preservar o progresso das atividades durante o processo de reorganização da rotina.

2.5 Histórico:

RF22: O sistema deve permitir consultar atividades concluídas anteriormente.

RF23: O sistema deve registrar a data de conclusão das atividades.

RF24: O sistema deve permitir consultar o nome, a categoria e a duração registrada das atividades concluídas.

2.6 Autenticação e usuários:

RF25: O sistema deve permitir cadastrar usuários informando nome, e-mail e senha.

RF26: O sistema deve permitir autenticar usuários por meio de email e senha.

RF27: O sistema deve permitir que o usuário encerre sua sessão.

RF28: O sistema deve permitir solicitar a recuperação de senha.

RF29: O sistema deve garantir que cada usuário tenha acesso exclusivamente aos seus próprios dados.

## 3. Requisitos Não Funcionais:

3.1 Compatibilidade e segurança:

RNF01: O aplicativo deve ser desenvolvido utilizando React Native, mantendo campatibilidade com os sistemas operacionais Android e iOS.

RNF02: As senhas dos usuários devem ser armazenadas utilizando algoritmos seguros de hash, como Argon2id ou BCrypt.

RNF03: O sitema deve utilizar tokens seguros para autenticação, com mecanismos de validade, renovação e revogação.

RNF04: A comunicação entre o aplicativo e o servidor deve utilizar o protocolo HTTPS.

RNF05: O sistema deve implementar mecanismos de autorização para impedir que usuários acessem dados pertecentes a outras contas.

RNF06: O back-end deve validar os dados recebidos antes de realizar qualquer processamento ou armazenamento.

3.2 Desempenho e eficiência:

RNF07: O sitema deve executar operações comuns, como consultas e cadastros, com tempo de resposta adequado em condições normais de utilização

RNF08: O algoritmo de organização da rotina deve gerar uma sugestão em até 3 segundos, considerando um cenário de utilização previamente definido.

RNF09: O sistema deve utilizar os recursos computacionais e as consultas ao banco de dados de maneira eficiente, evitando operações desnecessárias.

3.3 Usabilidade e interface:

RNF10: A interface do aplicativo deve ser intuitiva e de fácil compreensão, permitindo que os usuários utilizem suas funcionalidades sem dificuldades.

RNF11: As funcionalidades devem ser organizadas de maneira clara e consistente, facilitando a navegação pelo aplicativo.

RNF12: O sistema deve apresentar mensagens compreensíveis para orientar os usuários em situações de erro ou falha.

RNF13: A interface deve se adaptar a diferentes tamanhos de tela, mantendo a organização e a acessibilidade das informações.

RNF14: O aplicativo deve apresentar uma indentidade visual minimalista e moderna, priorizando a clareza das informações e a facilidade de utilização.

3.4 Manutenibilidade e evolução:

RNF15: O código-fonte deve ser organizado em módulos e componentes com responsabilidades bem definidas, facilitando sua compreensão e manutenção.

RNF16: A arquitetura do sistema deve permitir futuras modificações e a adição de novas funcionalidades sem compremeter o funcionamento dos recursos existentes.

## 4. Regras de Negócio:

4.1 Regras de Negócio:

RN01: Os períodos de disponibilidade devem possuir horários válidos, nos quais o horário inicial seja anterios ao horário final. Não será permitido cadastrar períodos que apresentem sobreposição no mesmo dia.

RN02: As atividades que permitem divisão devem possuir uma duração mínima configurável para seus blocos. O algoritmo deverá respeitar esse limite durante a organização da rotina.

RN03: Atividades com a mesma prioridade devem buscar uma distribuição equilibrada ao longo da semana, considerando o histórico recente de organização. Essa distribuição também deverá respeitar os períodos de disponibilidade e os demais critérios do algoritmo.

RN04: Quando uma atividade em andamento for interrompida durante uma reorganização da rotina, o tempo já realizado deverá ser preservado. Somente o tempo restante deverá ser considerado nas próximas organizações.

RN05: A exclusão de atividades deverá ocorrer por meio de exclusão lógica (Soft Delete). As atividades inativadas não deverão participar de novas organizações da rotina, mas seus registros históricos deverão permanecer disponíveis para consulta.

## 5. Organização do Desensvolvimento:

5.1 Controle de versão e documentação

RNF17: O desenvolvimento do projeto deverá utilizar Git para controle de versões e GitHub para hospedagem do repositório, permitindo acompanhar alterações e manter o histórico de desenvolvimento.

RNF18: O projeto deverá possuir documentação técnica organizada e atualizada, facilitando a compreensão da arquitetura, das funcionalidades e das decisões técnicas durante o desenvolvimento e a manuntenção do sistema.