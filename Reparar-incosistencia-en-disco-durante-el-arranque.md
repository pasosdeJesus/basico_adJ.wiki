Si al arrancar su sistema, seguramente después de un mal apagado, ve un mensaje "Automatic chek failed", significa que el disco quedó en un estado inconsistente que requiere una sencilla reparación manual.

![](https://github.com/pasosdeJesus/basico_adJ/raw/master/img/incosistencia-disco.png)


1. Presione [ENTER] para pasar a un interprete de ordenes como superusuario, el aviso que verá ser el símbolo # al comienzo de la línea
2. Ordene reparar inconsistencias sin requerir más intervención del usuario con:
  ```sh
  fsck -y
  ```
3. Una vez vuelva al interprete de ordenes (símbolo # al comienzo de la línea) reinicie con:
  ```sh
  reboot
  ```
4. Después del reinicio, debería poder ingresar normalmente.  Esta es la situacíon más típica. Sin embargo en un el poco usual caso que el procedimiento anterior no logre reparar todo, dejará los fragmentos de los archivos que no logre reparar en el directorio `lost+found` de la subpartición donde estaba.

-----

Agradecimiento por foto de dominio público a Elizabeth Florez