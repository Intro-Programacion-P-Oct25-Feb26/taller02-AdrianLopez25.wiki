Welcome to the taller02-AdrianLopez25 wiki!
# Taller 2 (Laboratorio): Configuración de uso de Git y GitHub

## Actividades

En el presente repositorio realizar la siguientes tareas:
1. Clonar (git clone) el repositorio en sus máquinas personales; usar git-bash
<img width="719" height="179" alt="Captura de pantalla 2025-10-16 115929" src="https://github.com/user-attachments/assets/904c9477-b41c-413c-8e63-e4dc830543db" />

2. Crear un proyecto con el **IDE de programación Netbeans**, llamado **proyecto01**, el proyecto debe **ser ubicado en la carpeta** creada mediante el proceso de clonación.
<img width="1912" height="1131" alt="image" src="https://github.com/user-attachments/assets/fe83464c-0b12-42ab-8327-c04e5a1ffd4e" />

3. En la clase Java (.java) creada mediante el proyecto de Netbeans, agregar el siguiente texto, **dentro del método main**, para que se presente dicha información al ejecutar el programa:

```
Ejemplo básico de Java
Versionado a través de Git
Manejado desde GitHub
```
  Recuerde usar la sentencia

```java
System.out.println("Ejemplo básico de Java Versionado a través de Git Manejado desde GitHub");
```
<img width="1912" height="1116" alt="image" src="https://github.com/user-attachments/assets/8600803e-b38c-4c0c-9ed8-3c710d86e274" />

4. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada, pwd)
<img width="607" height="58" alt="image" src="https://github.com/user-attachments/assets/a391456b-000e-4cdd-9e5e-25008615d349" />

5. Ejecutar el comando

```
git status
```
Analizar la salida en consola
<img width="717" height="217" alt="image" src="https://github.com/user-attachments/assets/67bf10da-135e-4587-8565-8f01681a806b" />

6. Ejecutar el comando

```
git add .
```
<img width="717" height="72" alt="image" src="https://github.com/user-attachments/assets/953c6a4d-86ed-48dc-9d38-e006148b724f" />

7. Ejecutar el comando

```
git commit -a -m "primer commit"
```
<img width="717" height="230" alt="image" src="https://github.com/user-attachments/assets/9b74b3b7-7643-4c28-8309-c85aecef04ca" />

8. Ejecutar el comando

```
git push
```
Es posible que deba usar el proceso de autenticación con el token (creado previamente)
<img width="771" height="215" alt="image" src="https://github.com/user-attachments/assets/27e54e78-8254-4be5-ae98-3eb606dcb091" />

9. Verificar que el repositorio en su cuenta de GitHub esté actualizado; en caso de no estar actualizado, **debe revisar los casos previos**.

10. Regresar al IDE Netbeans, en su máquina persona y modificar la clase de Java creada en el proyecto de Netbeans, con el siguiente texto, para que se muestre cuando se ejecute el programa:

```
Ejemplo de Java
Manejado desde GitHub
Versionado a través de Git
Creado por <ubicar su usuario de github>
```
<img width="1911" height="1135" alt="image" src="https://github.com/user-attachments/assets/08a5ea75-e2e3-43ce-8cfe-34dde8f09b4e" />

11. Ejecutar el comando

```
git add .
```
En esta **circunstacia el comando git add sería opcional**; pues, no hay archivos nuevos que gestionar, solo archivos modificados.

<img width="752" height="63" alt="image" src="https://github.com/user-attachments/assets/3cdf9b10-47a6-41f8-a1ee-1e33413236c1" />

12. Ejecutar el comando

```
git commit -a -m "segundo commit"
```
<img width="766" height="93" alt="image" src="https://github.com/user-attachments/assets/fd4d406c-a7b6-4887-8c7a-307031c5324f" />

13. Ejecutar el comando

```
git push
```
<img width="775" height="235" alt="image" src="https://github.com/user-attachments/assets/db347095-8bf9-4259-acf1-e8744dc0cbae" />

14. Verificar que el repositorio en su cuenta de github esté actualizado.

15. Crear un proyecto con el **IDE de programación Netbeans**, llamado proyecto02, el proyecto debe ser ubicado en la carpeta creada mediante el proceso de clonación.
16. En la clase de Java creada mediante el proyecto de Netbeans, agregar el siguiente texto, para que se presente al ejecutar el programa:

```
Ejemplo dos básico de Java
Versionado a través de Git
Manejado desde GitHub
Además se usar GitHubClassroom
```
<img width="1901" height="1137" alt="image" src="https://github.com/user-attachments/assets/427245a0-0673-45b1-831c-86b2f6e0916f" />

17. Regresar al git-bash (verificar que estemos dentro de la carpeta clonada)
18. Ejecutar el comando

```
git status
```
Analizar la salida en consola
<img width="765" height="291" alt="image" src="https://github.com/user-attachments/assets/4f0ad85f-6d94-4c0c-b157-e25b5d391b33" />

19. Ejecutar el comando

```
git add .
```
<img width="721" height="61" alt="image" src="https://github.com/user-attachments/assets/36e4a2f5-2bf6-4348-8e45-1fac57a41dc9" />


20. Ejecutar el comando

```
git commit -a -m "tercer commit, trabajando con Git y GitHubClassroom"
```
<img width="752" height="215" alt="image" src="https://github.com/user-attachments/assets/f0528601-d02b-4eef-a277-7d48cfa63ae9" />

21. Ejecutar el comando

```
git push
```
<img width="758" height="222" alt="image" src="https://github.com/user-attachments/assets/6c586774-c17e-4c16-b3c1-0defc2f720fe" />

22. Verificar que el repositorio en su cuenta de **GitHub** esté actualizado.

23. Simular un cambio remoto, para ello se generará un cambio directo en la plataforma GitHub

* Localiza el archivo README.md
* Haz clic en el ícono de edición (lápiz) para modificar el archivo directamente en GitHub.
* Agrega una línea de texto simple, como:

```md
# Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
```
* Haz Commit del cambio directamente en la interfaz web de GitHub (usando el botón "Commit changes")
* **Atención**: El repositorio en GitHub tiene un commit que tu máquina local aún no tiene.

24. Sincronizar cambios a la Máquina Local (Usando git pull)
* Regresar a Git-Bash en tu máquina local (dentro de la carpeta clonada)
* Analizar la salida en consola: Git mostrará que ha descargado un commit y ha fusionado (merged) los cambios en tu rama local.
<img width="768" height="252" alt="image" src="https://github.com/user-attachments/assets/51a10580-cf61-45b6-9731-9ab58021f3d7" />

25. Verificar la integración del Cambio

* Abrir el archivo README.md y verificar que la línea que agregaste en GitHub
* # Cambio en GitHub
* Este cambio fue hecho directamente en GitHub
