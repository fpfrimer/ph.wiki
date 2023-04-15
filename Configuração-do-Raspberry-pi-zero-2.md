# Raspberry PI

O Raspberry Pi e o Raspberry Pi Zero 2 W são computadores em placa única (Single Board Computers - SBC) desenvolvidos pela Raspberry Pi Foundation. Esses dispositivos são projetados para oferecer uma solução compacta e acessível para projetos de computação, educação e eletrônica.

O Raspberry Pi é uma série de computadores em placa única que vem em diferentes modelos, como o Raspberry Pi 3, Raspberry Pi 4 e outros. Esses dispositivos possuem processadores ARM de vários núcleos, memória RAM e várias interfaces, como USB, HDMI, GPIO, Ethernet, entre outras. Eles são capazes de executar sistemas operacionais baseados em Linux, como o Raspberry Pi OS (anteriormente chamado de Raspbian) e outras distribuições compatíveis. O Raspberry Pi é ideal para uma ampla variedade de projetos, como automação residencial, servidores de mídia, estações meteorológicas e muito mais.

## Raspberry Pi Zero 2 W

O Raspberry Pi Zero 2 W é uma versão compacta e de baixo custo da família Raspberry Pi. Ele possui um processador ARM Cortex-A53 quad-core de 1 GHz e 512 MB de RAM LPDDR2. Embora seja menor em tamanho e capacidade de processamento em comparação com outros modelos de Raspberry Pi, ele ainda é bastante versátil e pode ser usado em projetos onde o espaço e o consumo de energia são fatores importantes.



![SparkFun Electronics](https://upload.wikimedia.org/wikipedia/commons/b/b5/18713-Raspberry_Pi_Zero_2_W-04_%28cropped%29.jpg)
<cite>SparkFun Electronics</cite>


O Raspberry Pi Zero 2 W inclui conectividade sem fio, como Wi-Fi 802.11 b/g/n e Bluetooth 4.2 Low Energy (BLE). Além disso, ele possui um slot para cartão microSD, uma porta mini HDMI, uma porta micro USB para alimentação e outra para conexão de periféricos (por meio de um adaptador USB OTG), e um conector de 40 pinos GPIO não soldado. É importante notar que o Raspberry Pi Zero 2 W não possui uma porta Ethernet e nem conectores USB de tamanho padrão.

São dispositivos ideais para projetos de IoT (Internet das Coisas), prototipagem rápida, aprendizado de programação e eletrônica, e outras aplicações que requerem computação embarcada de baixo custo.

## Raspberry Pi OS

O Raspberry Pi OS é um sistema operacional baseado em Debian Linux, desenvolvido e mantido pela Raspberry Pi Foundation, especialmente otimizado para os dispositivos Raspberry Pi. Ele oferece uma experiência de usuário simplificada e é ideal para iniciantes e usuários avançados que desejam trabalhar com Raspberry Pi.

A versão de 64 bits do Raspberry Pi OS é uma variante do sistema operacional que foi projetada para tirar proveito das capacidades dos processadores ARM de 64 bits, como os encontrados no Raspberry Pi 3 e no Raspberry Pi 4. A versão de 64 bits permite que os usuários utilizem mais memória RAM e execute aplicativos com melhor desempenho e eficiência.

## Configuração do Raspberry pi zero 2 w para o projeto

O projeto utiliza um **Raspberry Pi zero 2 w** para a aquisição de imagens e dados dos sensores, assim como um Raspberry Pi pico.

## Sistema operacional

Foi utilizado o Raspberry pi OS Lite de 64 bits, disponível para download no site [https://www.raspberrypi.com/software/](https://www.raspberrypi.com/software/). Foi utilizado o aplicativo Raspberry Pi Imager, disponível no mesmo site, para a gravação da imagem no cartão de memória.

## SSH

SSH (*Secure Shell*) é um protocolo de rede criptografado que permite a comunicação segura entre dois dispositivos através de uma rede não segura, como a internet. Ele é comumente usado para acesso remoto a servidores e outros dispositivos de rede, permitindo que usuários se conectem e gerenciem sistemas de forma segura e eficiente. O SSH criptografa todo o tráfego de dados entre os dispositivos, garantindo que as informações sejam protegidas contra hackers e outras ameaças à segurança.

Para nos conectarmos ao Raspberry pi zero 2 w utilizamos SSH. Para habilitar o SSH no Raspberry Pi utilizamos o raspi-config, atrvés das seguintes etapas:

1. Iniciamos o Raspberry Pi e fizemos login (tty0).

2. Digitamos o seguinte comando para abrir o raspi-config:

```bash
sudo raspi-config
```

3. Usamos as teclas de seta para navegar até a opção "Interfacing Options".

4. Selecionamos a opção "SSH".

5. Escolhemos "Yes" e pressionamos Enter para habilitar o SSH.

6. Por fim, saímos do raspi-config.

Reiniciamos o Raspberry Pi para que as mudanças tivessem efeito.

