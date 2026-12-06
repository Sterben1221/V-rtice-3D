# Vértice 3D

Visor y editor 3D ligero para Android (Kotlin + OpenGL ES 3.0), inspirado en las herramientas básicas de Blender.

## Etapa 1 (actual)
- Cubo 3D con grilla de piso y ejes de color.
- Cámara orbital: arrastrar con 1 dedo.
- Botón para alternar vista Sólida / Wireframe.

## Cómo obtener el APK
1. Subí todos los archivos a un repositorio de GitHub respetando las carpetas.
2. Andá a la pestaña **Actions** y abrí la última ejecución de **Build APK**.
3. Cuando termine en verde, descargá el Artifact **Vertice3D-debug-apk** (viene en .zip; adentro está `app-debug.apk`).

No hace falta subir `gradlew` ni `gradle-wrapper.jar`: el workflow los genera en la nube.

## Próximas etapas
2. Zoom y desplazamiento con 2 dedos.
3. Primitivas: cubo, esfera, cilindro y plano.
4. Mover, rotar y escalar el objeto seleccionado.
5. Importar y exportar .obj.
