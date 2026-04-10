Práctica: Automatización con Scripts en Bash 📜
Autor: Edwind Isaías
Matrícula: 20240318
Entorno: Kali Linux / Ubuntu

📌 1. Script de Backup con Fecha y Hora
Este script comprimirá tu carpeta personal y le asignará un nombre dinámico basado en el tiempo exacto de ejecución.

El Código (backup.sh):
Bash
#!/bin/bash

# 1. Definir el formato de fecha y hora (dd-mm-yyyy:hh:mm)
FECHA=$(date +"%d-%m-%Y:%H:%M")

# 2. Definir el nombre del archivo final
ARCHIVO="backup_ansible_${FECHA}.tar.gz"

# 3. Ejecutar el comprimido de la carpeta /home/ansible
# (Cambiamos a /home/ansible ya que es el usuario de tus prácticas anteriores)
tar -cvzf /tmp/$ARCHIVO /home/ansible

echo "Backup completado exitosamente en /tmp/$ARCHIVO"
✅ Instrucciones de ejecución:
Crea el archivo: nano backup.sh

Dale permisos: chmod +x backup.sh

Ejecútalo: ./backup.sh

📌 2. Script de Red con Nombre Personalizado
Este script captura la configuración de red y te pide por teclado cómo quieres llamar al archivo resultante.

El Código (red.sh):
Bash
#!/bin/bash

# 1. Preguntar al usuario por el nombre del archivo
echo "Introduce el nombre que deseas para el archivo de red (sin extension):"
read NOMBRE

# 2. Ejecutar ifconfig y redirigir la salida al Escritorio
# Nota: Si ifconfig no funciona, usa 'ip addr'
ifconfig > ~/Desktop/${NOMBRE}.txt

echo "La configuracion de red se ha guardado en el Escritorio como ${NOMBRE}.txt"
✅ Instrucciones de ejecución:
Crea el archivo: nano red.sh

Dale permisos: chmod +x red.sh

Ejecútalo: ./red.sh

🛠️ Anticipación de Errores (Troubleshooting)
Error "ifconfig: command not found":  En versiones modernas de Kali o Ubuntu, ifconfig ya no viene por defecto. Si te falla, puedes instalarlo con sudo apt install net-tools -y o cambiar la línea del script por ip addr > ~/Desktop/${NOMBRE}.txt.

Problemas con los dos puntos (:) en el nombre: Algunos sistemas de archivos (especialmente si luego mueves ese archivo a Windows vía Samba) tienen problemas con los : en los nombres de archivos. Si ves que el backup da error, cambia el formato en el script a +"%d-%m-%Y_%H-%M".

Permiso denegado en /home: Si intentas hacer el backup de otro usuario que no sea el tuyo, asegúrate de correr el script con sudo.
