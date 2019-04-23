Si al arrancar su sistema, seguramente después de un mal apagado, ve un mensaje "Automatic chek failed", significa que el disco quedó en un estado inscosisten que requiere reparación manual.

![](https://github.com/pasosdeJesus/basico_adJ/raw/master/img/incosistencia-disco.png)


1. Presione [ENTER] para pasar a un interprete de ordenes como superusuario, el aviso que verá ser el símbolo # al comienzo de la línea
2. En el interprete de ordenes orden repearar incosistencias sin hacerle más preguntas con:
  ```sh
  fsck -y
  ```
3. Una vez vuelva al interprete de ordenes (símbolo # al comienzo de la línea) reinicie con:
  ```sh
  reboot
  ```