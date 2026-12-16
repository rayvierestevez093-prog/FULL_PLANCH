# FULL_PLANCH

Primera versión Android basada en la app web de FULL_PLANCH.

## Compilar con GitHub Actions (desde el teléfono)

1. Crea un repositorio nuevo en GitHub llamado `FULL_PLANCH`.
2. Sube **todo el contenido** de esta carpeta al repositorio (incluida la carpeta oculta `.github`).
3. En GitHub abre la pestaña **Actions**.
4. Si aparece, pulsa **I understand my workflows, go ahead and enable them**.
5. Abre el flujo **Build FULL_PLANCH APK** y pulsa **Run workflow**.
6. Espera a que termine en verde.
7. Abre la ejecución terminada, baja a **Artifacts** y descarga `FULL_PLANCH-debug-APK`.
8. Extrae el ZIP del artefacto: dentro estará `app-debug.apk`.

## Notas

- Esta es una APK de depuración (`debug`) para instalar y probar, no una versión publicada en Play Store.
- Si GitHub muestra un error, abre el registro de la tarea roja y comparte una captura o el texto del error.
- No compartas contraseñas, tokens ni claves privadas.
- El proyecto web está en `www/index.html`.
- Las fotografías todavía son espacios reservados; se podrán añadir luego en `www/`.
