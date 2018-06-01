Se você quiser conectar seu recalbox em um monitor CRT, você vai precisar de um cabo mini-jack para RCA(p2/rca) como este:
![RPi Audio/Video Socket](https://image.ibb.co/mQCKDJ/rpi_AV_socket.jpg)


Em alguns modelos, a saída de vídeo padrão pode estar na faixa de áudio direito (vermelho)

Faça partição rw com o comando abaixo: 
   
`mount -o remount,rw /boot`    
    

Em seguida, editar o arquivo [[/boot/config.txt|Edit-the-config.txt-file-(EN)]] e **comente todas as linhas que comecem com `hdmi_`**, e adicione um dos **sdtv_mode** suportados:

```
sdtv_mode=0    Normal NTSC   
sdtv_mode=1    Japanese version of NTSC – no pedestal  
sdtv_mode=2    Normal PAL   
sdtv_mode=3    Brazilian version of PAL – 525/60 rather than 625/50, different subcarrier
``` 

e, finalmente, adicione ``` hdmi_ignore_hotplug=1``` para forçar o adaptador

Se você estiver usando o Recalbox OS 4.0 ou superior, o arquivo de configuração deverá estar como **somente leitura**. Você vai precisar usar **Noobs** para editar o arquivo de configuração:

Conecte um teclado usb e aperte Shift na inicialização para acessar o menu de recuperação. Em seguida, aperte "e" para entrar no menu de edição, e faça as alterações aqui. Você pode alternar o mapeamento da linguagem do teclado com a tecla "l" e "k". https://github.com/recalbox/recalbox-os/wiki/Edit-the-config.txt-file-(EN)

Seu [[config.txt|Edit-the-config.txt-file-(EN)]] deverá ficar assim:

```
sdtv_mode=2
hdmi_ignore_hotplug=1
```

Em seguida, edite [[recalbox.conf|recalbox.conf-(EN)]] e definir o _global.videomode_ para **default**:
```
global.videomode=default
```

O último mas não menos importante, desativar o filtro suave e todos os shaders em jogos a partir do menu ES (START -> MENU DO JOGO) para obter a imagem original de todos os sistemas!

Divirta-se!

Traduzido de: https://github.com/recalbox/recalbox-os/wiki/Connect-your-recalbox-to-a-CRT-with-composite-(EN)
