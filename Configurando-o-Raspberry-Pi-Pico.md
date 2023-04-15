# Raspberry Pi Pico

O Raspberry Pi Pico é uma placa de desenvolvimento de microcontrolador de baixo custo lançada pela Raspberry Pi Foundation em janeiro de 2021. Diferente das outras placas Raspberry Pi, que são baseadas em microprocessadores, o Pico utiliza um microcontrolador, tornando-o adequado para projetos de baixo consumo de energia e aplicações de tempo real.

## Principais características do Raspberry Pi Pico:

- Chip RP2040: Microcontrolador dual-core ARM Cortex-M0+ desenvolvido pela Raspberry Pi Foundation, com frequência de clock de até 133 MHz.
- Memória: 264KB de SRAM e 2MB de memória Flash interna.
- GPIO: 26 pinos GPIO multifuncionais, incluindo 3 entradas analógicas.
- Interfaces: Suporte para protocolos de comunicação como I2C, SPI e UART.
- Alimentação: Funciona com alimentação via USB (5V) ou por uma fonte de alimentação externa (1,8V a 5,5V).
- Programação: Suporte para programação em C/C++ usando o SDK oficial e em MicroPython, uma variante do Python otimizada para microcontroladores.

O Raspberry Pi Pico é ideal para projetos de eletrônica e Internet das Coisas (IoT) que requerem controle em tempo real, baixo consumo de energia e operação autônoma, como sensores ambientais, automação residencial, robótica e dispositivos vestíveis.

## Configurando o Raspberry Pi Pico

O Raspberry Pi Pico, no sistema deste projeto, funciona conectado ao Raspberry Pi zero 2 w pelo cabo USB. Utiliza-se um adaptador micro-usb para micro-usb para fazer a conexão. O Cabo é ligado na porta usb OTG do Raspberry Pi zero 2 w.

No Raspberry Pi OS, utilizamos uma metodologia para programar o pico sem a necessidade resetá-lo pelo botão. Dessa forma, é possível atualizar o arquivo main.py gravado no interior do pico apenas por comandos de terminal. É importante ressaltar que o Raspberry Pi zero 2 w, no interior da DBO pode ser acessado por SSH. Aqui estão os passos para configurar e executar um arquivo Python no Pico através do Raspberry Pi Zero 2 W:

1. Certifique-se de ter uma conexão SSH configurada e funcionando no Raspberry Pi Zero 2 W.

2. Conecte o Raspberry Pi Pico ao Raspberry Pi Zero 2 W usando um cabo micro USB.

3. Instale a ferramenta minicom no Raspberry Pi Zero 2 W, caso ainda não o tenha feito:

```bash
sudo apt-get install minicom
```
4. Instale a ferramenta ```rshell``` no Raspberry Pi Zero 2 W. A ferramenta ```rshell``` permite que você gerencie arquivos e execute comandos no Pico através de uma conexão serial. Para instalar o ```rshell```, você pode usar o seguinte comando:

```bash
pip install rshell
```
**Nota:** se não tiver o pip instalado instale com ```sudo apt-get install python3-pip```.

5. Inicie o ```rshell``` e conecte-se ao Raspberry Pi Pico através do Raspberry Pi Zero 2 W. O dispositivo Pico geralmente aparece como ```/dev/ttyACM0```. Use o seguinte comando:

```bash
rshell -p /dev/ttyACM0
```

6. Agora você deve estar conectado ao Raspberry Pi Pico através do ```rshell```. Use o comando ```ls``` para listar os arquivos presentes no Pico:

```bash
ls /pyboard
```

7. Para copiar um arquivo Python do Raspberry Pi Zero 2 W para o Raspberry Pi Pico, use o comando ```cp``` no ```rshell```. Por exemplo, para copiar o arquivo my_script.py do diretório atual do Raspberry Pi Zero 2 W para o Pico, use:

```bash
cp my_script.py /pyboard
```

8. Após copiar o arquivo Python para o Raspberry Pi Pico, você pode executá-lo usando o comando `repl` no `rshell`. Inicie o REPL do Pico com o comando:

```bash
repl
```

9. No REPL do Pico, importe e execute o script usando o seguinte comando (substitua `my_script` pelo nome do arquivo Python sem a extensão .py):

```python
import my_script
```

10. Após executar o script, você pode sair do REPL pressionando `Ctrl-X`.

11. Para desconectar o `rshell` do Pico, digite `exit`.

## Reset do Pico

É possível resetar o Raspberry Pi Pico pelo `rshell`. Quando estiver conectado ao Pico através do `rshell`, você pode usar o comando `reset` para reiniciar a placa.

O Raspberry Pi Pico será reiniciado e iniciará a execução do script `main.py` ou `boot.py` (se houver) presente na memória flash do Pico. Note que, após resetar o Pico, a conexão `rshell` pode ser encerrada e você terá que reconectar usando o comando `rshell -p /dev/ttyACM0` novamente.

Lembre-se de que o comando `reset` no `rshell` é útil para reiniciar o Pico, mas não para colocá-lo no modo de bootloader USB. Para entrar no modo de bootloader USB, você ainda precisará pressionar fisicamente o botão BOOTSEL no Pico.
