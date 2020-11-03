# Enlace para incribir el seguimiento de las prácticas
[Seguimiento Práctcias](https://docs.google.com/spreadsheets/d/1Fx0r7uo7QZFz02GGq-hxLkfFz0gDjVkR0MKqKDfcrAE/edit?usp=sharing)

***
## Errores que pueden ocurrir:

**Locust**

Desde VirtualBox:

* Si se te lanza bien pero no puedes abrir la url 0.0.0.0:8089. Desde la configuración de la máquina virtual en red. En avanzado, añadid una nueva regla que sea 8089, 8089. A la hora de abrir el Locust visualizer ahora en vez de poner 0.0.0.0:8089 ponéis localhost:8089 y listo.

* Si da algún otro error prueba reisntalar Locust o asegurarse de tenéis la versión mas moderna del repositorio.

**gen_census.py**

* Acordadse de cambiar el usuario y password a los valores correctos

**Pruebas de vista o Selenium**

* Comrpobad que teneis el geckodriver de chromium.
* Si os falla una prueba compprobad que tenéis bien configurado el SetUp. El inicio de estas pruebas debería ser siempre así:

```python
from django.test import TestCase
from django.contrib.staticfiles.testing import StaticLiveServerTestCase

from selenium import webdriver
from selenium.webdriver.support.ui import WebDriverWait
from selenium.webdriver.common.by import By
from selenium.webdriver.support import expected_conditions as EC
from selenium.webdriver.common.keys import Keys

from base.tests import BaseTestCase

class TestX(StaticLiveServerTestCase):
  
  def setUp(self):   
    self.base = BaseTestCase()
    self.base.setUp()
    
    options = webdriver.ChromeOptions()
    options.headless = True
    
    self.driver = webdriver.Chrome(options=options)
    
    super().setUp()
  
  def tearDown(self):
    super().tearDown()
    self.driver.quit()

    self.base.tearDown()

  def test_X(self):
```

