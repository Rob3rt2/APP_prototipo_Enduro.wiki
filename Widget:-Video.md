- O vídeo estará disponível na ultima aba, a de gameplay, ele terá uma descrição do vídeo de gameplay, além de um botão criado na parte inferior direita da tela para pausar e iniciar o video

![image](https://github.com/Rob3rt2/APP_prototipo_Enduro/assets/127865166/96427d71-ae93-4e19-83e2-6d687e44b4ad)

### Principais parâmetros

- super.initState();

- "nome para controle" =  VideoPlayerController.networkUrl() // dar aquela varieavel o controle do player do video

- initializeVideoPlayerFuture = "nome do controle".initialize(); // iniciar vídeo

- VideoPlayer("nome do controle") //o player de video ligado com seu controle

- floattingActionButton: FloatingActionButton(
        onPressed: () // botão para iniciar video

- "nome do controle".pause // pausar o video

- "nome do controle".play // iniciar o video

- icon ( "nome do controle".value.isPlaying ? icon.pause: icon_play_arrow // icone do botão de iniciar, muda quando o video estiver pausado ou passando.