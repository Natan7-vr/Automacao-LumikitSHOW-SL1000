# Automacao-LumikitSHOW-SL1000

## Introdução

Esse algoritmo foi projetado para facilitar a abertura do aplicativo LumikitSHOW utilizando a interface USB SL1000, ele realiza a criação de uma janela de carregamento e a abertura dos apps necessários para a utilização correta do LumikitSHOW, em sua devida ordenação.

É necessário a abertura de um software do FreeStyle para a utilização da interface SL1000 no LumikitSHOW, o Art-Net, isso se dá porque o LumikitSHOW não utiliza mais, desde 2011, interfaces USB para DMX mas sim apenas Ethernet para DMX.

Esse algoritmo foi projetado para ser inicializado logo após inicializar o computador, utilizando o agendador de tarefas do Windows, sendo explicado como configurar essa tarefa no tópico 'Agendador de Tarefas'.

A janela de carregamento foi projetada para que o usuário possa ter a certeza de que o software da automação de fato está em andamento e evitando que seja aberto mais de uma vez manualmente, isso pois ficará cerca de dois minutos em espera, projetado dessa maneira por conta do computador utilizado por este aplicativo, tratasse de um notebook antigo e lento, utilizando Windows 8.1, levando aproximadamente esse tempo para sua inicialização correta do sistema operacional. Para alterar esse tempo de espera e demais constantes consulte o tópico 'Procedimentos'.

## Procedimentos:

É necessário ter instalado o Python e os apps LumikitSHOW, o FreeStyle e realizar a configuração da interface tanto no Art-Net quanto no LumikitSHOW conforme especificado no documento XXXX.txt.

Após, deve ser baixado os arquivos, colocados em uma nova pasta chamada 'Automacao', movida para dentro da pasta do LumikitSHOW.

Após, verifique e altere as seguintes constantes, com seus corretos diretórios:

- Diretório do app Art-Net do FreeStyler: DIR_FREESTYLE_ARTNET = r"C:\FreeStyler\Art-Net to DMX.exe"
- Diretório pai do LumikitSHOW: DIR_PAI_LUMIKIT = r"C:\Program Files\Lumikit"

Após, você pode realizar a abertura do app tendo o python instalado, através do arquivo .py, ou realizar a transformação deste em .exe realizando o seguinte procedimento descrito em "Geração do Executável";

OBS: Se desejado alterar o tempo de abertura do aplicativo, altere o valor da constante TEMPO_ESPERA_MS em valor em milissegundos, está programado para 120000ms, equivalente a 2min.

## Funcionamento:

Ele irá realizar os seguintes procedimentos:

- Criar a janela de carregamento, com o intuito de prevenir erros na abertura se tratar-se de um computador antigo; 
- Inicializar o programa Art-Net, do software de iluminação FreeStyle com a interface pré-configurada;
- Inicializar o programa LumikitACAP, utilizado para detecção automática do tempo da música atual do evento através do som, já configurando o microfone;
- Inicializar o programa LumikitSHOW, com a interface pré-configurada.

## Geração do Executável:

## Agendador de Tarefas:

Abra o agendador de tarefas, procurando na aba de pesquisa ou apertando a tecla 'Win'.

Selecione a 'Biblioteca do Agendador de Tarefas'.

Clique em 'Criar Tarefa...'.

Geral:

- Digite um nome para essa tarefa, como 'automacaoLumikit';
- Selecione a flag 'Executar com privilégios mais altos'.

Disparadores:

- Clique em novo e adicione dois disparadores, 'Ao fazer logon' e 'Ao inicializar', deixe como habilitado.

Ações:

- Ação: 'Iniciar um programa';
- Programa/script: Coloque o diretório do arquivo 'b.bat' que está dentro da pasta 'Automacao', como 'C:\Program Files\Lumikit\Automacao\b.bat'.

Configurações:

- Ative a flag 'Permitir que a tarefa seja executada por demanda';
- Ative a flag 'Executar a tarefa o mais cedo possível após uma inicialização agendada ter sido perdida';
- Ative a flag 'Se a tarefa em execução não parar quando solicitado, forçar a interrupção'.
