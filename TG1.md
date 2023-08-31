# Cenário de negócio / Concepção:

## 1. O problema ou oportunidade percebida;
- Bike-r fará uso da alta demanda para a area de saúde e dos problemas de transito nas cidades para trazer mais agentes para esta área como sua tentativa de ação  no mercado.

## 2. A razão ou justificativa para esta demanda;
- Com o exponencial crescimento dos cidadãos nas cidades, o progresso da infraestrutura das cidades não conseguem dar conta de sanar plenamente os problemas de transito nas grandes cidades e metrópoles. Outro fator é o envelhecimento da população do pais, hoje em dia temos muito mais cidadãos de idade adulta e avançada comparado com as epocas anteriores, gerando um alto interesse em saúde.
 
## 3. A descrição sucinta do produto de software que será produzido;
 -  Os clientes acessarão as Bicicletas por meio de um aplicativo(gratuito), no qual se registrarão e cadastrarão um cartão para efetuar o pagamento. O pagamento será baseado no tempo de uso (horas/minutos) + uma taxa base onde o usuário irá definir o tempo de uso antes de retirar a bicicleta, extensões de tempo serão possíveis após o pagamento das horas já usadas.
  -  Para alugar a Bicicleta o cliente acessará o aplicativo, no qual o informará qual o posto mais próximo para o aluguel da Bicicleta. No posto o cliente solicitará o serviço pelo aplicativo indicando em qual posto ele se encontra, com isso um sinal será enviado para a maquina que liberará a Bicicleta. Cada Bicicleta possui uma identificação(numero), logo após ele solicitar a Bicicleta ele será informado do número da sua Bicicleta, e assim que retirar do posto será cobrado a taxa inicial e iniciará a contagem do tempo.
  -  Para a devolução o cliente abre o aplicativo, verifica o posto mais próximo, chegando lá ele acopla a bicicleta em uma das estações disponíveis. Após isso a maquina manda um sinal para o servidor informando que a mesma foi devolvida, e o cliente recebe a confirmação da devolução e o valor a ser pago.
    - Haverão câmeras nos Postos e rastreadores GPS nas bicicletas como um sistema de segurança. Em caso de roubo e/ou danificação das bicicletas, o caso será encaminhado á empresa responsável as bicicletas.

 
## 4. Identifique os clientes, usuários e demais envolvidos/impactados com o produto;
- População que deseja melhor saúde por meio de exercicios com bicicletas, como pessoas de idade avançada, aqueles que desejam uma forma alternativa de locomoção que não seja por trânsito, aqueles que desejam andar de bicicletas mas não tem a disponibilidade para obter ou armazenar uma.
- Empresas que desejam entrar na area ou ter seu nome atrelado a uma causa de viés social.

## 5. Identifique os principais critérios de qualidade para o produto.
- O objetivo principal da Bike-r será atrair mais agentes a este cenario e gerar uma tentativa de alavancar o negócio neste ramo, propagando uma melhoria na saúde, infraestrutura das cidades e no meio ambiente.

# Modelo de caso de uso:

## 1. Identificar casos de uso de negócio por ator(cumprir metas do usuário);
![image](https://github.com/RodrygoRRV/Desenvolvimento-Sistemas-II/assets/143665284/223a7437-ccd8-41fa-847a-8d39d03a0279)

## 2. Descrever os casos de uso de forma resumida;
**Registro do Usuário;**  
Usuário se registra na plataforma de forma valida, com login, senha e forma preferencial de pagamento.  

 **Aluguel de Bicicleta;**  
Usuário faz uso do aplicativo para liberação da bicicleta no posto mais próximo de sua localização.  

 **Devolução de Bicicleta;**  
Aplicativo informará o Usuário onde deverá ser feita a devolução da bicicleta baseado na localização mais próxima do Usuário.

**Pagamento;**  
O pagamento se dará mediante ao tempo de uso da bicicleta, o Usuário paga pelo meio preferido durante a devolução da bicicleta.  
  

## 3. Descrever 1 caso de uso crítico/mais importante do sistema de forma completa;
https://docs.google.com/spreadsheets/d/19HfU4LVnY0iX36moSf_oLO6IWm2Zr-8DnBneAjhI-Uo/edit?usp=sharing  

## 4. Desenvolver um diagrama de caso de uso UML para facilitar a visualização dos casos de uso listados no item 1.
-A ideia é que a Bike-r exista como o "sistema", uma ponte entre o cliente e as empresas.
![DiagramaCasoDeUso](https://github.com/RodrygoRRV/Desenvolvimento-Sistemas-II/assets/143665284/c36072c5-beb8-45e4-90c6-072dd4af1b9e)


