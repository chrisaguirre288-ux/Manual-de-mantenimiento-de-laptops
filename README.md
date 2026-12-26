# Manual de mantenimiento de laptops
Guía técnica de diagnóstico, mantenimiento preventivo y optimización de equipos Windows.
<img width="1536" height="1024" alt="image" src="https://github.com/user-attachments/assets/c83d6745-af01-47a5-8b66-437876daf040" />






# diagnóstico inicial
**1. Identificar las características**

Presiona Win + R, escribe: msinfo32

identificar estos datos:
- Fabricante y modelo.
- Procesador.
- Memoria RAM instalada.
- Versión y edición de Windows.
- Tipo de sistema (64 bits o 32 bits).
- Versión de BIOS.

 Administrador de tareas con Ctrl + Shift + Esc.

 Entra en Rendimiento:
- CPU: modelo y porcentaje de uso.
- Memoria: cantidad instalada y velocidad.
- Disco: tipo de almacenamiento y actividad.
- Wi-Fi: estado de conexión.

¿Qué debes considerar normal?

CPU en reposo-Generalmente 1–15%
RAM en reposo-Depende de la capacidad y programas
Disco en reposo-Actividad generalmente baja
Temperatura-Depende del procesador y carga
Windows-Sin errores críticos recurrentes

**2. Preguntar al propietario**
- ¿La laptop está lenta?
- ¿Tarda mucho en encender?
- ¿Se calienta demasiado?
- ¿Se descarga rápidamente?
- ¿Se congela o presenta errores?
- ¿Tiene problemas de Wi-Fi, audio o Bluetooth?
- ¿Hay archivos importantes que deban conservarse?


# PASO 1. Limpieza física externa
<img width="750" height="450" alt="image" src="https://github.com/user-attachments/assets/f461fe0e-df29-4b96-8970-b5d9f8ebc1f2" />

**1.1 Pantalla**
Cómo revisar:
- Busca manchas.
- Revisa si tiene polvo acumulado.
- Comprueba si existen rayones o zonas con iluminación irregular.
- Abre una imagen blanca y otra negra para identificar posibles anomalías.
Cómo limpiar:
1. Apaga la laptop.
2. Desconecta el cargador.
3. Utiliza un paño de microfibra limpio.
4. Si hace falta, humedece ligeramente el paño con un producto apto para pantallas.
5. Limpia suavemente sin ejercer presión.
Nunca hagas esto:
- Rociar líquido directamente sobre la pantalla.
- Utilizar alcohol doméstico, limpiavidrios o cloro.
- Presionar la pantalla con fuerza.

**1.2 Teclado**
Cómo revisar:
- Comprueba si todas las teclas responden.
- Busca teclas atascadas.
- Revisa acumulación de polvo.
- Comprueba si hay teclas flojas o dañadas.
Cómo limpiar:
1. Apaga el equipo.
2. Inclínalo ligeramente.
3. Utiliza una brocha suave.
4. Retira el polvo superficial.
5. Utiliza aire comprimido apto para electrónica, si dispones de él, siguiendo las instrucciones del fabricante.

**1.3 Touchpad**
Comprueba:
- Movimiento del cursor.
- Clic izquierdo y derecho.
- Gestos multitáctiles.
- Respuesta al tocar.
Límpialo con microfibra ligeramente humedecida.

**1.4 Puertos**
<img width="2000" height="1333" alt="image" src="https://github.com/user-attachments/assets/0ff35177-52b7-41bf-a163-ad9ded828f36" />
Revisa:
- USB.
- HDMI.
- Entrada de audífonos.
- Entrada de alimentación.
- Lector SD, si tiene.
Comprueba que no haya suciedad visible, corrosión o conectores flojos.

No introdusir objetos metálicos, agujas ni líquidos en los puertos.

**1.5 Carcasa y bisagras**
Comprueba:
- Grietas.
- Tornillos faltantes.
- Carcasa deformada.
- Bisagras flojas.
- Ruidos anormales al abrir y cerrar.
Si hay deformación o separación de la carcasa, especialmente cerca de la batería, detén el uso y solicita revisión técnica.

Resultado esperado del paso 1: equipo limpio exteriormente, sin daños visibles y con sus controles físicos funcionando.


# PASO 2. Limpieza y optimización de Windows
<img width="1120" height="812" alt="image" src="https://github.com/user-attachments/assets/f7e615d2-c906-4bec-9f1c-846f067fdda2" />
<img width="1570" height="1226" alt="image" src="https://github.com/user-attachments/assets/b1a5f509-8254-4d4e-ad04-e7113591b430" />
<img width="375" height="454" alt="image" src="https://github.com/user-attachments/assets/f976593b-4b38-4f81-8de6-0850f6c26d89" />
<img width="976" height="661" alt="image" src="https://github.com/user-attachments/assets/0cccf52e-a8b2-4fed-a292-eacdc17ab48e" />
<img width="547" height="420" alt="image" src="https://github.com/user-attachments/assets/4f00d17c-99cf-45bb-98bd-8e590192153a" />
<img width="924" height="901" alt="image" src="https://github.com/user-attachments/assets/ecceb0bb-adfc-47d9-b1f9-f7ca9be2dc55" />

**2.1 Revisar el almacenamiento**

Cómo hacerlo:
1. Abre Configuración.
2. Entra en Sistema.
3. Selecciona Almacenamiento.
4. Espera a que Windows analice el disco.
5. <img width="667" height="222" alt="image" src="https://github.com/user-attachments/assets/d15bf8e3-12a3-42e5-8c2f-5137bdc54fc9" />

Cómo corregir problemas:
1. Entra en Archivos temporales.
2. Espera a que aparezcan las categorías.
3. Revisa qué elementos puedes eliminar.
4. Selecciona temporales, miniaturas y otros residuos que no necesites.
5. Pulsa Quitar archivos.

Precaución
No selecciones Descargas, instalaciones anteriores de Windows o archivos personales sin comprobarlos. Tampoco elimines archivos de carpetas del sistema manualmente.

**2.2 Revisar programas de inicio**
Cómo hacerlo:
1. Pulsa Ctrl + Shift + Esc.
2. Abre Aplicaciones de inicio.
3. Observa los programas configurados para iniciarse con Windows.
4. <img width="487" height="228" alt="image" src="https://github.com/user-attachments/assets/037c15d3-6858-4f61-9da0-d0fab550791c" />

¿Qué puedes desactivar?

Generalmente, si el propietario no los necesita al iniciar:
- Lanzadores de juegos.
- Aplicaciones de música.
- Aplicaciones de mensajería.
- Programas auxiliares innecesarios.

¿Qué debes conservar?
- Antivirus y herramientas de seguridad.
- Controladores de audio.
- Servicios de gráficos.
- Herramientas de teclado y touchpad.
- Utilidades importantes del fabricante.
No desactives servicios de Windows al azar.

**2.3 Revisar aplicaciones instaladas**
Entra en:<img width="582" height="27" alt="image" src="https://github.com/user-attachments/assets/944c0e86-73d7-4989-88be-b917b27c2a37" />

Revisa los programas que aparecen.

Clasifícalos en tres grupos:
- Necesarios: Office, navegadores, controladores, programas educativos.

- Opcionales: aplicaciones que el propietario no utiliza.

- Sospechosos: programas desconocidos, publicidad invasiva o software que no fue autorizado.
Cómo corregir:

Si encuentras una aplicación innecesaria:
1. Comprueba su nombre y fabricante.
2. Pregunta al propietario si la utiliza.
3. Verifica que no sea un componente del fabricante o de Windows.
4. Si tienes autorización, desinstálala desde Configuración.

No desinstales programas de monitoreo o gestión del equipo.

**2.4 Limpiar archivos temporales adicionales**
Presiona Win + R y escribe: %temp%

1. Selecciona los archivos que puedas eliminar.
2. Pulsa Supr.
3. Si Windows indica que un archivo está en uso, omítelo.

Después puedes repetir con: temp

Y también abrir: cleanmgr

**2.5 Revisar actualizaciones de Windows**

Entra en:<img width="311" height="21" alt="image" src="https://github.com/user-attachments/assets/d7691e93-fecf-4221-8ab4-8b12500b2e28" />

Comprueba:
- Si existen actualizaciones pendientes.
- Si hay errores de instalación.
- Si el sistema está actualizado.
- Si hay reinicios pendientes.

Si está desactualizado:

1. Comprueba que el propietario autoriza la actualización.
2. Conecta el cargador.
3. Asegúrate de tener espacio suficiente.
4. Instala las actualizaciones compatibles.
5. Reinicia.
6. Comprueba nuevamente Windows Update.
Si aparece un error, anota su código antes de intentar repararlo.

No fuerces actualizaciones de versiones mayores 


**2.6 Revisar y reparar archivos de Windows**
Esta revisión es importante cuando el sistema presenta errores, cierres inesperados o problemas de funcionamiento.

Abre Terminal o CMD como administrador, si tienes autorización.
Ejecuta primero: DISM /Online /Cleanup-Image /RestoreHealth

Espera a que termine. Puede tardar varios minutos.
Después ejecuta: sfc /scannow
<img width="936" height="316" alt="image" src="https://github.com/user-attachments/assets/3179dbc3-0615-49b6-9f3c-657c9e062198" />


**2.7 Revisar el estado de los discos**
Presiona Win + R y ejecuta: dfrgui

Se abrirá Optimizar unidades.

Comprueba:
- Unidad detectada.
- Tipo de unidad.
- Última optimización.
- Estado de optimización programada.

Qué hacer:
- SSD: deja que Windows gestione TRIM y su mantenimiento.
- HDD: Windows puede realizar desfragmentación cuando corresponda.
No fuerces desfragmentaciones repetitivas en un SSD.

Resultado esperado del paso 2: Windows con espacio suficiente, programas de inicio razonables, actualizaciones revisadas y sin errores de integridad pendientes.


# PASO 3. Diagnóstico de hardware

