# Instalação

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

Você pode encontrar a extensão no VS Code pesquisando na aba "Extensões" por pela extensão _Raspberry Pi Pico_, publicada pela _Raspberry Pi_





# Configuração