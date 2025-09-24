# Gerenciamento de Tarefas

Uma tarefa (Task) é a unidade fundamental de execução em uma aplicação FreeRTOS. Em sua essência, uma tarefa nada mais é do que uma função C com seu próprio espaço de pilha, que roda em um laço infinito e compartilha o tempo de CPU com outras tarefas, gerenciada pelo escalonador (scheduler).

## Criação de Tarefas

Para criar uma tarefa, usa-se a função `xTaskCreate()`. Ela aloca dinamicamente a memória necessária para a pilha da tarefa e para o seu Bloco de Controle de Tarefa (TCB - Task Control Block) a partir do heap do FreeRTOS.

```
BaseType_t xTaskCreate(
    TaskFunction_t    pvTaskCode,
    const char * const pcName,
    const configSTACK_DEPTH_TYPE usStackDepth,
    void * const pvParameters,
    UBaseType_t uxPriority,
    TaskHandle_t * const pxCreatedTask
);
```

- `TaskFunction_t pvTaskCode`

   - O que é: É um ponteiro para a função que implementará o comportamento da tarefa. Essencialmente, é o nome da função C que você quer que rode como uma tarefa.

   - Detalhes: Esta função deve ter um protótipo específico: void MinhaFuncaoDeTarefa(void *pvParameters). Ela nunca deve retornar (deve conter um laço infinito, como for(;;) ou while(1)) e deve aceitar um void* como parâmetro.

- `const char * const pcName`

   - O que é: Um nome descritivo para a tarefa, em formato de string.

   - Detalhes: Este nome não é usado pelo kernel para o escalonamento, mas é extremamente útil para depuração (debugging). Ferramentas de debug e funções de estado do RTOS (como vTaskList()) mostrarão este nome, facilitando a identificação de qual tarefa está consumindo CPU, qual está bloqueada, etc. O comprimento máximo é definido por `configMAX_TASK_NAME_LEN` no `FreeRTOSConfig.h.`

- `const configSTACK_DEPTH_TYPE usStackDepth`

   - O que é: O tamanho da pilha (stack) da tarefa.

   - Detalhes: Este é um dos parâmetros mais críticos. A pilha é usada para armazenar variáveis locais, parâmetros de funções e o contexto da tarefa quando ela é trocada pelo escalonador.

   - Unidade: O valor é especificado em Words, não em Bytes. Em uma arquitetura de 32 bits (como ARM ou ESP32), 1 Word = 4 Bytes. Portanto, um `usStackDepth `de 1024 alocará 1024 * 4 = 4096 bytes.

- `void * const pvParameters`

   - O que é: Um ponteiro genérico (void*) que é passado como argumento para a sua função de tarefa.

   - Detalhes: Como a função da tarefa só pode aceitar um único argumento do tipo void*, esta é a maneira de passar qualquer tipo de dado para ela. Você pode passar NULL se nenhum parâmetro for necessário, ou pode passar um ponteiro para uma variável, um array ou uma struct que contenha múltiplos valores. Dentro da tarefa, você fará o "type cast" (conversão de tipo) de volta para o tipo original.

- `UBaseType_t uxPriority`

   - O que é: A prioridade de execução da tarefa.

   - Detalhes: Este será explicado em mais detalhes na Seção 3, mas em resumo: o escalonador do FreeRTOS sempre executa a tarefa de maior prioridade que está no estado "Pronta". Os números de prioridade vão de 0 (a mais baixa) até configMAX_PRIORITIES - 1 (a mais alta).

- `TaskHandle_t * const pxCreatedTask`

   - O que é: Um ponteiro para uma variável que receberá o handle da tarefa recém-criada.

   - Detalhes: Este é um parâmetro de saída. Se não for NULL, a função preencherá a variável apontada por pxCreatedTask com o handle da tarefa. Handles são explicados na próxima seção. Eles são essenciais para controlar a tarefa (deletar, suspender, etc.) a partir de outra parte do seu código. Você pode passar NULL se não precisar de um handle para a tarefa

## Handle de tarefas

Um "handle" é uma referência ou um "identificador único" para um objeto do kernel, neste caso, uma tarefa. O `TaskHandle_t `é um tipo de dado (geralmente um ponteiro) que você usa para se referir a uma tarefa específica. Você não precisa saber onde o TCB da tarefa está na memória; você apenas passa o handle para as funções da API do FreeRTOS, e o kernel sabe exatamente em qual tarefa operar.

Você precisa de um handle sempre que uma tarefa ou função precisar manipular **outra ** tarefa.

* Para deletar outra tarefa com vTaskDelete().
* Para suspender ou resumir outra tarefa.
* Para obter ou definir a prioridade de outra tarefa.

## Definindo Prioridades

O escalonador sempre garantirá que a tarefa de maior prioridade que está pronta para ser executada (Ready state) seja a que está efetivamente rodando na CPU.
- Se uma tarefa de baixa prioridade (Tarefa A) está rodando e uma tarefa de alta prioridade (Tarefa B) se torna pronta (por exemplo, um vTaskDelay termina ou ela recebe dados em uma fila), o escalonador imediatamente e sem hesitação para a Tarefa A e começa a executar a Tarefa B. Isso é chamado de preempção.
- Os níveis vão de 0 (a prioridade mais baixa) até (`configMAX_PRIORITIES` - 1). `configMAX_PRIORITIES` é definido em `FreeRTOSConfig.h`.

**Dica:** Atribua prioridades com base na criticidade temporal da tarefa. Uma tarefa que lê dados de uma interface de alta velocidade deve ter uma prioridade maior do que uma tarefa que atualiza um display LCD.

## Finalizando e Deletando Tarefas

As tarefas são projetadas para rodar para sempre dentro de um laço while(1). No entanto, há cenários em que uma tarefa precisa ser finalizada. A função para isto é `vTaskDelete()`.

```void vTaskDelete(TaskHandle_t xTaskToDelete);```

- Uma tarefa pode se autodestruir passando NULL como parâmetro. Isso é comum para tarefas que executam uma ação de inicialização única e depois não são mais necessárias.
- Para que uma tarefa delete outra tarefa, você precisa do handle da tarefa que deseja deletar.

## Notificação e Comunicação entre tarefas

Como as tarefas geralmente não retornam um valor, a notificação de que um trabalho foi concluído é feita através dos mecanismos de comunicação entre tarefas (IPC - Inter-Process Communication), como semáforos ou notificações de tarefa. 



