# Relatório — Atividade Prática: Espaço de Tuplas com Apache River

**Disciplina:**
**Dupla:** /
**Data:**

---

## Nível 0 — Rodar e observar

### Observação inicial

1. Qual serviço aparece nos logs primeiro? Por que ele precisa existir antes dos outros?

> _Resposta:_
O primeiro serviço a aparecer nos logs é o reggie (serviço de lookup / descoberta), seguido pelo javaspaces (o espaço de tuplas em si). Eles precisam existir antes do produtor e do consumidor porque atuam como a infraestrutura central de coordenação: o javaspaces se registra no reggie para que, posteriormente, o produtor e o consumidor consigam localizar o espaço compartilhado na rede via lookup e realizar as operações de escrita (write) e retirada (take).


2. O produtor menciona o nome ou o endereço do consumidor em algum momento? O consumidor menciona o produtor?

> _Resposta:_
Não. Em nenhum momento o produtor ou o consumidor mencionam o nome, hostname ou endereço IP um do outro. Ambos interagem exclusivamente com o espaço de tuplas (javaspaces), caracterizando um forte desacoplamento espacial (não precisam saber onde o outro está na rede).


3. O consumidor começa a processar tarefas antes que o produtor termine de depositar todas? O que isso diz sobre como os dois se coordenam?

> _Resposta:_
Sim. Nos logs, o consumidor já retira (take) e processa a tarefa 1 logo após o produtor depositar as tarefas 1 e 2, muito antes de o produtor encerrar o envio até a tarefa 5. Isso demonstra que eles operam de forma concorrente e assíncrona, coordenando-se indiretamente por meio da memória compartilhada (o espaço de tuplas) usando operações bloqueantes/associativas (write e take), sem necessidade de comunicação direta ou sincronização rígida entre os dois processos.

---

### Experimento de desacoplamento temporal

4. O consumidor encontrou as tarefas mesmo sendo iniciado depois que o produtor já havia encerrado? O que isso demonstra?

> _Resposta:_
Sim, o consumidor encontrou e processou todas as tarefas mesmo tendo sido iniciado após o encerramento do processo produtor (produtor-1 exited with code 0). Isso demonstra o desacoplamento temporal (ou persistência de dados no espaço): os processos que se comunicam não precisam estar ativos ao mesmo tempo. As tuplas depositadas permanecem armazenadas de forma independente no servidor javaspaces (enquanto seu tempo de lease não expirar e o servidor estiver ativo) até que algum consumidor apareça para retirá-las (take).

5. Em comunicação direta via socket, seria possível esse comportamento? Por quê não?

> _Resposta:_
Não. Na comunicação direta via sockets (como no modelo cliente/servidor TCP da atividade anterior), existe um forte acoplamento temporal: tanto o remetente quanto o destinatário precisam estar em execução simultaneamente e com uma conexão ativa estabelecida entre eles para que os dados sejam transmitidos. Se o servidor/destinatário não estiver rodando e escutando no momento em que o cliente tentar enviar os dados, a conexão é recusada (ConnectionRefusedError) e a mensagem não é entregue (não há um intermediário armazenando os dados).
---

## Nível 1 — Inspecionar

### 1.1 As três operações

Preencha a tabela com base no que você observou nos logs:

| Operação River | Equivalente Linda | O que ela faz? | Bloqueia quando não encontra correspondência? | Altera o estado do espaço? |
|---------------|-------------------|----------------|----------------------------------------------|---------------------------|
| `write(entry)` | `OUT` | 
	Insere (deposita) uma nova tupla/entrada (entry) no espaço compartilhado.
| Não. A operação apenas insere o dado e retorna imediatamente (não busca correspondência). | Sim. Adiciona uma nova tupla ao espaço. |
| `take(template)` | `IN` | Busca uma tupla que combine com o template informado, retorna uma cópia dela e a remove do espaço.| Sim. O processo fica bloqueado aguardando até que uma tupla compatível seja inserida (ou até atingir o timeout). |Sim. Remove a tupla encontrada do espaço. |
| `read(template)` | `RD` | 
	Busca uma tupla que combine com o template informado e retorna apenas uma cópia dela, mantendo a original no espaço.
| Sim. O processo fica bloqueado aguardando até que uma tupla compatível exista (ou até atingir o timeout). | Não. Apenas lê uma cópia, deixando a tupla original intacta no espaço.|

---

### 1.2 O papel do `reggie`

1. Quando o `reggie` caiu, os serviços que já estavam conectados ao espaço continuaram funcionando? Por quê?

> _Resposta:_
produtor-1    | [PRODUTOR] write: TaskEntry{id=4, tipo="calcular", prioridade=1}
consumidor-1  | [CONSUMIDOR-1] Processamento concluído: tarefa 3
consumidor-1  | [CONSUMIDOR-1] take: TaskEntry{id=4, tipo="calcular", prioridade=1}
reggie-1 exited with code 143
produtor-1    | [PRODUTOR] write: TaskEntry{id=5, tipo="calcular", prioridade=1}
produtor-1    | [PRODUTOR] Todas as tarefas depositadas. Encerrando.
consumidor-1  | [CONSUMIDOR-1] Processamento concluído: tarefa 4
Sim, continuaram funcionando normalmente. Como visto nos logs, logo após reggie-1 exited with code 143, o produtor ainda conseguiu escrever a tarefa 5 e o consumidor retirou e processou as tarefas 4 e 5 até concluir. Isso ocorre porque o reggie atua apenas como um serviço de descoberta (Lookup Service) na fase inicial: uma vez que o produtor e o consumidor obtêm a referência remota (proxy) do javaspaces, eles passam a se comunicar diretamente com o servidor de espaço de tuplas, sem depender do reggie para cada operação (write ou take).
2. O que aconteceria com um produtor ou consumidor que tentasse iniciar enquanto o `reggie` estivesse fora do ar?

> _Resposta:_
Ele não conseguiria localizar o serviço javaspaces e falharia ao tentar iniciar (ou ficaria bloqueado em tentativas de lookup até atingir timeout / lançar uma exceção de conexão recusada). Sem o reggie ativo no endereço jini://reggie/, o novo processo não tem como descobrir o endereço e obter o proxy do espaço de tuplas na rede.

3. Qual sistema moderno cumpre papel equivalente ao `reggie` em uma arquitetura de microsserviços?

> _Resposta:_
 Ferramentas de Service Discovery e registro de serviços, como o HashiCorp Consul, Netflix Eureka, etcd ou o mecanismo nativo de Service Discovery / DNS do Kubernetes (onde um Service registra os endpoints dos Pods ativos para que outros microsserviços os descubram dinamicamente pelo nome).
---

### 1.3 Desacoplamento espacial

1. O produtor tem qualquer informação sobre quantos consumidores existem?

> _Resposta:_
Não. O produtor apenas realiza operações de write no javaspaces e encerra assim que deposita todas as tarefas, sem saber se existem zero, um ou vários consumidores ativos retirando os itens.

2. O consumidor tem qualquer informação sobre quem produziu a tarefa que ele retirou?

> _Resposta:_
Não. O consumidor solicita ao espaço qualquer tupla que combine com o template (TaskEntry), recebendo apenas os dados da tarefa (id, tipo, prioridade), sem qualquer metadado de origem, IP ou identidade de quem a inseriu.

3. Como produtor e consumidor se coordenam se não se conhecem?

> _Resposta:_
Eles se coordenam de forma indireta e associativa por meio da memória compartilhada (o espaço de tuplas) e da estrutura padronizada dos dados (TaskEntry). O produtor deposita tuplas no espaço (write) e o consumidor busca tuplas por casamento de padrões (template matching via take), delegando ao javaspaces o armazenamento, a sincronização e a entrega atômica de cada tarefa a um único consumidor.
---

### 1.4 Comportamento de bloqueio

1. O que o consumidor fez enquanto o espaço estava vazio?

> _Observado:_
o invocar a operação take(template) enquanto não havia nenhuma tupla compatível no javaspaces, o consumidor entrou em espera bloqueante (ficou suspenso aguardando passivamente em "Aguardando tarefas..."), sem consumir CPU com verificações repetitivas (busy-waiting) e sem lançar erro de fila vazia.

2. Quando o produtor depositou a primeira tarefa, o que aconteceu imediatamente?

> _Observado:_
Assim que o produtor executou o write da primeira tupla (TaskEntry{id=1...}), o servidor javaspaces notificou e desbloqueou imediatamente o consumidor que estava aguardando, entregando a tupla e removendo-a do espaço para que ele iniciasse o processamento na mesma hora.

3. Esse comportamento tem nome no modelo Linda. Qual é e por que ele é útil em sistemas distribuídos reais?

> _Resposta:_
 No modelo Linda, esse comportamento faz parte da sincronização generativa (ou comunicação/sincronização bloqueante associativa, implementada pela primitiva IN / take).
É útil em sistemas distribuídos reais porque:
Elimina o polling (consulta ativa): Os processos trabalhadores (workers) não precisam ficar enviando requisições constantes pela rede perguntando "já chegou trabalho?", economizando banda e processamento.
Coordenação e balanceamento de carga naturais: Permite sincronizar produtores e consumidores que operam em velocidades diferentes sem precisar de travas distribuídas complexas (locks) ou sinais explícitos entre os nós — assim que o dado existe, o próximo worker livre assume a tarefa automaticamente.

---

### 1.5 Escalabilidade horizontal

1. Uma mesma tarefa foi processada por dois consumidores ao mesmo tempo?

> _Observado:_
 Cada tarefa foi processada por exatamente um consumidor (sem duplicidade). Como observado nos logs, o consumidor-2 retirou e processou as tarefas 1, 2, 3 e 5, enquanto o consumidor-1 retirou e processou a tarefa 4. Isso ocorre porque a operação take() do JavaSpaces é atômica: ao entregar uma tupla a um consumidor, o espaço a remove imediatamente, impedindo que outro consumidor retire a mesma tarefa.

2. O produtor precisou ser modificado para suportar dois consumidores?

> _Resposta:_
Não. O código e a configuração do produtor permaneceram exatamente os mesmos. Ele continuou apenas inserindo (write) as tarefas no espaço compartilhado, sem saber quantos consumidores existiam na rede.

3. Esse comportamento tem um nome em arquitetura de sistemas. Qual é?

> _Resposta:_
Esse comportamento é chamado de Escalabilidade Horizontal (ou Scale-Out), viabilizado arquiteturalmente pelo Padrão Consumidores Competitivos (Competing Consumers Pattern) combinado com o Desacoplamento Espacial (ou Indireção via Espaço Compartilhado / Barramento).

---

## Nível 2 — Modificar

### 2.1 Modificação A — Prioridade de tarefas

1. As tarefas de prioridade alta foram processadas antes das de prioridade baixa? Cole um trecho dos logs que evidencie isso:

```
(cole o trecho de log aqui)
```

consumidor-2  | [CONSUMIDOR-1] Espaço encontrado. Aguardando tarefas...
produtor-1    | [PRODUTOR] Espaço encontrado via lookup.
produtor-1    | [PRODUTOR] write: TaskEntry{id=1, tipo="calcular", prioridade=2}
produtor-1    | [PRODUTOR] write: TaskEntry{id=2, tipo="calcular", prioridade=1}
consumidor-2  | [CONSUMIDOR-1] take: TaskEntry{id=2, tipo="calcular", prioridade=1}
produtor-1    | [PRODUTOR] write: TaskEntry{id=3, tipo="calcular", prioridade=2}
consumidor-2  | [CONSUMIDOR-1] Processamento concluído: tarefa 2
produtor-1    | [PRODUTOR] write: TaskEntry{id=4, tipo="calcular", prioridade=1}
consumidor-2  | [CONSUMIDOR-1] take: TaskEntry{id=4, tipo="calcular", prioridade=1}
produtor-1    | [PRODUTOR] write: TaskEntry{id=5, tipo="calcular", prioridade=1}
consumidor-2  | [CONSUMIDOR-1] Processamento concluído: tarefa 4
consumidor-2  | [CONSUMIDOR-1] take: TaskEntry{id=5, tipo="calcular", prioridade=1}
produtor-1    | [PRODUTOR] Todas as tarefas depositadas. Encerrando.
consumidor-2  | [CONSUMIDOR-1] Processamento concluído: tarefa 5
consumidor-2  | [CONSUMIDOR-1] Nenhuma tarefa de alta prioridade disponível. Buscando qualquer tarefa...
consumidor-2  | [CONSUMIDOR-1] take: TaskEntry{id=1, tipo="calcular", prioridade=2}
consumidor-2  | [CONSUMIDOR-1] Processamento concluído: tarefa 1
produtor-1 exited with code 0
consumidor-2  | [CONSUMIDOR-1] Nenhuma tarefa de alta prioridade disponível. Buscando qualquer tarefa...
consumidor-2  | [CONSUMIDOR-1] take: TaskEntry{id=3, tipo="calcular", prioridade=2}
consumidor-2  | [CONSUMIDOR-1] Processamento concluído: tarefa 3
consumidor-2  | [CONSUMIDOR-1] Nenhuma tarefa de alta prioridade disponível. Buscando qualquer tarefa...


Sim. Com buscar_alta_prioridade_primeiro=true, o consumidor passa a buscar primeiro por tarefas de prioridade=1 antes de aceitar tarefas de prioridade=2. Nos logs de execução, mesmo que a tarefa id=1 (prioridade=2) seja depositada primeiro pelo produtor, o consumidor a ignora inicialmente e retira/processa primeiro todas as tarefas de alta prioridade (id=2, id=4 e id=5, com prioridade=1), deixando as de baixa prioridade (id=1 e id=3, com prioridade=2) para o final.

2. O produtor precisou ser modificado para que isso funcionasse?

> _Resposta:_
Não. Apenas a configuração do consumidor (consumidor/config.properties) foi alterada e reconstruída. O Produtor.java continuou exatamente igual, apenas depositando as tuplas com seus respectivos atributos (id, tipo e prioridade) no espaço, sem precisar saber quais regras de filtragem ou priorização os consumidores aplicam.

3. Como o consumidor consegue selecionar apenas tarefas de uma prioridade específica? Qual mecanismo do espaço de tuplas torna isso possível?

> _Resposta:_
O mecanismo que torna isso possível é o Casamento de Padrões por Template (Template Matching), característico da memória associativa do modelo Linda / JavaSpaces.
Em vez de baixar todas as tuplas para filtrá-las localmente, o consumidor envia ao javaspaces um objeto molde (template) do tipo TaskEntry preenchendo apenas os campos que deseja restringir (por exemplo, prioridade = 1) e deixando os demais campos como null (id = null, tipo = null), que funcionam como coringas (wildcards). O próprio servidor JavaSpaces realiza a busca associativa internamente e retorna apenas uma tupla compatível com todos os campos não nulos do template.

---

### 2.2 Modificação B — Serviço monitor

1. Qual operação você usou no monitor — `read()` ou `take()`? Por quê a outra seria problemática?

> _Resposta:_
Foi utilizada a operação **`read()`** (`space.read(template, null, 0)`). A operação **`take()`** seria problemática porque ela é **destrutiva**: além de ler a tupla, ela a **remove** do espaço compartilhado. Se o monitor usasse `take()`, ele retiraria as tarefas pendentes do espaço antes que os consumidores reais pudessem processá-las, interferindo diretamente no fluxo do sistema.

2. Como você contou as tarefas pendentes usando apenas `read()`? Que limitação isso revela?

> _Resposta:_
Como o `read()` retorna apenas uma única tupla arbitrária que combine com o *template* sem alterá-la nem avançar um cursor, chamadas consecutivas de `read()` podem retornar repetidamente a mesma entrada. Para realizar a contagem no `Monitor.java`, foi implementado um laço de leituras não bloqueantes (`timeout = 0`), armazenando o atributo `id` de cada `TaskEntry` retornada em um conjunto (`Set<Integer> idsVistos`) para descartar duplicatas e contabilizar apenas os IDs únicos (`idsVistos.size()`).
**Limitação revelada:** A API clássica de Espaço de Tuplas **não oferece iteração determinística, cursores nem leitura em lote (*bulk read*)**. Não há garantia formal de que todas as tuplas distintas no espaço serão visitadas durante o laço de leituras sem removê-las, além de obrigar que a aplicação defina um campo identificador único (`id`) em cada tupla.

3. Por que um espaço de tuplas puro não tem operação `count()`? O que seria necessário adicionar ao modelo para suportá-la?

> _Resposta:_
Um espaço de tuplas puro (baseado no modelo Linda original) é projetado como uma **memória associativa não ordenada** (*multiset* / saco de tuplas), onde os processos interagem exclusivamente por **casamento de padrões (*template matching*)** com máximo desacoplamento, e não como uma estrutura de dados indexada ou fila sequencial (`FIFO`) como no Redis. Além disso, em um ambiente distribuído e altamente concorrente, uma contagem pontual perde a validade imediatamente devido às inserções e remoções simultâneas de outros nós.

*O que seria necessário adicionar ao modelo para suportá-la:**
**Primitiva de agregação por padrão:** Uma operação nativa no protocolo do espaço (como `count(template)`) capaz de inspecionar diretamente a estrutura interna de armazenamento do servidor e retornar a quantidade de entradas compatíveis com o *template*.
 **Isolamento transacional / *Snapshot*:** Um mecanismo de leitura consistente (*snapshot isolation* ou transações distribuídas) no servidor do espaço para evitar condições de corrida e garantir que a contagem reflita um estado válido mesmo com múltiplos produtores e consumidores operando concorrentemente.

Cole o trecho do `Monitor.java` que você completou:

Cole o trecho do `Monitor.java` que você completou:

```java
// trecho relevante aqui
private static int contarTarefas(JavaSpace space) throws Exception {
        TaskEntry template = new TaskEntry(null, null, null);
        Set<Integer> idsVistos = new HashSet<>();

        // Como o Outrigger pode retornar a mesma entrada repetidas vezes no read()
        // e não oferece iteração nativa, fazemos algumas tentativas de leitura sem bloqueio (timeout = 0)
        // registrando os IDs únicos encontrados.
        for (int tentativa = 0; tentativa < 20; tentativa++) {
            TaskEntry encontrada = (TaskEntry) space.read(template, null, 0);
            if (encontrada == null) {
                // O espaço está vazio no momento
                break;
            }
            if (encontrada.id != null) {
                idsVistos.add(encontrada.id);
            }
        }

        return idsVistos.size();
    }

```

---

## Observações livres

_(Comportamentos inesperados, erros encontrados, dificuldades técnicas — descreva o que aconteceu e como você resolveu)_

>
**Permissões e plugin do Docker no ambiente Linux/WSL:** Inicialmente, ao tentar rodar os contêineres, ocorreu erro de permissão no socket `/var/run/docker.sock` e falta do subcomando `docker compose`. O problema foi resolvido adicionando o usuário ao grupo `docker` (`usermod -aG docker $USER`) e instalando o pacote `docker-compose-v2`.**Indentação no `docker-compose.yml`:** Ao descomentar o bloco do serviço `monitor` para o Nível 2B, havia um espaço extra de indentação que impediu o reconhecimento inicial do serviço; o ajuste do alinhamento para 2 espaços resolveu o *build*.
**Velocidade de consumo vs. intervalo do monitor:** Como o consumidor retira as tarefas quase imediatamente após o `write()` do produtor e o monitor verifica o espaço a cada 3 segundos, quando todos os serviços sobem juntos o monitor frequentemente exibe `0` tarefas pendentes. Para validar a contagem maior que zero, foi necessário subir primeiro `reggie`, `javaspaces`, `monitor` e `produtor`, observando o monitor registrar as 5 tarefas pendentes antes de iniciar o `consumidor`.
---

## Dúvida para a próxima aula

_(Formule uma pergunta substantiva que surgiu durante a atividade)_

>
