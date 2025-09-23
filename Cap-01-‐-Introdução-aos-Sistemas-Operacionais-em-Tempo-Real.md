# O que é um Sistema Operacional em Tempo Real - RTOS? 

Um sistema de tempo real não é necessariamente rápido, mas sim previsível e determinístico.

> Um Sistema de Tempo Real (STR) é um sistema computacional onde a correção do sistema depende não apenas do resultado lógico da computação, mas também do tempo em que esses resultados são produzidos.

Em outras palavras, em um sistema de tempo real, uma resposta correta entregue fora do prazo é considerada uma falha. O papel de um RTOS é gerenciar os recursos do hardware para garantir que as tarefas críticas sejam concluídas dentro de seus prazos estipulados. A  criticidade do prazo define se um sistema é "Hard Real-Time" ou "Soft Real-Time". Para sistemas Hard Real-Time, a  falha em cumprir um prazo resulta em uma falha catastrófica do sistema. Atrasos não são tolerados sob nenhuma circunstância. Enquanto isso, sistemas Soft Real-Time possuem mais flexibilidade no cumprimento dos prazos, em que a falha em cumprir um prazo leva a uma degradação da performance, mas não a uma falha completa do sistema. O sistema continua funcional, embora a experiência do usuário ou a qualidade do serviço possam ser afetadas.

A forma mais simples de se programar um microcontrolador é usar um loop que executa tarefas sequencialmente dentro de um laço infinito. Imagine um sistema que precisa realizar três tarefas:

1. Piscar um LED a cada 1 segundo.
2. Ler a temperatura de um sensor a cada 2 segundos.
3. Verificar se um botão foi pressionado.

Um exemplo para isso seria:

```
void setup() {
    // Configurações iniciais de hardware...
}

void loop() { // ou int main() { while(1) { ... } }
    
    piscar_led();       // Tarefa 1
    
    ler_temperatura();  // Tarefa 2
    
    verificar_botao();  // Tarefa 3
}
```

O problema se torna evidente quando as tarefas têm durações diferentes ou usam funções de bloqueio como delay():

```
// Versão com delays (bloqueante)
void piscar_led() {
    // ... liga o LED ...
    delay(1000); // PROBLEMA: O processador fica parado aqui por 1 segundo!
    // ... desliga o LED ...
}

void ler_temperatura() {
    // ... lê o sensor ...
    delay(2000); // PROBLEMA: Mais 2 segundos de bloqueio!
}
```
Neste caso, o botão só será verificado a cada 3 segundos (1s + 2s), o que é inaceitável para uma resposta que deveria ser instantânea.

# Apresentação do FreeRTOS

Com um RTOS como o FreeRTOS, cada funcionalidade se torna uma tarefa independente, que roda em seu próprio contexto. O escalonador (scheduler) do RTOS é o cérebro do sistema, decidindo qual tarefa executar a cada momento, geralmente com base em prioridades.

```
// Pseudo-código para a abordagem com RTOS

// Definição da Tarefa 1
void vTaskPicaLed(void *pvParameters) {
    for(;;) { // Laço infinito da tarefa
        // ... liga/desliga LED ...
        vTaskDelay(pdMS_TO_TICKS(1000)); // Cede o controle para outras tarefas por 1s
    }
}

// Definição da Tarefa 2
void vTaskLeTemperatura(void *pvParameters) {
    for(;;) {
        // ... lê o sensor de temperatura ...
        vTaskDelay(pdMS_TO_TICKS(2000)); // Cede o controle por 2s
    }
}

// Definição da Tarefa 3 (maior prioridade)
void vTaskVerificaBotao(void *pvParameters) {
    for(;;) {
        if (botao_foi_pressionado()) {
            // Reage ao botão imediatamente...
        }
        vTaskDelay(pdMS_TO_TICKS(50)); // Verifica o botão a cada 50ms
    }
}

void main() {
    // Criar as tarefas
    xTaskCreate(vTaskPicaLed, "Pisca LED", 1000, NULL, 1, NULL); // Prioridade 1
    xTaskCreate(vTaskLeTemperatura, "Le Temp", 1000, NULL, 1, NULL); // Prioridade 1
    xTaskCreate(vTaskVerificaBotao, "Botao", 1000, NULL, 2, NULL);   // Prioridade 2 (mais alta)

    // Iniciar o escalonador
    vTaskStartScheduler(); 

    // O código abaixo nunca será executado
    for(;;);
}
```
A grande diferença está na função `vTaskDelay()`. Ela não bloqueia todo o sistema. Em vez disso, ela informa ao escalonador: "Esta tarefa não precisa fazer nada pelos próximos 1000ms. Por favor, execute outras tarefas que estejam prontas". O escalonador alterna a execução entre as tarefas, dando a ilusão de que elas rodam simultaneamente. Se um evento de alta prioridade ocorre, o escalonador pode preemptar (interromper) uma tarefa de menor prioridade para executar a mais importante.

### Vantagens do Uso de um RTOS
- Modularidade 
- Escalonamento por prioridade
- Previsibilidade de resposta do sistema
- Uso eficiente de CPU
- Sincronização simplificada

# Arquitetura do FreeRTOS

O FreeRTOS é, em sua essência, um kernel. Ele se concentra em fazer uma coisa: gerenciar e sincronizar tarefas. Isto o faz ser extremamente leve e flexível, podendo ser utilizado em microcontroladores limitados em poder de processamento.

O Kernel é responsável por gerenciar as tarefas (tasks) e o tempo. As tarefas são as unidades de execução do programa. Para que elas possam trabalhar juntas de forma sincronizada, o kernel oferece um conjunto de objetos para comunicação e sincronização (Filas, Semáforos e Mutexes). A arquitetura de uma aplicação com FreeRTOS pode ser ilustrada pelo diagrama abaixo.

```
+-----------------------------------------------------------------+
|                                                                 |
|                    APLICAÇÃO DO USUÁRIO                         |
|         (Tarefa 1, Tarefa 2, Tarefa 3, ..., Tarefa N)           |
|                                                                 |
+-----------------------------------------------------------------+
|                  API PÚBLICA DO FreeRTOS                        |
| (xTaskCreate(), xQueueSend(), xSemaphoreTake(), vTaskDelay())   |
+-----------------------------------------------------------------+
|                               |                                 |
|   GERENCIAMENTO DE MEMÓRIA    |    OBJETOS DE COMUNICAÇÃO       |
|    (heap_1.c ... heap_5.c)    |     (Filas, Semáforos, Mutexes) |
|                               |                                 |
+-------------------------------+---------------------------------+
|                                                                 |
|                         KERNEL (Scheduler)                      |
|                 (Gerenciamento e Escalonamento de Tarefas)      |
|                                                                 |
+-----------------------------------------------------------------+
|                                                                 |
|                  CAMADA PORTÁVEL (PORT LAYER)                   |
|         (Código específico do hardware: Ex: ARM Cortex-M3,      |
|                      ESP32, RISC-V, etc.)                       |
|                                                                 |
+-----------------------------------------------------------------+
|                                                                 |
|                          HARDWARE                               |
|                    (CPU, Timers, Memória)                       |
|                                                                 |
+-----------------------------------------------------------------+
```

### Execução de Tarefas

No FreeRTOS, a aplicação é dividida em pequenas partes independentes chamadas Tarefas. Cada tarefa é essencialmente uma função C que nunca retorna e possui seu próprio:
* Laço Infinito: A estrutura básica de uma tarefa é um for(;;) ou while(1).

* Pilha (Stack): Uma área de memória exclusiva para suas variáveis locais, contexto de execução e chamadas de função. O tamanho da pilha é definido na criação da tarefa e é uma fonte comum de bugs se for pequeno demais (stack overflow).

* Prioridade: Um número que indica sua importância para o escalonador. Tarefas de maior prioridade rodam primeiro.

* Estado: Uma tarefa pode estar em um dos seguintes estados:

   * Executando (Running): A tarefa que está atualmente utilizando a CPU. Só pode haver uma neste estado por núcleo de CPU.

   * Pronta (Ready): A tarefa está apta a executar, mas uma tarefa de prioridade igual ou superior está em execução.

   * Bloqueada (Blocked): A tarefa está esperando por um evento (e.g., um vTaskDelay, chegada de dados em uma fila, liberação de um semáforo). Uma tarefa bloqueada não consome tempo de CPU.

   * Suspensa (Suspended): A tarefa foi colocada "de lado" manualmente (via vTaskSuspend()) e não será considerada pelo escalonador até que seja explicitamente retomada (via vTaskResume()).

```
                                    vTaskResume()
                                   <--------------
              +-----------+         +-------------+
              |           |-------->|             |
              | Suspensa  |         |   Pronta    | <---+
              |           |<--------|             |     | vTaskDelay(), xQueueReceive(), ...
              +-----------+         +------+------+     | (Evento ocorre)
       vTaskSuspend() |                    ^            |
                      |                    |            |
                      |      Preempção /   | Escalonador |
                      |    Fim de Tick     | seleciona   |
                      |                    |             |
                      |   +----------------v---+         |
                      +-->|                    |<--------+
                          |     Executando     |
                          |                    |--------> (A tarefa se bloqueia
                          +--------------------+          esperando um evento)
```