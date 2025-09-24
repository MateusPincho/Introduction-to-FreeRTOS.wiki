# Instalação 
Para a configuração inicial do freeRTOS, nesse tutorial, utilizaremos o Visual Studio Code (VSCode). Para baixá-lo, acesse: https://code.visualstudio.com/ e clique no retângulo com nome "Download for Windows". Caso esteja usando uma distribuição Linux, como Ubuntu ou Debian, baixe o arquivo .deb disponível em: https://code.visualstudio.com/docs/setup/linux#_install-vs-code-on-linux Após o download, abra o seu shell e execute o comando: sudo apt install ./<file>.deb substituindo o <file> pelo nome do arquivo que foi dado.

Com o VSCode instalado, abra-o e acesse, no menu lateral, um ícone com a descrição de "Extensions". 
<img width="462" height="992" alt="image" src="https://github.com/user-attachments/assets/21972685-4bd0-462c-82d9-272004720ee0" />
Na guia lateral que se abrir, digite: "ESP-IDF". Essa é a extensão nativa do VSCode para o ESP-IDF, que é o ambiente que utilizaremos para programar a nossa ESP32. Selecione o arquivo com nome "ESP-IDF". Uma tela deve ser aberta dentro do VSCode e uma aba com o nome "Extension: ESP-IDF" deve conter as informações sobre a extensão. Na tela aberta, clique em install. 
<img width="1914" height="660" alt="image" src="https://github.com/user-attachments/assets/f59aead9-769d-4c91-82e2-7a407a900191" />

# Configuração

Com a ESP-IDF instalada, vamos agora criar um projeto utilizando essa extensão. Deve ser feito a partir da extensão, para o VSCode se configurar automaticamente para as variáveis de ambiente da ESP-IDF e não termos problemas com chamado de bibliotecas/comandos do FreeRTOS. 
Clique no ícone novo da sua aba lateral esquerda do VSCode, correspondente a ESP-IDF. Depois, na aba lateral que se abrir, clique em advanced. Um menu deve ser aberto contendo a opção New Project Wizard, é ele que iremos utilizar. 
<img width="1914" height="834" alt="image" src="https://github.com/user-attachments/assets/16b6ba32-fb47-4fce-8d0b-5965f094e641" />

