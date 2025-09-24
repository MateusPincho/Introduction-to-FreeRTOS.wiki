# Instalação e Configuração

Antes de tudo, você precisa instalar as ferramentas que compilam o código C/C++ para o microcontrolador da Pico (RP2040). A Raspberry Pi Foundation fornece um guia oficial excelente e detalhado. Esta placa suporta programação em Micropython, mas para utilizarmos o FreeRTOS, precisamos instalar o Pico SDK C/C++. 

Para completar este tutorial, você irá precisar:
- Raspberry Pi Pico
- Cabo Micro-USB

## Passo 1 - Instale Visual Studio Code
O Visual Studio Code (VS Code) é um editor de código aberto desenvolvido pela Microsoft. A extensão Raspberry Pi Pico VS Code facilita a instalação de dependências e a criação de software para dispositivos da série Pico. No Linux, para instalar, execute os comandos: 
```
$ sudo apt update
$ sudo apt install code
```

No Windows, você pode instalar a ferramenta pelo [site oficial](https://code.visualstudio.com/Download)

## Passo 2 - Instale a extensão Raspberry Pi Pico no VS Code
No Windows, nenhuma depedência é necessária. Para o Linux, algumas depedências são necessárias para a execução da extensão. São elas:
- Python 3.9 ou superior
- Git
- Tar
- Um compilador C e C++ nativo (gcc)

Você pode instalar tudo isso executando:
```
$ sudo apt install python3 git tar build-essential
```

Você pode encontrar a extensão no VS Code pesquisando na aba "Extensões" por pela extensão _Raspberry Pi Pico_, publicada pela _Raspberry Pi_.

## Passo 3 - Criar um novo projeto

Selecione a extensão na aba lateral esquerda do VSCode. Selecione a versão da placa que possui e utilize o SDK correto (utilize a versão 2.1.1 para Pico 1). Crie um nome para o projeto e selecionar "Criar". Deve-se abrir uma nova janela do aplicativo com a pasta do projeto e os seguintes arquivos
```
/projeto
|__ \build
|__ .gitignore
|__ projeto.c
|__ CMakeList.txt
|__ pico_sdk_import.cmake
```

## Passo 4 - Instalar Kernel FreeRTOS

Iremos instalar o kernel do FreeRTOS dentro do nosso projeto através do repositório online hospedado na plataforma Github. Para isto, inicialize um novo repositório git na pasta do projeto:
```
$ git init
```
Execute o comando para adicionar o kernel como um submódulo:
```
$ git submodule add https://github.com/FreeRTOS/FreeRTOS-Kernel.git
```

A nova estrutura de arquivos deve ser:
```
projeto/
|__ build/
|__ FreeRTOS-Kernel/
|__ .gitignore
|__ projeto.c
|__ CMakeList.txt
|__ pico_sdk_import.cmake
```

## Passo 5 - Configure o Kernel FreeRTOS
O FreeRTOS precisa que você crie um arquivo de configuração. Crie o arquivo `FreeRTOSConfig.h`na raiz do seu projeto, no mesmo nível que o projeto.c. Utilize o arquivo abaixo:
```
#ifndef FREERTOS_CONFIG_H
#define FREERTOS_CONFIG_H

// Configurações essenciais do Kernel
#define configUSE_PREEMPTION                    1
#define configUSE_PORT_OPTIMISED_TASK_SELECTION 0
#define configUSE_IDLE_HOOK                     0
#define configUSE_TICK_HOOK                     0
#define configCPU_CLOCK_HZ                      ( ( unsigned long ) 133000000 ) // Clock correto da Pico
#define configTICK_RATE_HZ                      ( ( TickType_t ) 1000 )
#define configMAX_PRIORITIES                    ( 5 )
#define configMINIMAL_STACK_SIZE                ( ( unsigned short ) 128 )
#define configMAX_TASK_NAME_LEN                 ( 16 )
#define configUSE_16_BIT_TICKS                  0
#define configIDLE_SHOULD_YIELD                 1

// Configurações de alocação de memória (heap_4 é o mais comum)
#define configSUPPORT_DYNAMIC_ALLOCATION        1
#define configTOTAL_HEAP_SIZE                   ( ( size_t ) (20 * 1024) ) // 20KB de heap

// Inclui funções de suporte necessárias para as APIs mais comuns
#define INCLUDE_vTaskPrioritySet                1
#define INCLUDE_uxTaskPriorityGet               1
#define INCLUDE_vTaskDelete                     1
#define INCLUDE_vTaskSuspend                    1
#define INCLUDE_vTaskDelayUntil                 1
#define INCLUDE_vTaskDelay                      1

// Configurações de interrupção para o Cortex-M
#ifdef __NVIC_PRIO_BITS
	#define configPRIO_BITS       __NVIC_PRIO_BITS
#else
	#define configPRIO_BITS       2
#endif

#define configLIBRARY_LOWEST_INTERRUPT_PRIORITY			0x03
#define configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY	0x01
#define configKERNEL_INTERRUPT_PRIORITY 		( configLIBRARY_LOWEST_INTERRUPT_PRIORITY << (8 - configPRIO_BITS) )
#define configMAX_SYSCALL_INTERRUPT_PRIORITY 	( configLIBRARY_MAX_SYSCALL_INTERRUPT_PRIORITY << (8 - configPRIO_BITS) )

#endif /* FREERTOS_CONFIG_H */
```

## Passo 6 - Modifique o CMakelist.txt

Você precisa dizer ao sistema de compilação para encontrar, compilar e vincular o FreeRTOS ao seu programa. Adicione-ao conteúdo do seu CMakeLists.txt o código abaixo. Os comentários explicam o que cada nova linha faz.

```
# --- MODIFICAÇÕES PARA O FreeRTOS COMEÇAM AQUI ---

# 1. Adiciona o subdiretório do FreeRTOS para que o CMake o processe
add_subdirectory(FreeRTOS-Kernel)

# 2. Adiciona os diretórios de "include" para o compilador encontrar os cabeçalhos.
#    - O primeiro (${CMAKE_CURRENT_SOURCE_DIR}) é para encontrar o FreeRTOSConfig.h
#    - Os outros são para encontrar FreeRTOS.h, task.h, etc.
target_include_directories(${CMAKE_PROJECT_NAME} PRIVATE
    ${CMAKE_CURRENT_SOURCE_DIR}
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS-Kernel/include
    ${CMAKE_CURRENT_SOURCE_DIR}/FreeRTOS-Kernel/portable/GCC/ARM_CM0
)

# 3. Vincula (link) a biblioteca do FreeRTOS ao seu executável, além da pico_stdlib
target_link_libraries(${CMAKE_PROJECT_NAME} PRIVATE
    pico_stdlib
    FreeRTOS-Kernel-portable # Este é o alvo CMake criado pelo FreeRTOS
)

# --- FIM DAS MODIFICAÇÕES ---
```

**Pronto!** Você agora pode começar a trabalhar no seu projeto com o FreeRTOS utilizando a Raspberry Pi Pico
