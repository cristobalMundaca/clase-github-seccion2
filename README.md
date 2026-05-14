# Clase Git & GitHub - Laboratorio Colaborativo

# En primer lugar usted clonara el repositorio.
git clone URL_DEL_REPOSITORIO
cd tu-repositorio
# Luego usted creara una branch con su nombre
git checkout -b alumno/nombre-apellido
# Luego modificara el archivo con su nombre y apellido y revisara sus cambios
git status
# Luego subira los archivos al repositorio
git add .
git commit -m "Agrega aporte de Nombre Apellido"
git push origin alumno/nombre-apellido

## Actividad

Cada alumno debe modificar una sola vista dentro de la carpeta alumnos.

## Comandos sugeridos

git clone URL_DEL_REPOSITORIO
cd clase-git-github-alumnos

git status
git add .
git commit -m "Alumno X modifica su vista"
git pull origin main
git push origin main


