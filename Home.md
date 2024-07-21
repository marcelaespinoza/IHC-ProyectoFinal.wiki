# Manual de instalación y despliegue Ball ball revolutionx
Este presente proyecto está abierto a futuras mejoras y colaboraciones para perfeccionar la experiencia inmersiva y funcional. Por ello a continuación se detalla el plan para poder ejecutarlo en unity. 

## Requesitos previos 

Para este proyecto es necesario contar con la versión 2022.3.23f1 de unity.

Así, se debe crear una escena 3D definir un nombre adecuado y organización a la que pertenecerá. Luego, se debe instalar el asset de Meta Interaction SDK desde el asset store de unity.
## Importación

Con los requisitos previos instalados, es posible ahora importar el paquete [[ProyectoIHCBallBallRev.unitypackage](https://github.com/marcelaespinoza/IHC-ProyectoFinal/blob/main/ProyectoIHCBallBallRev.unitypackage)] del GitHub. Para ello se va a Assets -> import package y se selecciona el archivo para poder importarlo en su totalidad. 
## Build settings
Importando el paquete se procede a definir las propiedades de construcción. 
Primero se debe cambiar a plataforma Android, una vez en esta plataforma se debe abrir todas las escenas a usar (Menu, PorteroScene y simi2) y modificar los parámetros para que queden igual que la imagen

![image](https://github.com/user-attachments/assets/42a314b2-43c6-4296-a2ec-538b791440ab)

Luego, se va player settings y se instala XR plug-in management y se oculus para android (en caso se quiera usar quest link se activa también para PC)

![image](https://github.com/user-attachments/assets/b4eb70f6-2c47-476d-b356-40f3a39e7a24)

En la sección de oculus definir los parámetros como la imagen descrita

![image](https://github.com/user-attachments/assets/77fba0d9-b367-4f96-a6de-cb5d507e8d9a)

Se procede a las configuraciones del Player y se verifica que los siguientes parámetros estén definidos con los siguientes valores

![image](https://github.com/user-attachments/assets/c4c27e56-5a0a-4f93-a472-7c7760a476ab)
![image](https://github.com/user-attachments/assets/26806461-10a2-4ec2-84b3-8648827c7853)
![image](https://github.com/user-attachments/assets/b5f0c31d-2083-4206-8fdb-e5e0b6e5af70)

Y para finalizar se puede definir las propiedades de la calidad para los quest (opcional)

![image](https://github.com/user-attachments/assets/6785ceca-39ad-4802-b4bf-e731ada2d7e3)
![image](https://github.com/user-attachments/assets/24f98785-dbc6-4b21-9315-8edb92f7858b)