# Configurando a raspcam no raspberry pi OS

As instruções para a configuração da câmera estão no manual do pacote python `picamera2`: [https://datasheets.raspberrypi.com/camera/picamera2-manual.pdf](https://datasheets.raspberrypi.com/camera/picamera2-manual.pdf). Procurar no Capítulo 2 (acessado em 18/04/2023).

Basicamente, você precisa instalar o pacote com:

```bash
sudo apt install -y python3-picamera2
```

Para os usuários do Raspberry Pi OS, isso conterá todas as dependências do X Windows e da GUI, mas elas serão omitidas no Raspberry Pi OS Lite. Se os usuários do OS Lite quiserem usar esses recursos, eles devem executar também:

```bash
sudo apt install -y python3-pyqt5 python3-opengl
```

Segue um exemplo de código do próprio manual:

```python
from picamera2 import Picamera2, Preview
import time
picam2 = Picamera2()
camera_config = picam2.create_preview_configuration()
picam2.configure(camera_config)
# picam2.start_preview(Preview.DRM)
picam2.start()
time.sleep(2)
picam2.capture_file("test.jpg")
```
**Importante**: Deixar desabilitado a configuração legada da câmera no `raspi-config`.
