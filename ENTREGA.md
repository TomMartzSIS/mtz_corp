#### `ENTREGA.md`

# Sitio Web MTZ CORP

## Datos del desarrollador
* **Nombre y apellido:** Tomás Daniel Martínez Romero
* **Curso:** Introducción a Git y GitHub para la Gestión de Proyectos Digitales
* **Fecha de entrega:** 03/12/2026

## Enlace:
* ** https://github.com/TomMartzSIS/mtz_corp.git

## Comandos principales utilizados
Durante el desarrollo y versionado de la landing page de **MTZ CORP** se ejecutaron los siguientes comandos:
* `git init`
* `git status`
* `git add`
* `git commit`
* `git log --oneline`
* `git remote add origin`
* `git remote -v`
* `git push`
* `git branch`
* `git switch -c` / `git switch`
* `git merge` 
* `git pull`

## Descripción del proceso
Se creó el repositorio local para el sitio web corporativo de **MTZ CORP** inicializando Git con `git init`. Luego se estructuraron los archivos iniciales (`README.md`, `ENTREGA.md`) y la carpeta `proyecto/` con la maquetación en `index.html` y los estilos en `styles.css`, registrando avances incrementales mediante commits descriptivos. Posteriormente se vinculó el repositorio remoto público en GitHub y se subió la rama `main`. Finalmente, se abrió una Issue para mejorar la sección institucional/documentación, se creó una rama de trabajo (`mejora-web-mtz`), se aplicaron los cambios, se fusionaron mediante una Pull Request y se sincronizó la rama local principal con `git pull`.

## Dificultades encontradas
Al vincular el repositorio local con el remoto recién creado en GitHub, se verificó que la rama principal coincidiera con `main` antes de realizar el primer `git push -u origin main`. Asimismo, tras fusionar la Pull Request en la plataforma web, fue necesario ejecutar `git switch main` y `git pull` para mantener sincronizado el historial local con el remoto sin generar divergencias.

## Reflexión final
El desarrollo de esta simulación corporativa permitió comprender cómo Git y GitHub ordenan el ciclo de vida de un proyecto digital real. Separar los cambios en ramas específicas, documentar cada etapa con mensajes de commit y vincular mejoras a través de Issues y Pull Requests evita errores sobre la versión principal y facilita la trazabilidad del trabajo.