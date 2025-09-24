# Instalação 
Para a configuração inicial do freeRTOS, nesse tutorial, utilizaremos o Visual Studio Code (VSCode). Para baixá-lo, acesse: https://code.visualstudio.com/ e clique no retângulo com nome "Download for Windows". Caso esteja usando uma distribuição Linux, como Ubuntu ou Debian, baixe o arquivo .deb disponível em: https://code.visualstudio.com/docs/setup/linux#_install-vs-code-on-linux Após o download, abra o seu shell e execute o comando: sudo apt install ./<file>.deb substituindo o <file> pelo nome do arquivo que foi dado.

Com o VSCode instalado, abra-o e acesse, no menu lateral, um ícone com a descrição de "Extensions". 

<img width="462" height="992" alt="image" src="https://github.com/user-attachments/assets/21972685-4bd0-462c-82d9-272004720ee0" />

Na guia lateral que se abrir, digite: "ESP-IDF". Essa é a extensão nativa do VSCode para o ESP-IDF, que é o ambiente que utilizaremos para programar a nossa ESP32. Selecione o arquivo com nome "ESP-IDF". Uma tela deve ser aberta dentro do VSCode e uma aba com o nome "Extension: ESP-IDF" deve conter as informações sobre a extensão. Na tela aberta, clique em install. 

<img width="1914" height="834" alt="image" src="https://github.com/user-attachments/assets/f59aead9-769d-4c91-82e2-7a407a900191" />

# Configuração

Com a ESP-IDF instalada, vamos agora criar um projeto utilizando essa extensão. Deve ser feito a partir da extensão, para o VSCode se configurar automaticamente para as variáveis de ambiente da ESP-IDF e não termos problemas com chamado de bibliotecas/comandos do FreeRTOS. 
Clique no ícone novo da sua aba lateral esquerda do VSCode, correspondente a ESP-IDF. Depois, na aba lateral que se abrir, clique em advanced. Um menu deve ser aberto contendo a opção New Project Wizard, é ele que iremos utilizar. 
<img width="1914" height="834" alt="image" src="https://github.com/user-attachments/assets/16b6ba32-fb47-4fce-8d0b-5965f094e641" />
Ao clicar, aguarde um tempo até ser perguntado qual ó framework que desejas utilizar. Quando essa opção aparecer, na parte superior do VSCode, clique na distribuição correspondente a que você instalou. 

<img width="1914" height="834" alt="image" src="https://github.com/user-attachments/assets/45404c32-c100-4bf0-a338-712042948f37" />

Uma aba com o nome New Project, com o símbolo da ESP-IDF deve aparecer no VSCode, essa aba corresponde a aba de criação do projeto. 
Dê um nome ao projeto, escolha a pasta que irá alocá-lo, escolha qual placa deseja utilizar, qual o kit que você está utilizando, o mais comum é o ESP-Wrover-Kit 3.3V. A escolha da porta serial que sua esp32 está conectada deve ser feito automaticamente se seu computador já reconhece a ESP32. Caso isso não ocorra, você precisará instalar o drive: cp210x, que é o responsável por dar reconhecimento a ESP32 no windows. Há um tutorial disponível em: https://randomnerdtutorials.com/install-esp32-esp8266-usb-drivers-cp210x-windows/. 

<img width="1914" height="834" alt="image" src="https://github.com/user-attachments/assets/03b5c055-d9db-4a13-b110-7d0a4d82c711" />

Após feitas as configurações, clique em "Choose Template".
Essa nova aba, abrirá diversas opções de exemplo contidas na biblioteca que foi instalada junto ao ESP-IDF. Ela é muito útil para entender como são feitas as configurações iniciais dos pinos, gpios, pwms etc. Explore-a caso nunca tenha tido contato com microcontroladores. 
Para o nosso caso, o mais útil a se explorar dessa biblioteca, é a parte correspondente, diretamente, ao freeRTOS. Isso pois a maioria dos exemplos contém o freeRTOS, mas não o utilizam diretamente, com uso de semáforos, mutex, filas etc. O seu uso é simplesmente para iniciar a esp32. 
Sua aba inicial estará assim:

<img width="1914" height="834" alt="image" src="https://github.com/user-attachments/assets/47797bf7-0355-49db-aeae-8ccc96be2e28" />

Clique onde aparece o retângulo vermelho na imagem e selecione ESP-IDF, dessa forma, os templates correspondentes ao ESP-IDF irão aparecer. 
Na nova aba, no retângulo que aparece "Search Template By Name", digite real_time_stats, ou simplesmente role a barra de rolagem até achar o freertos e o arquivo mencionado.

<img width="1460" height="885" alt="image" src="https://github.com/user-attachments/assets/161a1b4f-1ee5-48a2-a5a1-e4c7dcaa1d07" />

Ao clicar em real_time_stats, sua tela deve ficar assim:

<img width="1460" height="897" alt="image" src="https://github.com/user-attachments/assets/e3fa3251-4c3e-440d-b4fb-8469de5a7870" />

Clique em "Create Project using template real_time_stats"

<img width="1280" height="720" alt="image" src="https://github.com/user-attachments/assets/95e811f5-426e-4e1c-aa4f-3cf1316ff77f" />

O VSCode emitirá um aviso de que a pasta foi criada e perguntará se você quer abrir o projeto em uma nova janela. Clique em Sim/Yes. Esse aviso aparacerá na parte inferior direita da sua tela.

<img width="562" height="142" alt="{165668EC-5192-42E9-9DAB-4C98850F1F7F}" src="https://github.com/user-attachments/assets/ad318cb7-8fc0-481f-a4c7-e86b088ea36c" />

Após clicar em Sim/Yes, uma nova janela do VSCode deve ser iniciada, com uma mensagem "Do you trust the authors of the files in this folder?" Clique em Yes, I trust the authors.

<img width="1914" height="834" alt="image" src="https://github.com/user-attachments/assets/d96e2672-5cf0-4d79-9c10-25faa3c41955" />

Na nova janela aberta, vá na aba lateral esquerda, correspondente a sua pasta, e abra o menu "main". Nele, aparecerá o código C correspondente a programação da ESP32.

<img width="435" height="897" alt="image" src="https://github.com/user-attachments/assets/bbd5ab09-2665-48e6-bbc2-b776d8f200cb" />

Abra-o e explore-o.

# Execução

Para executar o código na ESP32, será necessário buildar o projeto do seu código. Isso é necessário para que o CMakeList indexe para o compilador C do seu computador todos os arquivos necessários para a execução do projeto. Com a instalação da ESP-IDF, o VSCode fica configurado com ícones que representam o build, flash e Monitor Device. A build serve para construir a arquitetura do projeto, então dará todos os itens necessários para sua execução. O flash serve para colocar o código resultante do build no seu dispositivo, no nosso caso a ESP32. Já o Monitor Device serve para visualizar as saídas de print, ou LOGS, colocados no código. 

Com o seu projeto aberto, clique na opção de build presente na barra inferior do VSCode. 

<img width="1553" height="123" alt="image" src="https://github.com/user-attachments/assets/6ca7e85c-0c47-4df7-af87-d78fae695738" />

Isso deverá iniciar o build do seu projeto. A primeira vez, é responsável pela construção inteira do seu projeto e demandará um tempo maior do que as demais vezes que você for "dar build".

Após a build, precisamos agora transferir o arquivo para a ESP32, isso é feito, como explicado, através do flash. Clique no ícone correspondente ao flash para o dispositivo, também presente na barra inferior do VSCode.

<img width="1553" height="123" alt="image" src="https://github.com/user-attachments/assets/e7fd51c6-b273-4b11-99cc-e9b6539f32ee" />

Durante o flash do seu dispositivo, a seguinte mensagem irá aparecer no seu terminal do VSCode:

<img width="1291" height="296" alt="{437CE5A9-65ED-4635-A74B-68BF2C0A2B32}" src="https://github.com/user-attachments/assets/2a5e826f-8c6f-4aaa-83b5-0dcf1e04b83f" />

Isso indica que é necessário que você autorize o flash, isso é, autorize que o VSCode mude o código que está dentro da sua ESP32. A autorização é feita a partir do pressionamento do botão "Boot" presente na placa ESP32. 

<img width="718" height="397" alt="image" src="https://github.com/user-attachments/assets/77809309-c1b0-4cc5-953d-45037bcb8eeb" />

Segure o botão até que a seguinte mensagem apareça no terminal:

<img width="1296" height="292" alt="{DA49931A-94EC-434A-A5CD-2DE7EB652EBD}" src="https://github.com/user-attachments/assets/ffa82428-c411-41fc-8076-fb5eb06b4d7b" />

Após isso, o flash está feito. 

Para visualizar as saídas implementadas no código, selecione o Monitor Device, também presente na aba inferior do VSCode.

<img width="1315" height="99" alt="image" src="https://github.com/user-attachments/assets/fe54ba59-b09c-461f-90b5-85e0edbe6c38" />

Após isso, o monitor será configurado e deverá exibir as mensagens configuradas inicialmente. 

<img width="1083" height="456" alt="image" src="https://github.com/user-attachments/assets/ebe39379-37fd-4b2d-8cc9-7bee6ba20d8e" />

Como exemplo, baixe o repositório e repita os passos aqui descritos, na parte de execução, do repositório: https://github.com/MateusFigueiredof3/Projeto_STR



